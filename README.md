# Sistema de Automatización de Demandas - Autoclaim

Sistema de decisión para la generación automática de demandas en litigación masiva de cláusulas abusivas.

## Resumen Ejecutivo

| Escenario | Tipo | Subescenarios | Templates | Duplicable |
|-----------|------|---------------|-----------|------------|
| [1. PPI](./escenario1_demanda_ppi.md) | Demanda PPI (nuevo) | 3 | 8 | ✅ Variable |
| [1.1 PPI Antigua](./escenario1_1_demanda_ppi_antigua.md) | Demanda PPI (antiguo) | 3 | 3 | ✅ + REJ |
| [2. CA](./escenario2_demanda_ca.md) | Demanda Comisión Apertura | 2 | 3 | ⚠️ CPD |
| [3. Préstamos](./escenario3_prestamos_abusivos.md) | Préstamos Abusivos | 9 | 16 | ⚠️ Variable |
| [4. Revolving](./escenario4_tarjetas_revolving.md) | Tarjetas Revolving | 7 | 14 | ⚠️ Variable |
| **TOTAL** | | **24** | **44** | |

---

## Diagrama de Selección de Escenario

```mermaid
flowchart TD
    START[("NUEVO CASO")] --> TIPO{Tipo de<br/>Producto Principal}

    TIPO -->|PPI como principal| PPI{¿Flujo?}
    TIPO -->|CA como principal<br/>sin PPI| ESC2["Escenario 2<br/>DEMANDA CA"]
    TIPO -->|Préstamo/Crédito<br/>abusivo| ESC3{Tipo préstamo}
    TIPO -->|Tarjeta Revolving| ESC4["Escenario 4<br/>REVOLVING"]

    PPI -->|Nuevo| ESC1["Escenario 1<br/>DEMANDA PPI"]
    PPI -->|Antiguo| ESC11["Escenario 1.1<br/>PPI ANTIGUA"]

    ESC3 -->|Microcrédito| ESC31["Escenario 3.1<br/>MICROCRÉDITOS"]
    ESC3 -->|Crédito/Préstamo| ESC32["Escenario 3.2<br/>CRÉDITOS"]

    classDef esc1 fill:#4CAF50,color:white
    classDef esc2 fill:#2196F3,color:white
    classDef esc3 fill:#FF5722,color:white
    classDef esc4 fill:#E91E63,color:white

    class ESC1,ESC11 esc1
    class ESC2 esc2
    class ESC31,ESC32 esc3
    class ESC4 esc4
```

---

## Cláusulas Abusivas

| Código | Nombre | Descripción |
|--------|--------|-------------|
| **PPI** | Seguro de Protección de Pagos | Seguro vinculado a préstamos |
| **CA** | Comisión de Apertura | Comisión cobrada al inicio |
| **CPD** | Cláusula de Posiciones Deudoras | Intereses por descubierto |
| **INT** | Intereses Remuneratorios | Intereses abusivos/usura |

---

## Tipos de Respuesta del Banco

| Tipo | Tratamiento | Acción |
|------|-------------|--------|
| **Sin respuesta** | Se evalúa como negativa | Presentar demanda |
| **Definitiva** | Evaluar cada cláusula | Según matriz de decisión |
| **Incompleta** | Se evalúa como negativa | Presentar demanda |
| **Positiva total** | Todas aceptadas | NO presentar demanda |

> **Regla del silencio:** Si no se contesta sobre una cláusula, se entiende como respuesta negativa.

---

## Condiciones de Duplicación

### Tipos de Duplicación

| Tipo | Símbolo | Descripción |
|------|---------|-------------|
| Sin duplicación | ❌ | No se puede duplicar el caso |
| Duplicación simple | ⚠️ | Una duplicación posible |
| Duplicación cascada | ⚠️x2 | Hasta 2 duplicaciones |
| Con nueva REJ | 🔄 | Requiere nueva reclamación extrajudicial |

### Condiciones Especiales

1. **Impago acreditado:** Requerido para duplicar por CPD en la mayoría de casos
2. **Nueva REJ:** En flujo antiguo, siempre se requiere nueva reclamación
3. **Sentencia desestimatoria:** Muchas duplicaciones dependen del resultado de la sentencia

---

## Estructura de Archivos

```
/autoclaim/
├── README.md                           # Este archivo
├── escenario1_demanda_ppi.md           # PPI (flujo nuevo)
├── escenario1_1_demanda_ppi_antigua.md # PPI (flujo antiguo)
├── escenario2_demanda_ca.md            # Comisión Apertura
├── escenario3_prestamos_abusivos.md    # Préstamos (micro + créditos)
└── escenario4_tarjetas_revolving.md    # Tarjetas Revolving
```

---

## Matriz de Templates por Escenario

