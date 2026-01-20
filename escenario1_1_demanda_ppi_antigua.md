# Escenario 1.1: DEMANDA PPI (Reclamación Antigua)

> **Contexto:** Este escenario aplica a reclamaciones PPI realizadas con el flujo anterior. La diferencia principal es que **solo se evalúa la respuesta a PPI** para decidir si presentar demanda, y la duplicación **siempre requiere enviar nueva REJ**.

Se divide en 3 subescenarios según las cláusulas adicionales presentes:
- [1.1.1 PPI + CA + CPD](#111-producto-con-ppi--ca--cpd)
- [1.1.2 PPI + CPD](#112-producto-con-ppi--cpd)
- [1.1.3 PPI + CA](#113-producto-con-ppi--ca)

---

## Diferencias con Escenario 1 (Reclamación Nueva)

| Aspecto | Escenario 1 (Nuevo) | Escenario 1.1 (Antiguo) |
|---------|---------------------|-------------------------|
| Evaluación respuesta | Se evalúan todas las cláusulas | Solo se evalúa PPI |
| Duplicación | Directa o condicional | Siempre requiere nueva REJ |
| Prioridad suplico | CA primero (en algunos casos) | PPI siempre primero |
| Complejidad | Alta (múltiples combinaciones) | Baja (binaria: PPI sí/no) |

---

## Diagrama General del Flujo Antiguo

```mermaid
flowchart TD
    START[("DEMANDA PPI<br/>Reclamación Antigua")] --> CHECK{¿Qué cláusulas<br/>tiene el producto?}

    CHECK -->|PPI + CA + CPD| SUB1["Subescenario 1.1.1"]
    CHECK -->|PPI + CPD| SUB2["Subescenario 1.1.2"]
    CHECK -->|PPI + CA| SUB3["Subescenario 1.1.3"]

    SUB1 --> EVAL1{¿Respuesta PPI?}
    SUB2 --> EVAL2{¿Respuesta PPI?}
    SUB3 --> EVAL3{¿Respuesta PPI?}

    EVAL1 -->|Negativa/Sin resp/Incompleta| DEM1["Presentar Demanda<br/>🔄 Duplicable CA+CPD<br/>con nueva REJ"]
    EVAL1 -->|Positiva| NO1["NO Presentar<br/>Ver otros productos"]

    EVAL2 -->|Negativa/Sin resp/Incompleta| DEM2["Presentar Demanda<br/>🔄 Duplicable CPD<br/>con nueva REJ"]
    EVAL2 -->|Positiva| NO2["NO Presentar<br/>🔄 Duplicable CPD<br/>con nueva REJ"]

    EVAL3 -->|Negativa/Sin resp/Incompleta| DEM3["Presentar Demanda<br/>🔄 Duplicable CA<br/>con nueva REJ"]
    EVAL3 -->|Positiva| NO3["NO Presentar<br/>🔄 Duplicable CA<br/>con nueva REJ"]

    classDef presentar fill:#4CAF50,color:white
    classDef noPresentar fill:#f44336,color:white
    classDef duplicable fill:#2196F3,color:white

    class DEM1,DEM2,DEM3 presentar
    class NO1 noPresentar
    class NO2,NO3 duplicable
```

---

# 1.1.1 Producto con PPI + CA + CPD

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CA + CPD<br/>Reclamación Antigua")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template AA<br/>🔄 Duplicable CA+CPD<br/>con nueva REJ"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template AA<br/>🔄 Duplicable CA+CPD<br/>con nueva REJ"]
    RESPUESTA -->|Definitiva| DEF{¿Respuesta PPI?}

    DEF -->|❌ Negativa| CASO_A["(a) Template AA<br/>🔄 Duplicable CA+CPD<br/>con nueva REJ"]
    DEF -->|✅ Positiva| CASO_B["(b) NO PRESENTAR<br/>Ver otros productos<br/>para iniciar REJ"]

    classDef templateAA fill:#4CAF50,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN_RESP,INCOMP,CASO_A templateAA
    class CASO_B noPresentar
```

## Tabla de Decisión 1.1.1

| ID | Respuesta | PPI | Template | Presentar | Duplicable | Condición |
|----|-----------|-----|----------|-----------|------------|-----------|
| 0 | Sin respuesta | - | AA | ✅ | ✅ | CA+CPD con nueva REJ |
| a | Definitiva | ❌ | AA | ✅ | ✅ | CA+CPD con nueva REJ |
| b | Definitiva | ✅ | - | ❌ | - | Ver otros productos |
| 3 | Incompleta | - | AA | ✅ | ✅ | CA+CPD con nueva REJ |

## Template Suplico 1.1.1

### Template AA (PPI + CA + CPD Antiguo)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Subsidiariamente, nulidad Comisión Apertura
4. Más subsidiariamente, nulidad CPD
```

---

# 1.1.2 Producto con PPI + CPD

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CPD<br/>Reclamación Antigua")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template BB<br/>🔄 Duplicable CPD<br/>con nueva REJ"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template BB<br/>🔄 Duplicable CPD<br/>con nueva REJ"]
    RESPUESTA -->|Definitiva| DEF{¿Respuesta PPI?}

    DEF -->|❌ Negativa| CASO_A["(a) Template BB<br/>🔄 Duplicable CPD<br/>con nueva REJ"]
    DEF -->|✅ Positiva| CASO_C["(c) NO PRESENTAR<br/>🔄 Duplicable CPD<br/>con nueva REJ"]

    classDef templateBB fill:#9C27B0,color:white
    classDef noPresentar fill:#FF9800,color:white

    class SIN_RESP,INCOMP,CASO_A templateBB
    class CASO_C noPresentar
```

## Tabla de Decisión 1.1.2

| ID | Respuesta | PPI | Template | Presentar | Duplicable | Condición |
|----|-----------|-----|----------|-----------|------------|-----------|
| 0 | Sin respuesta | - | BB | ✅ | ✅ | CPD con nueva REJ |
| a | Definitiva | ❌ | BB | ✅ | ✅ | CPD con nueva REJ |
| c | Definitiva | ✅ | - | ❌ | ✅ | CPD con nueva REJ |
| 3 | Incompleta | - | BB | ✅ | ✅ | CPD con nueva REJ |

> **Nota importante:** En caso (c), aunque no se presenta demanda PPI, **sí se puede duplicar por CPD** enviando nueva REJ.

## Template Suplico 1.1.2

### Template BB (PPI + CPD Antiguo)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Subsidiariamente, nulidad CPD
```

---

# 1.1.3 Producto con PPI + CA

## Diagrama de Decisión

```mermaid
flowchart TD
    START[("PPI + CA<br/>Reclamación Antigua")] --> RESPUESTA{Tipo de Respuesta<br/>del Banco}

    RESPUESTA -->|Sin respuesta| SIN_RESP["Template CC<br/>🔄 Duplicable CA<br/>con nueva REJ"]
    RESPUESTA -->|Incompleta/Acuse| INCOMP["Template CC<br/>🔄 Duplicable CA<br/>con nueva REJ"]
    RESPUESTA -->|Definitiva| DEF{¿Respuesta PPI?}

    DEF -->|❌ Negativa| CASO_A["(a) Template CC<br/>🔄 Duplicable CA<br/>con nueva REJ"]
    DEF -->|✅ Positiva| CASO_B["(b) NO PRESENTAR<br/>🔄 Duplicable CA<br/>con nueva REJ"]

    classDef templateCC fill:#00BCD4,color:white
    classDef noPresentar fill:#FF9800,color:white

    class SIN_RESP,INCOMP,CASO_A templateCC
    class CASO_B noPresentar
```

## Tabla de Decisión 1.1.3

| ID | Respuesta | PPI | Template | Presentar | Duplicable | Condición |
|----|-----------|-----|----------|-----------|------------|-----------|
| 0 | Sin respuesta | - | CC | ✅ | ✅ | CA con nueva REJ |
| a | Definitiva | ❌ | CC | ✅ | ✅ | CA con nueva REJ |
| b | Definitiva | ✅ | - | ❌ | ✅ | CA con nueva REJ |
| 3 | Incompleta | - | CC | ✅ | ✅ | CA con nueva REJ |

> **Nota importante:** En caso (b), aunque no se presenta demanda PPI, **sí se puede duplicar por CA** enviando nueva REJ.

## Template Suplico 1.1.3

### Template CC (PPI + CA Antiguo)
```
1. Nulidad PPI
2. Subsidiariamente, anulabilidad error vicio consentimiento seguro
3. Subsidiariamente, nulidad Comisión de Apertura
```

---

# Resumen de Templates - Escenario 1.1 (Antiguo)

| Template | Subescenario | Cláusulas | Orden Suplico |
|----------|--------------|-----------|---------------|
| AA | 1.1.1 | PPI + CA + CPD | PPI → Error vicio → CA (sub) → CPD (más sub) |
| BB | 1.1.2 | PPI + CPD | PPI → Error vicio → CPD (sub) |
| CC | 1.1.3 | PPI + CA | PPI → Error vicio → CA (sub) |

---

# Reglas de Negocio - Escenario 1.1

## Regla 1: Decisión Simplificada (Solo PPI)
```python
def debe_presentar_demanda_antigua(respuesta_ppi):
    """
    En el flujo antiguo, solo importa la respuesta de PPI
    """
    if respuesta_ppi == "POSITIVA":
        return False
    # Sin respuesta, Negativa o Incompleta -> Presentar
    return True
```

## Regla 2: Duplicación Siempre con Nueva REJ
```python
def puede_duplicar_antigua(caso):
    """
    En el flujo antiguo, la duplicación SIEMPRE requiere nueva REJ
    """
    return {
        "puede_duplicar": True,
        "requiere_nueva_rej": True,
        "clausulas_duplicacion": determinar_clausulas_duplicacion(caso)
    }

def determinar_clausulas_duplicacion(caso):
    clausulas = []
    if caso.tiene_ca:
        clausulas.append("CA")
    if caso.tiene_cpd:
        clausulas.append("CPD")
    return clausulas
```

## Regla 3: Selección de Template Antiguo
```python
def seleccionar_template_antiguo(producto, respuesta_ppi):
    if respuesta_ppi == "POSITIVA":
        return None  # No presentar demanda

    tiene_ca = producto.get("ca", False)
    tiene_cpd = producto.get("cpd", False)

    if tiene_ca and tiene_cpd:
        return "AA"
    elif tiene_cpd and not tiene_ca:
        return "BB"
    elif tiene_ca and not tiene_cpd:
        return "CC"
    else:
        return "SOLO_PPI"  # Template básico solo PPI
```

## Regla 4: Flujo Post-Demanda Antigua
```python
def procesar_post_demanda_antigua(caso, resultado_demanda):
    """
    Después de la demanda PPI antigua, evaluar duplicación
    """
    if caso.duplicable:
        # Generar nueva REJ para las cláusulas restantes
        nueva_rej = {
            "tipo": "REJ_DUPLICACION",
            "clausulas": caso.clausulas_duplicacion,
            "origen": f"Duplicación de caso {caso.id}"
        }
        return nueva_rej
    return None
```

---

# Flujo de Duplicación Post-Demanda

```mermaid
flowchart TD
    SENT[("Sentencia<br/>Demanda PPI Antigua")] --> EVAL{Evaluar<br/>Duplicación}

    EVAL --> CHECK_CLAUS{¿Cláusulas<br/>restantes?}

    CHECK_CLAUS -->|CA + CPD| DUP_BOTH["Generar Nueva REJ<br/>para CA + CPD"]
    CHECK_CLAUS -->|Solo CPD| DUP_CPD["Generar Nueva REJ<br/>para CPD"]
    CHECK_CLAUS -->|Solo CA| DUP_CA["Generar Nueva REJ<br/>para CA"]
    CHECK_CLAUS -->|Ninguna| FIN["Caso Cerrado"]

    DUP_BOTH --> NUEVA_DEM1["Nueva Demanda<br/>(Escenario 2 o 3)"]
    DUP_CPD --> NUEVA_DEM2["Nueva Demanda CPD<br/>(Escenario 3)"]
    DUP_CA --> NUEVA_DEM3["Nueva Demanda CA<br/>(Escenario 2)"]

    classDef rej fill:#FF9800,color:white
    classDef demanda fill:#4CAF50,color:white

    class DUP_BOTH,DUP_CPD,DUP_CA rej
    class NUEVA_DEM1,NUEVA_DEM2,NUEVA_DEM3 demanda
```

---

# Estructura de Datos

```json
{
  "caso_id": "string",
  "tipo_reclamacion": "antigua",
  "escenario": "1.1",
  "subescenario": "1.1.1 | 1.1.2 | 1.1.3",
  "producto": {
    "ppi": true,
    "ca": true,
    "cpd": true
  },
  "respuesta_banco": {
    "tipo": "sin_respuesta | definitiva | incompleta",
    "fecha": "2024-01-15",
    "ppi": "positiva | negativa | null"
  },
  "demanda": {
    "presentar": true,
    "template": "AA | BB | CC",
    "suplico": [
      {"orden": 1, "tipo": "principal", "clausula": "PPI"},
      {"orden": 2, "tipo": "subsidiario", "clausula": "error_vicio"},
      {"orden": 3, "tipo": "subsidiario", "clausula": "CA"},
      {"orden": 4, "tipo": "mas_subsidiario", "clausula": "CPD"}
    ]
  },
  "duplicacion": {
    "posible": true,
    "requiere_nueva_rej": true,
    "clausulas": ["CA", "CPD"]
  }
}
```

---

# Comparativa Visual: Escenario 1 vs 1.1

```mermaid
flowchart LR
    subgraph NUEVO["Escenario 1 (Nuevo)"]
        direction TB
        N1["Evaluar PPI"] --> N2["Evaluar CA"]
        N2 --> N3["Evaluar CPD"]
        N3 --> N4["8 Templates<br/>según combinación"]
    end

    subgraph ANTIGUO["Escenario 1.1 (Antiguo)"]
        direction TB
        A1["Evaluar solo PPI"] --> A2{¿PPI Positiva?}
        A2 -->|Sí| A3["No Presentar"]
        A2 -->|No| A4["3 Templates<br/>según cláusulas"]
    end

    NUEVO -.->|"Más complejo<br/>Más preciso"| ANTIGUO
    ANTIGUO -.->|"Más simple<br/>Siempre REJ"| NUEVO

    style NUEVO fill:#E3F2FD
    style ANTIGUO fill:#FFF3E0
```

---

# Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Presentar demanda / Duplicable |
| ❌ | No presentar demanda |
| 🔄 | Duplicable con nueva REJ |
| REJ | Reclamación Extrajudicial |
| PPI | Seguro de Protección de Pagos |
| CA | Comisión de Apertura |
| CPD | Cláusula de Posiciones Deudoras |
