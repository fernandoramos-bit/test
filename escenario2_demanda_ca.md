# Escenario 2: DEMANDA COMISIÓN DE APERTURA

Este escenario aplica cuando el producto contiene **CA (Comisión de Apertura)** como cláusula principal a reclamar, **sin PPI**.

Se divide en 2 subescenarios según las cláusulas adicionales presentes:
- [2.1 CA + CPD](#21-producto-con-ca--cpd)
- [2.2 Solo CA](#22-producto-con-solo-ca)

---

## Diagrama de Selección de Subescenario

```mermaid
flowchart TD
    START[("DEMANDA CA<br/>Escenario 2")] --> CHECK{¿Qué cláusulas<br/>tiene el producto?}

    CHECK -->|CA + CPD| SUB1["Subescenario 2.1"]
    CHECK -->|Solo CA| SUB2["Subescenario 2.2"]

    SUB1 --> LINK1["Ver sección 2.1<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    SUB2 --> LINK2["Ver sección 2.2<br/>❌ NO Duplicable"]

    classDef sub1 fill:#1976D2,color:white
    classDef sub2 fill:#607D8B,color:white

    class SUB1 sub1
    class SUB2 sub2
```

---

# 2.1 Producto con CA + CPD

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("CA + CPD")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template CA-A<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template CA-A<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    RESPUESTA -->|Definitiva| DEF{Analizar<br/>Respuestas}

    DEF --> CHECK_CA{¿CA Positiva?}

    CHECK_CA -->|❌ No| CA_NEG{¿CPD?}
    CHECK_CA -->|✅ Sí| CA_POS{¿CPD?}

    CA_NEG -->|❌ No| CASO_A["(a) Template CA-A<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    CA_NEG -->|✅ Sí| CASO_B["(b) Template CA-B<br/>❌ NO Duplicable"]

    CA_POS -->|❌ No| CASO_C["(c) NO PRESENTAR<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    CA_POS -->|✅ Sí| CASO_D["(d) NO PRESENTAR"]

    classDef templateA fill:#1976D2,color:white
    classDef templateB fill:#00BCD4,color:white
    classDef noPresentar fill:#f44336,color:white
    classDef condicional fill:#FF9800,color:white

    class SIN_RESP,INCOMP,CASO_A templateA
    class CASO_B templateB
    class CASO_D noPresentar
    class CASO_C condicional
```

## Tabla de Decisión 2.1

| ID | Respuesta | CA | CPD | Template | Presentar | Duplicable | Condición |
|----|-----------|----|----|----------|-----------|------------|-----------|
| 0 | Sin respuesta | - | - | CA-A | ✅ | ⚠️ | CPD si impago acreditado |
| a | Definitiva | ❌ | ❌ | CA-A | ✅ | ⚠️ | CPD si impago acreditado |
| b | Definitiva | ❌ | ✅ | CA-B | ✅ | ❌ | - |
| c | Definitiva | ✅ | ❌ | - | ❌ | ⚠️ | CPD si impago acreditado |
| d | Definitiva | ✅ | ✅ | - | ❌ | - | NO SE PRESENTA |
| 5 | Incompleta | - | - | CA-A | ✅ | ⚠️ | CPD si impago acreditado |

## Templates Suplico 2.1

### Template CA-A (CA Negativa o Sin Respuesta, CPD Negativa)
```
1. Nulidad Comisión Apertura
2. Subsidiariamente, nulidad CPD
```

### Template CA-B (CA Negativa, CPD Positiva)
```
1. Nulidad Comisión Apertura
2. Nulidad CPD
```

> **Diferencia clave:** En Template CA-A el CPD es **subsidiario**, en Template CA-B el CPD es **acumulativo** (sin subsidiariedad).

---

# 2.2 Producto con Solo CA

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("Solo CA")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template CA-C<br/>❌ NO Duplicable"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template CA-C<br/>❌ NO Duplicable"]
    RESPUESTA -->|Definitiva| DEF{¿Respuesta CA?}

    DEF -->|❌ Negativa| CASO_A["(a) Template CA-C<br/>❌ NO Duplicable"]
    DEF -->|✅ Positiva| CASO_B["(b) NO PRESENTAR"]

    classDef templateC fill:#607D8B,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN_RESP,INCOMP,CASO_A templateC
    class CASO_B noPresentar
```

## Tabla de Decisión 2.2

| ID | Respuesta | CA | Template | Presentar | Duplicable |
|----|-----------|-----|----------|-----------|------------|
| 0 | Sin respuesta | - | CA-C | ✅ | ❌ |
| a | Definitiva | ❌ | CA-C | ✅ | ❌ |
| b | Definitiva | ✅ | - | ❌ | - |
| 3 | Incompleta | - | CA-C | ✅ | ❌ |

## Template Suplico 2.2

### Template CA-C (Solo CA)
```
1. Nulidad Comisión Apertura
```

> **Nota:** Este es el escenario más simple. Sin otras cláusulas, no hay posibilidad de duplicación.

---

# Resumen de Templates - Escenario 2

| Template | Subescenario | Contexto | Orden Suplico | Duplicable |
|----------|--------------|----------|---------------|------------|
| CA-A | 2.1 | CA neg, CPD neg/sin resp | CA → CPD (sub) | ⚠️ CPD |
| CA-B | 2.1 | CA neg, CPD pos | CA → CPD | ❌ |
| CA-C | 2.2 | Solo CA | CA | ❌ |

---

# Reglas de Negocio - Escenario 2

## Regla 1: Selección de Subescenario
```python
def seleccionar_subescenario_ca(producto):
    tiene_ca = producto.get("ca", False)
    tiene_cpd = producto.get("cpd", False)
    tiene_ppi = producto.get("ppi", False)

    # Este escenario es para productos SIN PPI
    if tiene_ppi:
        return None  # No es escenario 2, ir a escenario 1

    if tiene_ca and tiene_cpd:
        return "2.1"
    elif tiene_ca and not tiene_cpd:
        return "2.2"
    else:
        return None  # No tiene CA
```

## Regla 2: Selección de Template
```python
def seleccionar_template_ca(subescenario, respuesta_ca, respuesta_cpd):
    if subescenario == "2.2":
        # Solo CA
        if respuesta_ca == "POSITIVA":
            return None  # No presentar
        return "CA-C"

    if subescenario == "2.1":
        # CA + CPD
        if respuesta_ca == "POSITIVA":
            return None  # No presentar demanda CA

        if respuesta_cpd == "POSITIVA":
            return "CA-B"  # Sin subsidiariedad en CPD
        else:
            return "CA-A"  # CPD subsidiario

    return None
```

## Regla 3: Duplicación por CPD
```python
def puede_duplicar_ca(caso):
    """
    En escenario 2, solo se puede duplicar por CPD
    y solo si hay impago acreditado
    """
    if caso.subescenario == "2.2":
        return {"puede": False, "motivo": "Solo tiene CA"}

    if caso.subescenario == "2.1":
        # Solo duplicable si CPD está disponible
        if caso.respuesta_cpd != "POSITIVA":
            return {
                "puede": True,
                "clausula": "CPD",
                "condicion": "impago_acreditado",
                "requiere_impago": True
            }
        return {"puede": False, "motivo": "CPD ya positiva"}

    return {"puede": False}
```

## Regla 4: Diferencia Subsidiario vs Acumulativo
```python
def determinar_tipo_peticion_cpd(respuesta_cpd):
    """
    Si CPD es positiva: se incluye como petición acumulativa (sin subsidiariedad)
    Si CPD es negativa: se incluye como subsidiaria
    """
    if respuesta_cpd == "POSITIVA":
        return "acumulativo"
    else:
        return "subsidiario"
```

---

# Flujo Completo Escenario 2

```mermaid
flowchart TD
    START[("Producto sin PPI<br/>con CA")] --> CHECK_CPD{¿Tiene CPD?}

    CHECK_CPD -->|Sí| SUB21["Subescenario 2.1<br/>CA + CPD"]
    CHECK_CPD -->|No| SUB22["Subescenario 2.2<br/>Solo CA"]

    SUB21 --> RESP21{Tipo Respuesta}
    SUB22 --> RESP22{Tipo Respuesta}

    %% Subescenario 2.1
    RESP21 -->|Sin resp/Incompleta| TEMPLATE_A1["Template CA-A<br/>CA → CPD (sub)"]
    RESP21 -->|Definitiva| EVAL21{Evaluar CA + CPD}

    EVAL21 -->|CA ❌ CPD ❌| TEMPLATE_A2["Template CA-A"]
    EVAL21 -->|CA ❌ CPD ✅| TEMPLATE_B["Template CA-B<br/>CA → CPD"]
    EVAL21 -->|CA ✅ CPD ❌| NO_PRES_21["NO Presentar<br/>⚠️ Posible CPD"]
    EVAL21 -->|CA ✅ CPD ✅| NO_PRES_22["NO Presentar"]

    TEMPLATE_A1 --> DUP_A1["⚠️ Duplicable CPD<br/>si impago"]
    TEMPLATE_A2 --> DUP_A2["⚠️ Duplicable CPD<br/>si impago"]
    TEMPLATE_B --> NO_DUP_B["❌ NO Duplicable"]
    NO_PRES_21 --> DUP_21["⚠️ Duplicable CPD<br/>si impago"]

    %% Subescenario 2.2
    RESP22 -->|Sin resp/Incompleta| TEMPLATE_C1["Template CA-C<br/>Solo CA"]
    RESP22 -->|Definitiva| EVAL22{¿CA Positiva?}

    EVAL22 -->|❌ No| TEMPLATE_C2["Template CA-C"]
    EVAL22 -->|✅ Sí| NO_PRES_23["NO Presentar"]

    TEMPLATE_C1 --> NO_DUP_C1["❌ NO Duplicable"]
    TEMPLATE_C2 --> NO_DUP_C2["❌ NO Duplicable"]

    classDef templateA fill:#1976D2,color:white
    classDef templateB fill:#00BCD4,color:white
    classDef templateC fill:#607D8B,color:white
    classDef noPresentar fill:#f44336,color:white
    classDef duplicable fill:#FF9800,color:black
    classDef noDuplicable fill:#FFEBEE,stroke:#f44336

    class TEMPLATE_A1,TEMPLATE_A2 templateA
    class TEMPLATE_B templateB
    class TEMPLATE_C1,TEMPLATE_C2 templateC
    class NO_PRES_21,NO_PRES_22,NO_PRES_23 noPresentar
    class DUP_A1,DUP_A2,DUP_21 duplicable
    class NO_DUP_B,NO_DUP_C1,NO_DUP_C2 noDuplicable
```

---

# Estructura de Datos

```json
{
  "caso_id": "string",
  "escenario": "2",
  "subescenario": "2.1 | 2.2",
  "producto": {
    "ppi": false,
    "ca": true,
    "cpd": true
  },
  "respuesta_banco": {
    "tipo": "sin_respuesta | definitiva | incompleta",
    "fecha": "2024-01-15",
    "ca": "positiva | negativa | null",
    "cpd": "positiva | negativa | null"
  },
  "condiciones_especiales": {
    "impago_acreditado": false
  },
  "demanda": {
    "presentar": true,
    "template": "CA-A | CA-B | CA-C",
    "suplico": [
      {"orden": 1, "tipo": "principal", "clausula": "CA"},
      {"orden": 2, "tipo": "subsidiario | acumulativo", "clausula": "CPD"}
    ]
  },
  "duplicacion": {
    "posible": true,
    "clausula": "CPD",
    "requiere_impago": true
  }
}
```

---

# Matriz de Decisión Rápida - Escenario 2

```
┌─────────────────────────────────────────────────────────────────┐
│                    ESCENARIO 2: DEMANDA CA                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 2.1 CA + CPD                                            │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ CA    │ CPD   │ Template │ Presentar │ Duplicable      │   │
│  │───────│───────│──────────│───────────│─────────────────│   │
│  │ ❌    │ ❌    │ CA-A     │ ✅        │ ⚠️ CPD+impago   │   │
│  │ ❌    │ ✅    │ CA-B     │ ✅        │ ❌              │   │
│  │ ✅    │ ❌    │ -        │ ❌        │ ⚠️ CPD+impago   │   │
│  │ ✅    │ ✅    │ -        │ ❌        │ ❌              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 2.2 Solo CA                                             │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │ CA    │ Template │ Presentar │ Duplicable              │   │
│  │───────│──────────│───────────│─────────────────────────│   │
│  │ ❌    │ CA-C     │ ✅        │ ❌                      │   │
│  │ ✅    │ -        │ ❌        │ ❌                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

# Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Presentar demanda / Aplicable |
| ❌ | No presentar / No aplicable |
| ⚠️ | Condicional (requiere impago acreditado) |
| CA | Comisión de Apertura |
| CPD | Cláusula de Posiciones Deudoras |
| sub | Subsidiario |
