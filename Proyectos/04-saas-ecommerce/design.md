# Design Document: Plataforma SaaS / E-commerce

## Visión de la Plataforma SaaS/E-commerce

Plataforma SaaS multi-tenant para comercio electrónico que permite a múltiples tiendas (tenants) operar de forma independiente sobre una infraestructura compartida. Cada tenant gestiona su propio catálogo, inventario, pedidos, clientes y configuración de pago. La plataforma ofrece suscripciones por niveles (Starter, Business, Enterprise) con funcionalidades progresivas.

## Arquitectura Multi-Tenant y Aislamiento de Datos

```
┌──────────────────────────────────────────────────────────────┐
│                     CDN / Edge Network                        │
├──────────────────────────────────────────────────────────────┤
│              Next.js App (Server Components)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │  Public  │ │  Store   │ │ Dashboard│ │   API    │       │
│  │  Pages   │ │  Front   │ │  Admin   │ │  Routes  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├──────────────────────────────────────────────────────────────┤
│                     Auth Layer (NextAuth.js)                  │
│                JWT + OAuth + RBAC + MFA                       │
├──────────────────────────────────────────────────────────────┤
│                     Service Layer                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Catalog  │ │  Cart &  │ │  Order   │ │Payment   │       │
│  │ Service  │ │ Checkout │ │ Service  │ │Service   │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
├──────────────────────────────────────────────────────────────┤
│                     Data Layer                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │PostgreSQL│ │  Redis   │ │   S3 /   │ │Elastic-  │       │
│  │(Primary) │ │ (Cache)  │ │  Object  │ │  search  │       │
│  │          │ │ (Sess)   │ │ Storage  │ │ (Search) │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
└──────────────────────────────────────────────────────────────┘
```

### Estrategia Multi-Tenant

- **Shared Database + Tenant_ID**: Tablas compartidas con columna `tenant_id` en todas las tablas de datos.
- **Row Level Security (RLS)** en PostgreSQL: Políticas automáticas que filtran por `tenant_id` en cada query.
  ```sql
  CREATE POLICY tenant_isolation ON products
    FOR ALL USING (tenant_id = current_setting('app.tenant_id')::UUID);
  ```
- **Middleware de Next.js** extrae el tenant del subdominio (`tienda.platform.com`) o del header `X-Tenant-ID`.
- **Caché**: Redis keys prefixed con `tenant:{id}:{key}` para evitar colisiones.

## Flujo de Checkout Completo

1. **Carrito**: Usuario agrega productos. El carrito se almacena en Redis (anónimo) y se persiste en PostgreSQL al login.
2. **Revisión**: Se muestran items, totales, descuentos, y código promocional aplicado.
3. **Autenticación**: Si no está logueado, se solicita login/registro (o checkout como invitado).
4. **Dirección**: Formulario de dirección de envío con autocomplete (Google Places API).
5. **Shipping**: Selección de método de envío con cálculo de costo en tiempo real.
6. **Pago**: Stripe Checkout (hosted) o PayPal. Se crea un PaymentIntent y se redirige.
7. **Confirmación**: Webhook `checkout.session.completed` → crear pedido, descontar inventario, enviar email.
8. **Post-checkout**: Página de confirmación con detalles del pedido, seguimiento y recomendaciones.

### Manejo de Estados del Pedido

```
cart → pending_payment → payment_processing → confirmed → preparing → shipped → delivered
                                                      ↓
                                                payment_failed → retry_payment → cancelled
```

## Modelo de Datos

### Usuarios (shared)
- `user_id`: UUID PK
- `tenant_id`: UUID FK → tenants
- `email`: string unique per tenant
- `password_hash`: string
- `role`: enum(customer, admin, seller)
- `profile`: JSONB (nombre, avatar, preferencias)
- `created_at`, `updated_at`, `last_login`

### Tenants
- `tenant_id`: UUID PK
- `name`: string
- `slug`: string unique (para subdominio)
- `plan`: enum(starter, business, enterprise)
- `settings`: JSONB (moneda, idioma, zona horaria, colores)
- `stripe_account_id`: string | null
- `created_at`, `updated_at`

