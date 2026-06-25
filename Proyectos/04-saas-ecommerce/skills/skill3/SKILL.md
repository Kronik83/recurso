---
name: saas-frontend
description: Next.js, SSR, Server Components, patrones de UI, SEO, rendimiento y optimización Core Web Vitals
---

# Skill: Frontend SaaS

## Visión General

Esta skill cubre el desarrollo frontend de la plataforma SaaS/e-commerce con Next.js 15+, React Server Components, Server Actions, optimización de rendimiento, SEO técnico, y patrones de UI para aplicaciones SaaS.

## Contenido

### 1. Arquitectura Next.js App Router

Estructura de carpetas recomendada:

```
app/
├── [tenant]/                    # Dynamic tenant route
│   ├── layout.tsx               # Tenant-specific layout (theme, header, footer)
│   ├── page.tsx                 # Landing page
│   ├── productos/
│   │   ├── page.tsx             # Catalog with filters
│   │   └── [slug]/
│   │       └── page.tsx         # Product detail
│   ├── carrito/
│   │   └── page.tsx             # Cart page
│   ├── checkout/
│   │   └── page.tsx             # Multi-step checkout
│   └── cuenta/
│       ├── page.tsx             # Profile
│       └── pedidos/
│           └── page.tsx         # Order history
├── dashboard/                   # Admin dashboard (requires auth)
│   ├── layout.tsx
│   ├── productos/
│   └── pedidos/
└── api/                         # Route Handlers
    └── ...
```

### 2. Server Components vs Client Components

Regla: **Server first, Client when needed**.

**Server Components** (default):
- Fetching de datos y renderizado.
- Meta tags SEO (`generateMetadata`).
- Componentes estáticos (Header, Footer, ProductCard).
- Layouts y templates.

**Client Components** (`"use client"`):
- Formularios y inputs del usuario.
- Estado interactivo (carrito, filtros en tiempo real).
- Hooks de React (useState, useEffect, useReducer).
- Integración con librerías del browser (mapas, reproductores).

### 3. Server Actions

Para mutaciones de datos:

```typescript
// app/[tenant]/carrito/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { z } from "zod";

const AddToCartSchema = z.object({
  productId: z.string().uuid(),
  variantId: z.string().uuid().optional(),
  quantity: z.number().int().positive().max(99),
});

export async function addToCart(formData: FormData) {
  const validated = AddToCartSchema.parse({
    productId: formData.get("productId"),
    variantId: formData.get("variantId"),
    quantity: parseInt(formData.get("quantity") as string),
  });
  
  const tenantId = getTenantFromHeaders();
  
  await cartService.addItem(tenantId, validated);
  
  revalidatePath("/carrito");
  return { success: true };
}
```

### 4. SEO Técnico

Meta tags dinámicos con `generateMetadata`:

```typescript
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const product = await getProduct(params.slug);
  
  return {
    title: `${product.name} | ${product.tenant.name}`,
    description: product.description.substring(0, 160),
    openGraph: {
      title: product.name,
      description: product.description,
      images: [{ url: product.images[0], width: 1200, height: 630 }],
      type: "website",
    },
    twitter: { card: "summary_large_image", title: product.name, description: product.description },
    alternates: { canonical: `/productos/${product.slug}` },
  };
}
```

### 5. Optimización de Imágenes

```tsx
<Image
  src={product.images[0]}
  alt={product.name}
  width={600}
  height={600}
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  priority={isFirstImage}
  loading={isFirstImage ? undefined : "lazy"}
  placeholder="blur"
  blurDataURL={product.blurHash}
/>
```

### 6. Core Web Vitals

- **LCP**: Optimizar Largest Contentful Paint con imágenes optimizadas (WebP/AVIF, tamaños correctos), fonts auto-almacenadas (`next/font`), y minimizar render-blocking resources.
- **FID**: Minimizar JavaScript con Server Components, lazy loading de scripts de terceros, y code splitting con dynamic imports.
- **CLS**: Reservar espacio para imágenes (width/height), ads, y contenido dinámico. Usar `aspect-ratio` CSS.

### 7. Caching y Revalidación

Estrategias de caching en Next.js:

- `fetch()` con `next: { revalidate: 300 }` para datos de catálogo.
- `revalidatePath()` en Server Actions post-mutación.
- `generateStaticParams()` + ISR para páginas de producto.
- `React.cache()` para memoizar datos dentro de un request.
- `unstable_cache` de Next.js para caching manual con Redis como backend.
