---
name: Threat Detection
description: Reglas de detección de amenazas, IoCs, YARA, Sigma, correlación de eventos y análisis de tráfico de red para identificar actividad maliciosa en tiempo real.
---

# Threat Detection

## Descripción general

La detección de amenazas es el núcleo de cualquier plataforma de seguridad. Este skill cubre la creación, mantenimiento y optimización de reglas de detección utilizando estándares de la industria como Sigma, YARA y Suricata, así como la correlación de eventos para identificar patrones de ataque complejos.

## Reglas Sigma

Sigma es un formato genérico y abierto para reglas de detección. Una regla Sigma típica:

```yaml
title: Detección de PowerShell Encoded Command
id: a7b8c9d0-e1f2-3a4b-5c6d-7e8f9a0b1c2d
status: stable
description: Detecta el uso de -EncodedCommand en PowerShell, común en ataques
author: SOC Team
date: 2025-01-15
modified: 2025-06-20
tags:
  - attack.execution
  - attack.t1059.001
  - attack.defense_evasion
  - attack.t1027
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    Image|endswith: '\powershell.exe'
    CommandLine|contains: '-EncodedCommand'
  condition: selection
falsepositives:
  - Scripts administrativos legítimos
level: high
```

### Campos clave de Sigma

- **title**: Nombre descriptivo de la regla
- **id**: UUID único para identificar la regla
- **status**: `stable`, `test`, `experimental`, `deprecated`
- **description**: Explicación del comportamiento detectado
- **tags**: MITRE ATT&CK IDs para mapeo de tácticas y técnicas
- **logsource**: Fuente de log (categoría, producto, servicio)
- **detection**: Reglas de detección con selecciones y condiciones
- **falsepositives**: Escenarios conocidos de falsos positivos
- **level**: `informational`, `low`, `medium`, `high`, `critical`

### Mejores prácticas Sigma

1. Usa identificadores UUID únicos para cada regla
2. Incluye tags MITRE ATT&CK para facilitar la correlación
3. Documenta falsos positivos conocidos
4. Usa condiciones específicas para minimizar FP
5. Prueba cada regla con eventos reales y sintéticos
6. Revisa y actualiza reglas periódicamente

## Reglas YARA

YARA se usa para identificar malware por patrones binarios o textuales:

```yara
rule Ransomware_WannaCry_Strings
{
    meta:
        description = "Detecta strings característicos de WannaCry"
        author = "SOC Team"
        date = "2025-03-10"
        mitre_attack_id = "T1486"
        hash = "ed01ebfbc9eb5bbea545af4d01bf5f1071661840480439c6e5babe8e080e41aa"
    strings:
        $s1 = "Ooops, your files have been encrypted!" wide ascii
        $s2 = "Wanna Decryptor" wide ascii
        $s3 = "wncry" wide ascii
        $s4 = ".WNCRY" wide ascii
        $s5 = "www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com" wide ascii
    condition:
        uint16(0) == 0x5A4D and 3 of ($s*)
}
```

### Buenas prácticas YARA

1. Limita el uso de condiciones complejas que afecten rendimiento
2. Usa meta campos para documentar cada regla
3. Prefiere strings específicos sobre genéricos
4. Prueba contra corpus de malware conocido y archivos legítimos
5. Establece límites de tamaño para evitar falsos positivos en archivos grandes

## Reglas Suricata (IDS/IPS)

```yaml
alert tcp $HOME_NET any -> $EXTERNAL_NET $HTTP_PORTS (
    msg:"MALWARE-CNC Win.Trojan.Generic outbound connection";
    flow:to_server,established;
    content:"|00 00 00 00 00 00 00 00|";
    depth:8;
    byte_test:4,>,0,0,relative;
    classtype:trojan-activity;
    sid:1000001;
    rev:1;
    reference:url,attack.mitre.org/techniques/T1041;
)
```

## Correlación de eventos

La correlación permite detectar ataques multi-etapa que individualmente podrían pasar desapercibidos:

### Ejemplo de regla de correlación (Wazuh)

```xml
<rule id="100100" level="12">
    <if_sid>5710,5715,5720</if_sid>
    <field name="win.eventdata.logonType">3</field>
    <description>Múltiples intentos de autenticación remota desde IP inusual</description>
    <mitre>
      <id>T1110</id>
    </mitre>
    <options>no_full_log</options>
    <group>authentication,brute_force,</group>
</rule>
```

### Técnicas de correlación

- **Time-based**: Ventanas de tiempo para eventos relacionados
- **Sequence-based**: Secuencia específica de eventos
- **Threshold-based**: Umbral de ocurrencias en un período
- **Logic-based**: Combinaciones booleanas de condiciones
- **Statistical**: Desviación de baseline estadístico

## IoCs (Indicators of Compromise)

### Formatos soportados

- **STIX 2.1**: Estándar JSON para intercambio de threat intelligence
- **MISP events**: Formato nativo de MISP para compartición
- **OpenIOC**: Formato XML de Mandiant
- **CSV/YAML**: Formatos simples para importación manual

### Procesamiento de IoCs

1. **Ingestión**: Importación desde fuentes MISP, OTX, AbuseIPDB
2. **Normalización**: Unificación a formato STIX 2.1
3. **Enriquecimiento**: Geolocalización, reputación, contexto
4. **Correlación**: Matching contra eventos activos
5. **Priorización**: Score de riesgo basado en confianza y severidad
6. **Acción**: Bloqueo automático o alerta según política

## Monitoreo de tráfico de red

### Protocolos clave a monitorear

- **DNS**: Detección de DGA, tunneling, exfiltración
- **HTTP/HTTPS**: C2, data exfiltration, drive-by downloads
- **TLS/SSL**: Certificados sospechosos, JA3/JA3S fingerprinting
- **SMB**: Propagación lateral, EternalBlue, ransomware
- **RDP**: Acceso remoto no autorizado, brute force
- **SMTP**: Phishing, spam, malware distribution

### Herramientas de análisis de red

- **Zeek (Bro)**: Análisis de protocolos, extracción de archivos, logging
- **Suricata**: IDS/IPS con GPU acceleration, reglas en tiempo real
- **tcpdump/tshark**: Captura y análisis de paquetes
- **Arkime (Moloch)**: Búsqueda y análisis de PCAP a gran escala
- **RITA**: Análisis de tráfico Beaconing C2