### Escenario 1: PPI (Nuevo)
| Template | Cláusulas | Prioridad Suplico |
|----------|-----------|-------------------|
| A | PPI+CA+CPD | CA → PPI → Error → CPD |
| B | PPI+CA+CPD (CA,CPD pos) | PPI → Error → CA → CPD |
| C | PPI+CA+CPD (CA pos) | PPI → Error → CA → CPD |
| D | PPI+CPD | PPI → Error → CPD |
| E | PPI+CPD (CPD pos) | PPI → Error → CPD |
| F | PPI+CA | PPI → Error → CA |
| G | PPI+CA (PPI pos) | CA → PPI → Error |
| H | PPI+CA (CA pos) | PPI → Error → CA |

### Escenario 1.1: PPI (Antiguo)
| Template | Cláusulas | Prioridad Suplico |
|----------|-----------|-------------------|
| AA | PPI+CA+CPD | PPI → Error → CA → CPD |
| BB | PPI+CPD | PPI → Error → CPD |
| CC | PPI+CA | PPI → Error → CA |

### Escenario 2: CA
| Template | Cláusulas | Prioridad Suplico |
|----------|-----------|-------------------|
| CA-A | CA+CPD | CA → CPD (sub) |
| CA-B | CA+CPD (CPD pos) | CA → CPD |
| CA-C | Solo CA | CA |

### Escenario 3.1: Microcréditos
| Template | Cláusulas | Prioridad Suplico |
|----------|-----------|-------------------|
| MC-A | Micro+CPD | Int → Usura → CPD |
| MC-B | Solo Micro | Int → Usura |

### Escenario 3.2: Créditos
| Template | Cláusulas | Duplicable |
|----------|-----------|------------|
| CR-A a CR-N | Múltiples combinaciones | Variable |

### Escenario 4: Revolving
| Template | Cláusulas | Duplicable |
|----------|-----------|------------|
| TR-A a TR-N | Múltiples combinaciones | Variable |

---

## Flujo General de Decisión

```mermaid
flowchart TD
    CASO[("Nuevo Caso")] --> PRODUCTO{Identificar<br/>Producto}

    PRODUCTO --> CLAUSULAS{Identificar<br/>Cláusulas}

    CLAUSULAS --> ESCENARIO{Seleccionar<br/>Escenario}

    ESCENARIO --> RESPUESTA{Analizar<br/>Respuesta Banco}

    RESPUESTA --> TEMPLATE{Seleccionar<br/>Template}

    TEMPLATE --> DEMANDA["Generar<br/>Demanda"]

    DEMANDA --> SENTENCIA{Esperar<br/>Sentencia}

    SENTENCIA --> DUP{¿Duplicable?}

    DUP -->|Sí| CONDICIONES{Verificar<br/>Condiciones}
    DUP -->|No| FIN["Caso Cerrado"]

    CONDICIONES -->|Cumple| NUEVA["Nueva Demanda<br/>(Volver a ESCENARIO)"]
    CONDICIONES -->|No cumple| FIN

    classDef proceso fill:#1976D2,color:white
    classDef decision fill:#FF9800,color:white
    classDef fin fill:#4CAF50,color:white

    class CASO,DEMANDA,NUEVA proceso
    class PRODUCTO,CLAUSULAS,ESCENARIO,RESPUESTA,TEMPLATE,SENTENCIA,DUP,CONDICIONES decision
    class FIN fin
```

---

## Reglas de Negocio Globales

### 1. Tratamiento del Silencio
```python
def normalizar_respuesta(respuesta):
    if respuesta in [None, "", "no_contestada", "incompleta"]:
        return "NEGATIVA"
    return respuesta
```

### 2. Bloqueo por Aceptación Total
```python
def debe_presentar_demanda(respuestas, clausulas):
    todas_positivas = all(
        respuestas.get(c) == "POSITIVA"
        for c in clausulas
    )
    return not todas_positivas
```

### 3. Contrato Anulado (Préstamos/Revolving)
```python
def contrato_anulado(respuesta_principal):
    """
    Si la respuesta principal (préstamos/revolving) es positiva,
    el contrato está anulado y no se presenta demanda.
    """
    return respuesta_principal == "POSITIVA"
```

---

## Visualización de Diagramas

Los diagramas Mermaid pueden visualizarse en:
- **GitHub/GitLab:** Renderizado automático
- **VS Code:** Extensión "Markdown Preview Mermaid Support"
- **Online:** [mermaid.live](https://mermaid.live)

---

## Changelog

| Fecha | Versión | Cambios |
|-------|---------|---------|
| 2024-XX-XX | 1.0 | Documentación inicial de 4 escenarios |

---

## Contacto

Para dudas sobre la lógica de negocio, contactar al equipo legal.
Para dudas sobre la implementación técnica, contactar al equipo de desarrollo.
