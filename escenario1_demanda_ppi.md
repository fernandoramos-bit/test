# Escenario 1: DEMANDA PPI

Este escenario aplica cuando el producto contiene **PPI (Seguro de Protección de Pagos)** como cláusula principal a reclamar.

Se divide en 3 subescenarios según las cláusulas adicionales presentes:
- [1.1 PPI + CA + CPD](#11-producto-con-ppi--ca--cpd)
- [1.2 PPI + CPD](#12-producto-con-ppi--cpd-sin-ca)
- [1.3 PPI + CA](#13-producto-con-ppi--ca-sin-cpd)

---

## Diagrama de Selección de Subescenario

```mermaid
flowchart TD
    START[("DEMANDA PPI<br/>Escenario 1")] --> CHECK{¿Qué cláusulas<br/>tiene el producto?}

    CHECK -->|PPI + CA + CPD| SUB1["Subescenario 1.1"]
    CHECK -->|PPI + CPD| SUB2["Subescenario 1.2"]
    CHECK -->|PPI + CA| SUB3["Subescenario 1.3"]
    CHECK -->|Solo PPI| SUB4["Demanda PPI Simple<br/>(no documentado)"]

    SUB1 --> LINK1["Ver sección 1.1"]
    SUB2 --> LINK2["Ver sección 1.2"]
    SUB3 --> LINK3["Ver sección 1.3"]

    classDef sub1 fill:#4CAF50,color:white
    classDef sub2 fill:#2196F3,color:white
    classDef sub3 fill:#FF9800,color:white

    class SUB1 sub1
    class SUB2 sub2
    class SUB3 sub3
```

---

# 1.1 Producto con PPI + CA + CPD

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CA + CPD")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template A<br/>✅ Duplicable PPI+CPD<br/>Si estiman PPI → 3ª por CPD"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template A<br/>✅ Duplicable PPI+CPD"]
    RESPUESTA -->|Definitiva| DEF{Analizar<br/>Respuestas}

    DEF --> CHECK_CA{¿CA Positiva?}

    %% CA NEGATIVA
    CHECK_CA -->|❌ No| CA_NEG{¿PPI?}
    CA_NEG -->|❌ No| PPI_NEG_CA_NEG{¿CPD?}
    CA_NEG -->|✅ Sí| PPI_POS_CA_NEG{¿CPD?}

    PPI_NEG_CA_NEG -->|❌ No| CASO_A["(a) Template A<br/>✅ Duplicable PPI+CPD"]
    PPI_NEG_CA_NEG -->|✅ Sí| CASO_B["(b) Template A<br/>✅ Duplicable PPI+CPD"]
    PPI_POS_CA_NEG -->|❌ No| CASO_F["(f) Template A<br/>✅ Duplicable PPI+CPD"]
    PPI_POS_CA_NEG -->|✅ Sí| CASO_E["(e) Template A<br/>✅ Duplicable PPI+CPD"]

    %% CA POSITIVA
    CHECK_CA -->|✅ Sí| CA_POS{¿PPI?}
    CA_POS -->|❌ No| PPI_NEG_CA_POS{¿CPD?}
    CA_POS -->|✅ Sí| PPI_POS_CA_POS{¿CPD?}

    PPI_NEG_CA_POS -->|❌ No| CASO_D["(d) Template C<br/>⚠️ Duplicable CPD<br/>solo si impago acreditado"]
    PPI_NEG_CA_POS -->|✅ Sí| CASO_C["(c) Template B<br/>❌ NO Duplicable"]
    PPI_POS_CA_POS -->|❌ No| CASO_H["Evaluar solo CPD<br/>si impago acreditado"]
    PPI_POS_CA_POS -->|✅ Sí| CASO_G["(g) NO PRESENTAR"]

    classDef templateA fill:#4CAF50,color:white
    classDef templateB fill:#2196F3,color:white
    classDef templateC fill:#FF9800,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN_RESP,INCOMP,CASO_A,CASO_B,CASO_E,CASO_F templateA
    class CASO_C templateB
    class CASO_D templateC
    class CASO_G,CASO_H noPresentar
```

## Tabla de Decisión 1.1

| ID | Respuesta | PPI | CA | CPD | Template | Duplicable | Condición |
|----|-----------|-----|----|----|----------|------------|-----------|
| 0 | Sin respuesta | - | - | - | A | ✅ | PPI+CPD; si estiman PPI → 3ª CPD |
| a | Definitiva | ❌ | ❌ | ❌ | A | ✅ | PPI+CPD |
| b | Definitiva | ❌ | ❌ | ✅ | A | ✅ | PPI+CPD |
| c | Definitiva | ❌ | ✅ | ✅ | B | ❌ | - |
| d | Definitiva | ❌ | ✅ | ❌ | C | ⚠️ | Solo CPD si impago acreditado |
| e | Definitiva | ✅ | ❌ | ✅ | A | ✅ | PPI+CPD |
| f | Definitiva | ✅ | ❌ | ❌ | A | ✅ | PPI+CPD |
| g | Definitiva | ✅ | ✅ | ✅ | ❌ | - | NO SE PRESENTA |
| 8 | Incompleta | - | - | - | A | ✅ | PPI+CPD |

## Templates Suplico 1.1

### Template A (CA Negativa - Prioridad CA)
```
1. Nulidad Comisión Apertura
2. Subsidiariamente, nulidad PPI
3. Subsidiariamente, anulabilidad error vicio consentimiento seguro
4. Más subsidiariamente, nulidad CPD
```

### Template B (CA y CPD Positivas)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Nulidad Comisión Apertura
4. Nulidad CPD
```

### Template C (CA Positiva, CPD Negativa)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Nulidad Comisión Apertura
4. Más subsidiariamente, nulidad CPD
```

---

# 1.2 Producto con PPI + CPD (sin CA)

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CPD")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template D<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template D<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    RESPUESTA -->|Definitiva| DEF{Analizar<br/>Respuestas}

    DEF --> CHECK_PPI{¿PPI Positiva?}

    CHECK_PPI -->|❌ No| PPI_NEG{¿CPD?}
    CHECK_PPI -->|✅ Sí| PPI_POS{¿CPD?}

    PPI_NEG -->|❌ No| CASO_A["(a) Template D<br/>⚠️ Duplicable CPD<br/>si impago acreditado"]
    PPI_NEG -->|✅ Sí| CASO_B["(b) Template E<br/>❌ NO Duplicable"]

    PPI_POS -->|❌ No| CASO_C["(c) NO PRESENTAR<br/>⚠️ Posible demanda solo CPD<br/>si impago acreditado"]
    PPI_POS -->|✅ Sí| CASO_D["(d) NO PRESENTAR"]

    classDef templateD fill:#9C27B0,color:white
    classDef templateE fill:#00BCD4,color:white
    classDef noPresentar fill:#f44336,color:white
    classDef condicional fill:#FF9800,color:white

    class SIN_RESP,INCOMP,CASO_A templateD
    class CASO_B templateE
    class CASO_D noPresentar
    class CASO_C condicional
```

## Tabla de Decisión 1.2

| ID | Respuesta | PPI | CPD | Template | Duplicable | Condición |
|----|-----------|-----|-----|----------|------------|-----------|
| 0 | Sin respuesta | - | - | D | ⚠️ | CPD si impago acreditado |
| a | Definitiva | ❌ | ❌ | D | ⚠️ | CPD si impago acreditado |
| b | Definitiva | ❌ | ✅ | E | ❌ | - |
| c | Definitiva | ✅ | ❌ | ❌ | ⚠️ | Solo demanda CPD si impago acreditado |
| d | Definitiva | ✅ | ✅ | ❌ | - | NO SE PRESENTA |
| 5 | Incompleta | - | - | D | ⚠️ | CPD si impago acreditado |

## Templates Suplico 1.2

### Template D (PPI Negativa o Sin Respuesta)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Más subsidiariamente, nulidad CPD
```

### Template E (PPI Negativa, CPD Positiva)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Nulidad CPD
```

> **Nota:** En caso (c), no se presenta demanda PPI pero se puede presentar **demanda independiente de CPD** si se acredita el cobro de la comisión.

---

# 1.3 Producto con PPI + CA (sin CPD)

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CA")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template F<br/>✅ Duplicable por CA"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template F<br/>✅ Duplicable por CA"]
    RESPUESTA -->|Definitiva| DEF{Analizar<br/>Respuestas}

    DEF --> CHECK_PPI{¿PPI Positiva?}

    CHECK_PPI -->|❌ No| PPI_NEG{¿CA?}
    CHECK_PPI -->|✅ Sí| PPI_POS{¿CA?}

    PPI_NEG -->|❌ No| CASO_A["(a) Template F<br/>✅ Duplicable por CA"]
    PPI_NEG -->|✅ Sí| CASO_C["(c) Template H<br/>❌ NO Duplicable"]

    PPI_POS -->|❌ No| CASO_B["(b) Template G<br/>❌ NO Duplicable"]
    PPI_POS -->|✅ Sí| CASO_D["(d) NO PRESENTAR"]

    classDef templateF fill:#8BC34A,color:white
    classDef templateG fill:#3F51B5,color:white
    classDef templateH fill:#795548,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN_RESP,INCOMP,CASO_A templateF
    class CASO_B templateG
    class CASO_C templateH
    class CASO_D noPresentar
```

## Tabla de Decisión 1.3

| ID | Respuesta | PPI | CA | Template | Duplicable | Condición |
|----|-----------|-----|----|----------|------------|-----------|
| 0 | Sin respuesta | - | - | F | ✅ | Por CA |
| a | Definitiva | ❌ | ❌ | F | ✅ | Por CA |
| b | Definitiva | ✅ | ❌ | G | ❌ | - |
| c | Definitiva | ❌ | ✅ | H | ❌ | - |
| d | Definitiva | ✅ | ✅ | ❌ | - | NO SE PRESENTA |
| 5 | Incompleta | - | - | F | ✅ | Por CA |

## Templates Suplico 1.3

### Template F (PPI y CA Negativas o Sin Respuesta)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Subsidiariamente, nulidad Comisión Apertura
```

### Template G (PPI Positiva, CA Negativa)
```
1. Nulidad Comisión Apertura
2. Nulidad PPI
3. Subsidiariamente, anulabilidad error vicio consentimiento seguro
```

### Template H (PPI Negativa, CA Positiva)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Nulidad Comisión Apertura
```

---

# Resumen de Templates - Escenario 1

| Template | Subescenario | Contexto | Orden Suplico |
|----------|--------------|----------|---------------|
| A | 1.1 | CA negativa (prioridad CA) | CA → PPI → Error vicio → CPD |
| B | 1.1 | CA y CPD positivas | PPI → Error vicio → CA → CPD |
| C | 1.1 | CA positiva, CPD negativa | PPI → Error vicio → CA → CPD (más sub) |
| D | 1.2 | PPI negativa o sin respuesta | PPI → Error vicio → CPD (más sub) |
| E | 1.2 | PPI negativa, CPD positiva | PPI → Error vicio → CPD |
| F | 1.3 | PPI y CA negativas | PPI → Error vicio → CA (sub) |
| G | 1.3 | PPI positiva, CA negativa | CA → PPI → Error vicio |
| H | 1.3 | PPI negativa, CA positiva | PPI → Error vicio → CA |

---

# Reglas de Negocio Globales

## Regla 1: Tratamiento del Silencio
```python
def normalizar_respuesta(respuesta):
    if respuesta is None or respuesta == "no_contestada" or respuesta == "":
        return "NEGATIVA"
    return respuesta
```

## Regla 2: Condición de Duplicación CPD
```python
def puede_duplicar_cpd(caso):
    return caso.cpd_reclamable and caso.impago_acreditado == True
```

## Regla 3: Bloqueo Total
```python
def debe_presentar_demanda(respuestas, clausulas_producto):
    # Si todas las cláusulas del producto tienen respuesta positiva
    todas_positivas = all(
        respuestas.get(clausula) == "POSITIVA"
        for clausula in clausulas_producto
    )
    return not todas_positivas
```

## Regla 4: Selección de Subescenario
```python
def seleccionar_subescenario(producto):
    tiene_ppi = producto.get("ppi", False)
    tiene_ca = producto.get("ca", False)
    tiene_cpd = producto.get("cpd", False)

    if tiene_ppi and tiene_ca and tiene_cpd:
        return "1.1"
    elif tiene_ppi and tiene_cpd and not tiene_ca:
        return "1.2"
    elif tiene_ppi and tiene_ca and not tiene_cpd:
        return "1.3"
    elif tiene_ppi:
        return "1.0"  # Solo PPI
    else:
        return None  # No es escenario de demanda PPI
```

---

# Estructura de Datos

```json
{
  "caso_id": "string",
  "escenario": "1",
  "subescenario": "1.1 | 1.2 | 1.3",
  "producto": {
    "ppi": true,
    "ca": true,
    "cpd": true
  },
  "respuesta_banco": {
    "tipo": "sin_respuesta | definitiva | incompleta",
    "fecha": "2024-01-15",
    "ppi": "positiva | negativa | null",
    "ca": "positiva | negativa | null",
    "cpd": "positiva | negativa | null"
  },
  "condiciones_especiales": {
    "impago_acreditado": false
  },
  "demanda": {
    "presentar": true,
    "template": "A",
    "suplico": [
      {"orden": 1, "tipo": "principal", "clausula": "CA"},
      {"orden": 2, "tipo": "subsidiario", "clausula": "PPI"},
      {"orden": 3, "tipo": "subsidiario", "clausula": "error_vicio"},
      {"orden": 4, "tipo": "mas_subsidiario", "clausula": "CPD"}
    ]
  },
  "duplicacion": {
    "posible": true,
    "condicion": "PPI+CPD",
    "requiere_impago": false
  }
}
```

---

# Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Duplicable sin condiciones |
| ⚠️ | Duplicable con condición (impago acreditado) |
| ❌ | No duplicable / No presentar |
| PPI | Seguro de Protección de Pagos |
| CA | Comisión de Apertura |
| CPD | Cláusula de Posiciones Deudoras |
