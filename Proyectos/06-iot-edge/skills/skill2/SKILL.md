---
name: edge-computing
description: Procesamiento en edge, filtros, agregaciones, reglas locales, sincronización cloud-edge, ML en edge, buffer y colas
---

# Edge Computing Skill

## Descripción

Esta skill cubre el diseño e implementación de procesamiento en el edge de la red IoT. Incluye estrategias de filtrado y agregación local, motores de reglas para ejecución sin conexión, sincronización con cloud, despliegue de modelos ML ligeros, y gestión de buffers para conectividad intermitente. El objetivo es minimizar latencia, reducir ancho de banda y garantizar operación offline.

## Contenido

### 1. Arquitectura de Procesamiento Edge

```
Dispositivos → [Edge Gateway] → Cloud
                    │
                    ├─ Filtrado (descartar datos redundantes)
                    ├─ Agregación (media, min, max en ventanas)
                    ├─ Reglas locales (alertas, actuadores)
                    ├─ ML inferencia (anomalías, clasificación)
                    ├─ Buffer local (almacenamiento temporal)
                    └─ Sincronización (compresión, backfill)
```

### 2. Filtrado Edge

Técnicas para reducir el volumen de datos enviados a cloud sin perder información relevante:

- **Umbral de Cambio (Deadband)**: Solo enviar si el valor cambia más de X% desde el último envío. Ej: temperatura ±0.5°C.
- **Filtro Pasa-Bajos**: Suavizar lecturas ruidosas con media móvil exponencial (EMA).
- **Anti-Rebote**: Confirmar lecturas anómalas con N muestras consecutivas antes de reportar.
- **Deduplicación Temporal**: Si el valor no cambia por T segundos, enviar heartbeat periódico en lugar de datos completos.

### 3. Agregación Edge

Procesar ventanas de tiempo localmente para enviar resúmenes en lugar de datos crudos.

```python
# Ejemplo de agregación en ventana de 1 minuto
def aggregate_window(readings):
    return {
        "device_id": readings[0].device_id,
        "ts_start": readings[0].timestamp,
        "ts_end": readings[-1].timestamp,
        "count": len(readings),
        "avg": statistics.mean([r.value for r in readings]),
        "min": min(r.value for r in readings),
        "max": max(r.value for r in readings),
        "stddev": statistics.stdev([r.value for r in readings]) if len(readings) > 1 else 0,
        "last": readings[-1].value
    }
```

Cada dispositivo/gateway envía agregaciones cada [1min, 5min, 15min] según criticidad. Los datos raw se almacenan localmente en buffer circular (últimas 24h).

### 4. Reglas Locales (Rules Engine)

Ejecución de reglas de negocio en el edge sin dependencia de cloud.

**Motor de Reglas Recomendado**:
- Node-RED: Visual, ideal para reglas simples y prototipado.
- eKuiper (LF Edge): SQL-based, alto rendimiento, integración con MQTT.
- Implementación custom (Rust/Python): Para reglas complejas con requisitos de latencia < 10ms.

**Formato de Reglas**:
```json
{
  "rule_id": "overheat_protection",
  "description": "Protección contra sobrecalentamiento",
  "condition": {
    "and": [
      {"sensor": "temperature", "operator": ">", "value": 85},
      {"sensor": "temperature_trend", "operator": ">", "value": 5, "window": "60s"}
    ]
  },
  "actions": [
    {"type": "alert", "severity": "critical", "message": "Sobrecalentamiento detectado"},
    {"type": "command", "device": "actuador-ventilador", "payload": {"state": "ON"}},
    {"type": "log", "level": "ERROR"}
  ]
}
```

### 5. ML en Edge

Despliegue de modelos de machine learning en dispositivos con recursos limitados.

- **TFLite Micro**: Para microcontroladores (Cortex-M, ESP32). Modelos < 256KB.
- **TFLite**: Para gateways (RPi, Jetson). Modelos < 10MB.
- **ONNX Runtime**: Para gateways más potentes, soporta hardware acceleration.
- **Modelos típicos**: Anomaly detection (autoencoders), clasificación de patrones, regresión para predicción de vida útil.

**Pipeline ML Edge**:
1. Entrenar modelo en cloud con datos históricos.
2. Cuantizar (FP32 → INT8) para reducir tamaño y acelerar inferencia.
3. Firmar y empaquetar en paquete OTA.
4. Desplegar a edge devices.
5. Colectar métricas de performance (latencia, accuracy) y re-entrenar en cloud.

### 6. Buffer Local y Sincronización

**Estrategia de Buffer**:
- **Buffer Circular**: Mantener últimas N lecturas en RAM. Capacidad: 24h a frecuencia normal.
- **Cola Persistente**: Almacenar en SQLite o RocksDB en disco para datos no enviados a cloud.
- **Priorización**: Datos críticos (alertas) primero, telemetría reciente después, histórico al final.

**Backfill Protocol**:
```
1. Reconexión establecida
2. Enviar estado actual (última lectura de cada sensor)
3. Enviar buffer de alertas no enviadas
4. Enviar telemetría agregada desde última watermark
5. Enviar datos raw históricos (si hay ancho de banda disponible)
6. Confirmar recepción y limpiar buffer
```

Los mensajes incluyen `(device_id, seq_number, original_timestamp)` para que cloud deduplique.

### 7. Gestión de Configuración Edge

- Recibir configuración desde cloud via MQTT (tópicos `config` retenidos).
- Validar configuración antes de aplicar.
- Tener configuración por defecto en firmware para operación sin conexión inicial.
- Versionar configuraciones para poder revertir cambios.
