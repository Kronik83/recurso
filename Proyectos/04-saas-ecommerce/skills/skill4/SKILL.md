---
name: ecommerce-catalog
description: Gestión de catálogo, inventario, precios, variantes, búsqueda, filtros y sincronización de productos
---

# Skill: Catálogo de E-commerce

## Visión General

Esta skill cubre la gestión del catálogo de productos en la plataforma: modelo de datos, variantes, precios, inventario, búsqueda con filtros, importación/exportación masiva, y sincronización con proveedores.

## Contenido

### 1. Modelo de Datos de Producto

Estructura completa de producto con variantes:

```json
{
  "product_id": "uuid",
  "tenant_id": "uuid",
  "name": "Camiseta Algodón Orgánico",
  "slug": "camiseta-algodon-organico",
  "description": "Camiseta de algodón orgánico...",
  "category_id": "uuid",
  "brand": "EcoWear",
  "images": [
    { "url": "...", "alt": "Vista frontal", "order": 0 },
    { "url": "...", "alt": "Vista trasera", "order": 1 }
  ],
  "variants": [
    {
      "sku": "COT-001-S",
      "attributes": { "talla": "S", "color": "Blanco" },
      "price": 29.99,
      "compare_at_price": 39.99,
      "stock": 50,
      "weight": 0.2,
      "is_active": true
    },
    {
      "sku": "COT-001-M",
      "attributes": { "talla": "M", "color": "Blanco" },
      "price": 29.99,
      "compare_at_price": 39.99,
      "stock": 35,
      "weight": 0.22,
      "is_active": true
    }
  ],
  "seo": {
    "title": "Camiseta Algodón Orgánico | EcoWear",
    "description": "Camiseta sostenible...",
    "keywords": ["camiseta", "algodón", "orgánico", "ecológico"]
  },
  "status": "active",
  "created_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-06-01T15:30:00Z",
  "version": 5
}
```

### 2. Gestión de Variantes

Las variantes permiten combinaciones de atributos (talla, color, material):

```typescript
interface Variant {
  sku: string;                    // Stock Keeping Unit único
  attributes: Record<string, string>;  // { "talla": "M", "color": "Rojo" }
  price: number;                  // Precio específico de la variante
  compareAtPrice?: number;        // Precio de referencia (tachado)
  costPrice?: number;             // Precio de costo (para márgenes)
  stock: number;                  // Inventario actual
  lowStockThreshold: number;      // Alerta cuando stock < threshold
  weight?: number;                // Peso en kg (para shipping)
  isActive: boolean;              // Activar/desactivar variante
  image?: string;                 // Imagen específica de la variante
}
```

### 3. Control de Inventario

Operaciones atómicas con optimistic locking:

```typescript
async function decreaseStock(productId: string, variantSku: string, quantity: number): Promise<boolean> {
  const result = await sql`
    UPDATE product_variants
    SET stock = stock - ${quantity}, version = version + 1
    WHERE sku = ${variantSku}
      AND product_id = ${productId}
      AND stock >= ${quantity}
      AND version = (
        SELECT version FROM product_variants WHERE sku = ${variantSku} FOR UPDATE
      )
    RETURNING stock, version
  `;
  
  return result.length > 0; // false si stock insuficiente o conflicto de versión
}
```

### 4. Búsqueda y Filtros

Implementar búsqueda full-text con PostgreSQL + Elasticsearch para escalar:

```typescript
// PostgreSQL full-text search (for small/medium catalogs)
const products = await sql`
  SELECT *, ts_rank(search_vector, query) AS rank
  FROM products, plainto_tsquery('spanish', ${searchTerm}) AS query
  WHERE search_vector @@ query
    AND tenant_id = ${tenantId}
    AND status = 'active'
  ORDER BY rank DESC
  LIMIT 20 OFFSET ${offset}
`;

// Filtros combinados
const filters = {
  category: 'ropa',
  minPrice: 10,
  maxPrice: 50,
  attributes: { talla: ['S', 'M'], color: ['Blanco', 'Negro'] },
  sort: 'price_asc',
};
```

### 5. Precios Dinámicos

Estrategias de precio: precio base, descuento por variante, precio por volumen, precio por rol de usuario, y promociones temporales:

```typescript
async function calculatePrice(productId: string, variantSku: string, userId?: string): Promise<PriceResult> {
  const variant = await getVariant(productId, variantSku);
  let finalPrice = variant.price;
  
  // Check for active promotions
  const promotion = await getActivePromotion(productId, variantSku);
  if (promotion) finalPrice = finalPrice * (1 - promotion.discountPercent / 100);
  
  // Check for user-specific price (wholesale, loyalty)
  if (userId) {
    const userTier = await getUserTier(userId);
    if (userTier.discount) finalPrice = finalPrice * (1 - userTier.discount / 100);
  }
  
  return { basePrice: variant.price, finalPrice, discount: variant.price - finalPrice };
}
```

### 6. Importación/Exportación Masiva

Soporte para CSV/Excel con validación y reporte de errores:

```typescript
async function importProductsFromCSV(tenantId: string, csvBuffer: Buffer): Promise<ImportResult> {
  const records = parseCSV(csvBuffer);
  const errors = [];
  const imported = [];
  
  for (const record of records) {
    try {
      const product = await validateAndCreateProduct(tenantId, record);
      imported.push(product);
    } catch (err) {
      errors.push({ row: record.rowNumber, error: err.message, data: record });
    }
  }
  
  return { imported: imported.length, errors, total: records.length };
}
```

### 7. Sincronización con Proveedores

Integración con sistemas externos (ERP, proveedores) via API o feeds programados:

```typescript
async function syncSupplierCatalog(supplierId: string): Promise<SyncResult> {
  const supplier = await getSupplier(supplierId);
  const remoteProducts = await fetchSupplierProducts(supplier.apiUrl, supplier.apiKey);
  
  for (const remoteProduct of remoteProducts) {
    await upsertProduct({
      tenantId: supplier.tenantId,
      supplierId: supplier.id,
      externalId: remoteProduct.id,
      name: remoteProduct.name,
      price: remoteProduct.price * supplier.markupMultiplier,
      stock: remoteProduct.stock,
      lastSyncAt: new Date(),
    });
  }
  
  return { synced: remoteProducts.length, supplier: supplier.name, timestamp: new Date() };
}
```