### Productos (shared)
- `product_id`: UUID PK
- `tenant_id`: UUID FK
- `name`: string
- `slug`: string unique per tenant
- `description`: text
- `price`: decimal(10,2)
- `compare_at_price`: decimal(10,2) | null
- `images`: text[] (URLs)
- `variants`: JSONB (talla, color, SKU, precio adicional)
- `stock`: int
- `status`: enum(active, draft, archived)
- `category_id`: UUID FK
- `metadata`: JSONB (peso, dimensiones, tags)
- `created_at`, `updated_at`, `version`: int (optimistic locking)

### Pedidos (shared)
- `order_id`: UUID PK
- `tenant_id`: UUID FK
- `user_id`: UUID FK
- `status`: enum
- `items`: JSONB (product_id, variant_id, quantity, unit_price, total)
- `subtotal`, `discount`, `shipping_cost`, `tax`, `total`: decimal(10,2)
- `shipping_address`: JSONB
- `payment_intent_id`: string (Stripe)
- `coupon_id`: UUID FK | null
- `notes`: text
- `created_at`, `updated_at`

### Pagos (shared)
- `payment_id`: UUID PK
- `tenant_id`: UUID FK
- `order_id`: UUID FK
- `gateway`: enum(stripe, paypal)
- `gateway_payment_id`: string
- `amount`: decimal(10,2)
- `currency`: string(3)
- `status`: enum(pending, succeeded, failed, refunded, partially_refunded)
- `raw_webhook`: JSONB (payload original del webhook)
- `created_at`, `updated_at`

### Suscripciones (shared)
- `subscription_id`: UUID PK
- `tenant_id`: UUID FK (la suscripción es del tenant, no del usuario)
- `stripe_subscription_id`: string
- `plan`: enum(starter, business, enterprise)
- `status`: enum(active, past_due, canceled, trialing)
- `current_period_start`, `current_period_end`: timestamp
- `canceled_at`: timestamp | null

## Estrategia de Caché (Redis, CDN)

| Tipo | Estrategia | TTL | Invalidadación |
|------|-----------|-----|---------------|
| Catálogo de productos | Cache-Aside | 5 min | Al actualizar precio/stock |
| Páginas SSG (ISR) | CDN | 10 min | On-demand revalidation |
| Sesiones de usuario | Write-Through | 7 días | Al cerrar sesión |
| Carrito | Write-Through | 24h (anónimo) / persistente | Al completar checkout |
| Fragmentos HTML | Redis | 1 min | Por evento de actualización |
| Consultas frecuentes | Redis | 30s-5min | Por TTL |

## Manejo de Inventario y Conciliación de Pagos

- El inventario se descuenta **después** de confirmar el pago (webhook), no al agregar al carrito.
- Usar `SELECT ... FOR UPDATE` al descontar stock para evitar race conditions.
- Si el stock es insuficiente al procesar, el pedido pasa a `failed` y se notifica al usuario.
- **Conciliación diaria**: Job que compara pagos en Stripe vs pedidos en DB. Discrepancias se marcan para revisión manual.
- Manejo de reembolsos: al recibir webhook `charge.refunded`, actualizar estado del pedido y restaurar inventario.

## SEO y Optimización de Rendimiento

### SEO Técnico
- Next.js `generateMetadata()` con title, description, Open Graph, Twitter Cards.
- JSON-LD structured data para: Product, Organization, BreadcrumbList, Review.
- Sitemap.xml dinámico: páginas estáticas + productos activos por tenant.
- Robots.txt dinámico por tenant (personalizar crawling).

### Rendimiento
- Imágenes: `next/image` con WebP/AVIF, tamaños responsivos, lazy loading.
- Fonts: `next/font` con Google Fonts self-hosted (eliminar round-trips externos).
- Bundle: `@next/bundle-analyzer` para monitorear tamaño, dynamic imports para código pesado.
- Server Components: minimizar JavaScript del lado del cliente (solo interactividad crítica con `"use client"`).
- Streaming: `Suspense` boundaries para cargar partes de la página de forma progresiva.
