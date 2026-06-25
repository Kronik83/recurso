---
name: data-visualization
description: Diseño de dashboards, principios de visualización de datos, UX para analítica, mejores prácticas de gráficos y storytelling
---

# Data Visualization Skill

## Descripción

Esta skill cubre el arte y la ciencia de la visualización de datos. Incluye principios de diseño visual, selección de gráficos apropiados, diseño de dashboards efectivos, storytelling con datos, accesibilidad y optimización para BI tools como Power BI, Tableau, Looker y Superset.

## Contenido

### 1. Principios de Percepción Visual

La percepción humana sigue una jerarquía natural. Aprovechar esta jerarquía para guiar la atención:

1. **Posición** en un eje común (más efectiva)
2. **Longitud** (barras)
3. **Ángulo** (tartas)
4. **Dirección** (pendiente de líneas)
5. **Área** (círculos, mapas de árbol)
6. **Volumen** (3D — evitar)
7. **Saturación e Intensidad de color**
8. **Hue** (color)

### 2. Selección de Gráficos

| Objetivo | Gráfico Recomendado | Evitar |
|----------|---------------------|--------|
| Comparar categorías | Barras (horizontal si muchas categorías) | Tartas con >5 categorías |
| Mostrar tendencia temporal | Líneas o área | Barras si hay muchos puntos |
| Distribución de valores | Histograma, boxplot | Líneas |
| Relación entre variables | Scatter, heatmap | Barras |
| Composición del todo | Barras apiladas, treemap | Tartas 3D |
| Ranking | Barras ordenadas | Líneas |
| Geografía | Mapa coroplético | Mapas de burbujas con datos no normalizados |

### 3. Diseño de Dashboards

**Estructura Z (occidental)**: La mirada barre de izquierda a derecha, arriba abajo.

```
┌─────────────────────────────────────────────────────┐
│ [KPI 1]  [KPI 2]  [KPI 3]  [FILTROS GLOBALES]     │ ← Métricas principales
├─────────────────────────────────────────────────────┤
│ Gráfico principal (tendencia)                       │ ← Mayor espacio visual
│                                                     │
├──────────────────────┬──────────────────────────────┤
│ Desglose por dim 1   │ Desglose por dim 2           │ ← Detalle
│ (barras/treemap)     │ (tabla/gráfico)              │
└──────────────────────┴──────────────────────────────┘
```

**Reglas clave**:
- Máximo 5-7 métricas por vista
- Filtros globales consistentes
- Títulos descriptivos en cada visual
- Tooltips informativos (no repetir el eje)
- Colores semánticos consistentes en todo el dashboard

### 4. Color y Accesibilidad

- **Paletas Cualitativas**: Para categorías sin orden (ColorBrewer Set1, Set2, Set3)
- **Paletas Secuenciales**: Para datos ordinales (Blues, Greens, Purples)
- **Paletas Divergentes**: Para desviación de un punto medio (RdBu, RdYlGn)
- **Daltonismo**: Usar paletas amigables (Viridis, Cividis, IBM Carbon). No confiar solo en color rojo/verde.
- **Contraste**: WCAG AA mínimo para texto (4.5:1), AA para elementos gráficos (3:1)

### 5. Storytelling con Datos

- **Contexto**: ¿Qué está pasando? ¿Por qué es importante?
- **Conflicto**: ¿Qué problema revelan los datos?
- **Resolución**: ¿Qué acción se recomienda?

Técnicas:
- Anotaciones en puntos clave del gráfico
- Marcadores de eventos (lanzamientos, campañas)
- Uso de "call to action" al final del dashboard
- Narrativa guiada: pestañas ordenadas como capítulos

### 6. Optimización para BI Tools

- **Power BI DAX**: Usar variables para mejorar legibilidad y rendimiento
- **Tableau LOD**: Fixed, Include, Exclude para granularidades específicas
- **Modelo de datos**: Star schema en lugar de tablas planas para mejor rendimiento
- **Extractos vs Live**: Extractos para dashboards compartidos, live para tiempo real
- **Row-Level Security**: Filtrar datos según el rol del usuario
