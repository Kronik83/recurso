# AGENTS.md - Reglas y Convenciones del Proyecto

## Arquitectura Multi-Tenant (Aislamiento por Schema o Tenant_ID)

- Cada tenant debe estar aislado a nivel de datos usando una de estas estrategias:
  - **Database per Tenant**: Aislamiento total, ideal para datos sensibles (GDPR, HIPAA).
  - **Schema per Tenant**: Un mismo DB cluster, schemas separados. Balance entre aislamiento y costo.
  - **Shared Table con Tenant_ID**: Menor aislamiento, menor costo. Usar RLS (Row Level Security) en PostgreSQL.
- La estrategia predeterminada es `tenant_id` en todas las tablas con índices compuestos.
- El tenant actual debe extraerse del contexto (JWT, subdominio, header) y propagarse en cada request mediante middleware.
- Nunca permitir cross-tenant data leakage: validar tenant_id en todas las queries (no confiar solo en la ruta).

## SSR/SSG/ISR con Next.js

- Usar el App Router de Next.js 15+ con React Server Components por defecto.
- **SSR** para páginas dinámicas y personalizadas (dashboard, carrito, perfil).
- **SSG** para páginas públicas estáticas (landing, blog, docs) con `generateStaticParams`.
- **ISR** (Incremental Static Regeneration) para catálogo de productos con `revalidate` configurable.
- Las API Routes deben implementarse como Route Handlers en `/app/api/`.
- Server Actions para mutaciones de datos (formularios, checkout) con `"use server"`.
- Streaming SSR para cargas pesadas: `loading.tsx` y `Suspense` boundaries.

## Manejo de Sesiones y Autenticación JWT/OAuth

- Autenticación con NextAuth.js (Auth.js) v5 soportando: credentials (email+password), OAuth (Google, GitHub, Apple) y Magic Links.
- JWT con refresh tokens: access token (15 min), refresh token (7 días, rotación).
- Las sesiones se almacenan en Redis con TTL y se invalidan al cambiar password/rol.
- Implementar RBAC (Role Based Access Control) con roles: admin, seller, customer.
- CSRF protection con tokens dobles (Double Submit Cookie Pattern).
- Rate limiting en login: 5 intentos por minuto, bloqueo de 15 minutos tras exceder.

## Pasarela de Pagos (Stripe, PayPal)

- Stripe como procesador primario, PayPal como fallback.
- Usar Stripe Checkout (hosted) para simplificar cumplimiento PCI.
- Webhooks de Stripe para eventos asíncronos: `checkout.session.completed`, `payment_intent.succeeded`, `charge.refunded`.
- Idempotencia en webhooks usando `stripe-signature` header y deduplicación por event_id en DB.
- Manejo de reintentos: si un webhook falla, Stripe reintenta hasta 3 veces con backoff.
- No almacenar números de tarjeta ni datos sensibles de pago en la base de datos local.

## Carrito de Compras y Checkout

- Carrito en Redis (no persistente) para usuarios anónimos, sincronizar a DB al login.
- Estructura del carrito: `{ items: CartItem[], coupon: string | null, shipping_method: string }`.
- Cada CartItem: `{ product_id, variant_id, quantity, unit_price, image, name }`.
- El checkout sigue: carrito → autenticación → direcciones → shipping → pago → confirmación.
- Validar stock en cada paso del checkout (optimistic locking con versión de producto).
- Timeout de sesión de checkout: 30 minutos. Notificar al usuario antes de expirar.

## SEO, Rendimiento y Core Web Vitals

- Meta tags dinámicos con `generateMetadata` en Next.js.
- Sitemap generado dinámicamente con `generateSitemaps`.
- Imágenes optimizadas con `next/image` (WebP/AVIF, lazy loading, sizes).
- Core Web Vitals targets: LCP < 2.5s, FID < 100ms, CLS < 0.1.
- Estrategia de caching: CDN (Vercel Edge / CloudFront) para assets estáticos, Redis para datos dinámicos frecuentes.
- Analítica con Vercel Analytics o custom events a un data warehouse.
- Structured data (JSON-LD) para productos, reseñas, organización.

## Escalabilidad Horizontal y Caching

- Stateless API servers horizontales con sesiones en Redis.
- Base de datos con PgBouncer para connection pooling y read replicas.
- Caching multi-nivel: CDN (edge), Redis (app cache), Memoization (React cache).
- Estrategia de caché: Cache-Aside para datos de lectura, Write-Through para escrituras críticas.
- Stale-While-Revalidate para contenido del catálogo con baja tasa de cambio.
- Rate limiting por IP/usuario con Redis + sliding window.
