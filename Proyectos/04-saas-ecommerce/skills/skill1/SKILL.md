---
name: saas-multitenant
description: Estrategias de multi-tenancy, aislamiento de datos, billing por tenant, onboarding y gestión de planes
---

# Skill: SaaS Multi-Tenant

## Visión General

Esta skill cubre las estrategias y patrones para implementar una plataforma SaaS multi-tenant: aislamiento de datos, facturación por tenant, onboarding, gestión de planes y escalabilidad horizontal con datos compartidos.

## Contenido

### 1. Estrategias de Aislamiento de Datos

Comparación de estrategias:

| Estrategia | Aislamiento | Costo | Complejidad | Escalabilidad |
|-----------|-------------|-------|-------------|---------------|
| Database per Tenant | Máximo | Alto | Media | Máxima |
| Schema per Tenant | Alto | Medio | Alta | Alta |
| Shared Table + RLS | Bajo | Bajo | Baja | Media |
| Shared Table + Tenant_ID | Bajo | Bajo | Mínima | Alta |

La recomendación para esta plataforma es **Shared Table + RLS** como balance óptimo.

### 2. Row Level Security (RLS) en PostgreSQL

Implementación de RLS:

```sql
-- Habilitar RLS en tabla
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- Crear política de aislamiento
CREATE POLICY tenant_isolation ON products
  FOR ALL
  USING (tenant_id = current_setting('app.tenant_id')::UUID);

-- Función helper para setting del tenant
CREATE OR REPLACE FUNCTION set_tenant_id(tenant_uuid UUID)
RETURNS VOID AS $$
BEGIN
  PERFORM set_config('app.tenant_id', tenant_uuid::text, false);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 3. Middleware de Extracción de Tenant

En Next.js, implementar middleware que extrae el tenant del subdominio:

```typescript
// middleware.ts
export async function middleware(request: NextRequest) {
  const host = request.headers.get('host') || '';
  const subdomain = host.split('.')[0];
  
  const tenant = await getTenantBySlug(subdomain);
  if (!tenant && subdomain !== 'www') {
    return NextResponse.redirect(new URL('/', request.url));
  }
  
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set('x-tenant-id', tenant?.id || '');
  requestHeaders.set('x-tenant-config', JSON.stringify(tenant?.settings || {}));
  
  return NextResponse.next({ request: { headers: requestHeaders } });
}
```

### 4. Caché por Tenant

Prefixing de claves Redis con tenant_id para evitar colisiones:

```typescript
class TenantCache {
  constructor(private redis: Redis, private tenantId: string) {}
  
  private key(key: string): string {
    return `tenant:${this.tenantId}:${key}`;
  }
  
  async get<T>(key: string): Promise<T | null> {
    return this.redis.get(this.key(key)) as Promise<T | null>;
  }
  
  async set<T>(key: string, value: T, ttl: number): Promise<void> {
    await this.redis.setex(this.key(key), ttl, value);
  }
  
  async invalidate(pattern: string): Promise<void> {
    const keys = await this.redis.keys(this.key(pattern));
    if (keys.length > 0) await this.redis.del(...keys);
  }
}
```

### 5. Billing por Tenant

Implementar facturación con Stripe Connect:

```typescript
class TenantBilling {
  async createSubscription(tenantId: string, priceId: string): Promise<Subscription> {
    const tenant = await getTenant(tenantId);
    const stripeAccountId = tenant.stripeAccountId;
    
    const subscription = await stripe.subscriptions.create({
      customer: tenant.stripeCustomerId,
      items: [{ price: priceId }],
      application_fee_percent: 10, // comisión de la plataforma
      transfer_data: { destination: stripeAccountId },
    }, { stripeAccount: stripeAccountId });
    
    return this.saveSubscription(tenantId, subscription);
  }
}
```

### 6. Onboarding Multi-Paso

Flujo de onboarding para nuevos tenants: registro → crear tienda (nombre, slug, moneda) → configurar pago (Stripe Connect onboarding) → primer producto → publicar tienda.
