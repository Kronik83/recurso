---
name: ecommerce-payments
description: Pasarelas de pago, webhooks, conciliación, reembolsos, suscripciones y cumplimiento PCI
---

# Skill: Pagos en E-commerce

## Visión General

Esta skill cubre la integración de pasarelas de pago en la plataforma SaaS/e-commerce: Stripe (primario), PayPal (fallback), manejo de webhooks, conciliación de transacciones, reembolsos, suscripciones recurrentes y cumplimiento de normativas PCI.

## Contenido

### 1. Stripe Checkout (Hosted)

Implementación de Stripe Checkout:

```typescript
async function createCheckoutSession(order: Order): Promise<string> {
  const session = await stripe.checkout.sessions.create({
    mode: 'payment',
    customer: order.stripeCustomerId,
    line_items: order.items.map(item => ({
      price_data: {
        currency: 'usd',
        product_data: {
          name: item.name,
          images: [item.image],
        },
        unit_amount: Math.round(item.unitPrice * 100),
      },
      quantity: item.quantity,
    })),
    success_url: `${domain}/order/${order.id}/success`,
    cancel_url: `${domain}/cart`,
    metadata: { order_id: order.id, tenant_id: order.tenantId },
    shipping_address_collection: { allowed_countries: ['US', 'MX', 'ES'] },
  });
  
  return session.url!;
}
```

### 2. Manejo de Webhooks

Procesamiento de webhooks con verificación de firma e idempotencia:

```typescript
export async function POST(request: Request) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;
  
  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret);
  } catch (err) {
    return new Response('Invalid signature', { status: 400 });
  }
  
  // Idempotency check
  const processed = await redis.get(`webhook:${event.id}`);
  if (processed) return new Response('OK', { status: 200 });
  
  switch (event.type) {
    case 'checkout.session.completed':
      await handleCheckoutCompleted(event.data.object as Stripe.Checkout.Session);
      break;
    case 'payment_intent.succeeded':
      await handlePaymentSucceeded(event.data.object as Stripe.PaymentIntent);
      break;
    case 'charge.refunded':
      await handleRefund(event.data.object as Stripe.Charge);
      break;
  }
  
  await redis.setex(`webhook:${event.id}`, 86400, 'processed');
  return new Response('OK', { status: 200 });
}
```

### 3. Conciliación de Pagos

Job diario que concilia pagos entre Stripe y la base de datos local:

```typescript
async function reconcilePayments(tenantId: string, date: Date): Promise<ReconciliationReport> {
  const localPayments = await getPaymentsByDate(tenantId, date);
  const stripePayments = await stripe.paymentIntents.list({
    created: { gte: Math.floor(date.getTime() / 1000) },
    limit: 100,
  });
  
  const discrepancies = [];
  for (const stripePI of stripePayments.data) {
    const localPayment = localPayments.find(p => p.gatewayPaymentId === stripePI.id);
    if (!localPayment) {
      discrepancies.push({ type: 'missing_local', stripePI: stripePI.id, amount: stripePI.amount });
    } else if (localPayment.amount !== stripePI.amount / 100) {
      discrepancies.push({ type: 'amount_mismatch', stripePI: stripePI.id, expected: localPayment.amount, actual: stripePI.amount / 100 });
    }
  }
  
  return { date, totalProcessed: stripePayments.data.length, discrepancies, resolved: false };
}
```

### 4. Manejo de Reembolsos

Flujo de reembolso completo y parcial con restauración de inventario:

```typescript
async function processRefund(orderId: string, amount?: number): Promise<Refund> {
  const order = await getOrder(orderId);
  
  const refund = await stripe.refunds.create({
    payment_intent: order.paymentIntentId,
    amount: amount ? Math.round(amount * 100) : undefined,
  });
  
  if (refund.status === 'succeeded') {
    await updateOrderStatus(orderId, 'refunded');
    
    // Restore inventory for refunded items
    if (!amount || amount >= order.total) {
      await restoreInventory(order.items); // full refund
    } else {
      // partial refund logic
    }
  }
  
  return { gatewayRefundId: refund.id, status: refund.status, amount: refund.amount / 100 };
}
```

### 5. Suscripciones Recurrentes

Manejo de suscripciones SaaS con Stripe:

```typescript
async function handleSubscriptionInvoicePaid(invoice: Stripe.Invoice) {
  const subscription = await stripe.subscriptions.retrieve(invoice.subscription as string);
  const tenantId = subscription.metadata.tenant_id;
  
  await extendTenantSubscription(tenantId, {
    currentPeriodEnd: new Date(subscription.current_period_end * 1000),
    status: 'active',
  });
}
```

### 6. Cumplimiento PCI

La plataforma nunca maneja datos de tarjeta directamente (Stripe Checkout hosted). El cumplimiento se delega a Stripe (PCI DSS Level 1). La plataforma debe: no almacenar números de tarjeta, usar HTTPS en todas las comunicaciones, implementar logging sin PII, y realizar escaneo de vulnerabilidades trimestral.

### 7. PayPal como Fallback

Si Stripe falla, redirigir a PayPal. Implementar usando `@paypal/checkout-server-sdk` con el mismo patrón de webhooks y conciliación.
