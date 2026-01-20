# Escenario 3: DEMANDA PRÉSTAMOS ABUSIVOS

Este escenario aplica cuando el producto contiene cláusulas de **préstamos abusivos** (intereses remuneratorios abusivos o usura).

Se divide en 2 categorías principales:
- [3.1 Microcréditos](#31-préstamos-abusivos-microcréditos) - Lógica simple, nunca duplicable
- [3.2 Créditos](#32-préstamos-abusivos-créditos) - Lógica compleja, múltiples combinaciones

---

## Diagrama de Selección de Categoría

```mermaid
flowchart TD
    START[("DEMANDA<br/>PRÉSTAMOS ABUSIVOS<br/>Escenario 3")] --> TIPO{Tipo de<br/>Producto}

    TIPO -->|Microcrédito| MC["3.1 MICROCRÉDITOS<br/>❌ Nunca duplicable"]
    TIPO -->|Crédito/Préstamo| CR["3.2 CRÉDITOS<br/>⚠️ Duplicable condicional"]

    MC --> MC_SUB{Cláusulas<br/>adicionales}
    CR --> CR_SUB{Cláusulas<br/>adicionales}

    MC_SUB -->|+ CPD| MC1["3.1.1"]
    MC_SUB -->|Solo| MC2["3.1.2"]

    CR_SUB -->|+ PPI + CA + CPD| CR1["3.2.1"]
    CR_SUB -->|+ PPI + CPD| CR2["3.2.2"]
    CR_SUB -->|+ PPI + CA| CR3["3.2.3"]
    CR_SUB -->|+ PPI| CR4["3.2.4"]
    CR_SUB -->|+ CA + CPD| CR5["3.2.5"]
    CR_SUB -->|+ CA| CR6["3.2.6"]
    CR_SUB -->|+ CPD| CR7["3.2.7"]

    classDef micro fill:#9C27B0,color:white
    classDef credito fill:#FF5722,color:white

    class MC,MC1,MC2 micro
    class CR,CR1,CR2,CR3,CR4,CR5,CR6,CR7 credito
```

---

## Regla Especial: Respuesta Positiva a Préstamos Abusivos

> **IMPORTANTE:** Si la respuesta a Préstamos Abusivos es **POSITIVA**, el contrato se considera **anulado** y **NO SE PRESENTA DEMANDA** independientemente de las otras cláusulas. Esto aplica a TODOS los subescenarios.

```mermaid
flowchart LR
    RESP{¿Préstamos Abusivos<br/>POSITIVA?}
    RESP -->|Sí| NO["❌ NO PRESENTAR<br/>Contrato anulado"]
    RESP -->|No| CONT["Continuar evaluación<br/>otras cláusulas"]

    style NO fill:#f44336,color:white
```

---

# 3.1 PRÉSTAMOS ABUSIVOS (MICROCRÉDITOS)

> **Característica principal:** Los microcréditos **NUNCA son duplicables**, independientemente de las cláusulas o respuestas.

## Índice 3.1
- [3.1.1 Microcréditos + CPD](#311-microcréditos--cpd)
- [3.1.2 Solo Microcréditos](#312-solo-microcréditos)

---

## 3.1.1 Microcréditos + CPD

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Microcréditos + CPD")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template MC-A<br/>❌ NO Duplicable"]
    RESPUESTA -->|Incompleta| INC["Template MC-A<br/>❌ NO Duplicable"]
    RESPUESTA -->|Definitiva| DEF{¿Microcréditos<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR<br/>Contrato anulado"]
    DEF -->|❌ No| EVAL_CPD{¿CPD?}

    EVAL_CPD -->|❌ No| CASO_A["(a) Template MC-A<br/>❌ NO Duplicable"]
    EVAL_CPD -->|✅ Sí| CASO_B["(b) Template MC-A<br/>❌ NO Duplicable"]

    classDef template fill:#9C27B0,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN,INC,CASO_A,CASO_B template
    class NO_PRES noPresentar
```

### Tabla de Decisión 3.1.1

| ID | Respuesta | Microcréditos | CPD | Template | Presentar | Duplicable |
|----|-----------|---------------|-----|----------|-----------|------------|
| 0 | Sin respuesta | - | - | MC-A | ✅ | ❌ |
| a | Definitiva | ❌ | ❌ | MC-A | ✅ | ❌ |
| b | Definitiva | ❌ | ✅ | MC-A | ✅ | ❌ |
| c | Definitiva | ✅ | ❌ | - | ❌ | - |
| d | Definitiva | ✅ | ✅ | - | ❌ | - |
| 5 | Incompleta | - | - | MC-A | ✅ | ❌ |

### Template MC-A (Microcréditos + CPD)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CPD
```

---

## 3.1.2 Solo Microcréditos

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Solo Microcréditos")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template MC-B<br/>❌ NO Duplicable"]
    RESPUESTA -->|Incompleta| INC["Template MC-B<br/>❌ NO Duplicable"]
    RESPUESTA -->|Definitiva| DEF{¿Microcréditos<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR"]
    DEF -->|❌ No| CASO_A["(a) Template MC-B<br/>❌ NO Duplicable"]

    classDef template fill:#9C27B0,color:white
    classDef noPresentar fill:#f44336,color:white

    class SIN,INC,CASO_A template
    class NO_PRES noPresentar
```

### Tabla de Decisión 3.1.2

| ID | Respuesta | Microcréditos | Template | Presentar | Duplicable |
|----|-----------|---------------|----------|-----------|------------|
| 0 | Sin respuesta | - | MC-B | ✅ | ❌ |
| a | Definitiva | ❌ | MC-B | ✅ | ❌ |
| b | Definitiva | ✅ | - | ❌ | - |
| 3 | Incompleta | - | MC-B | ✅ | ❌ |

### Template MC-B (Solo Microcréditos)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
```

---

## Resumen Templates 3.1 Microcréditos

| Template | Subescenario | Suplico | Duplicable |
|----------|--------------|---------|------------|
| MC-A | 3.1.1 | Intereses → Usura → CPD | ❌ Nunca |
| MC-B | 3.1.2 | Intereses → Usura | ❌ Nunca |

---

# 3.2 PRÉSTAMOS ABUSIVOS (CRÉDITOS)

> **Característica principal:** Los créditos pueden ser **duplicables** bajo condiciones específicas relacionadas con el resultado de la sentencia.

## Índice 3.2
- [3.2.1 Créditos + PPI + CA + CPD](#321-créditos--ppi--ca--cpd) - Hasta 2 duplicaciones
- [3.2.2 Créditos + PPI + CPD](#322-créditos--ppi--cpd)
- [3.2.3 Créditos + PPI + CA](#323-créditos--ppi--ca)
- [3.2.4 Créditos + PPI](#324-créditos--ppi)
- [3.2.5 Créditos + CA + CPD](#325-créditos--ca--cpd)
- [3.2.6 Créditos + CA](#326-créditos--ca)
- [3.2.7 Créditos + CPD](#327-créditos--cpd)

---

## 3.2.1 Créditos + PPI + CA + CPD

> **El subescenario más complejo.** Puede tener hasta **2 duplicaciones** en cascada.

### Condición de Duplicación Principal
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por CA:
   → Duplicar por PPI + CPD

   SI 2ª demanda ESTIMATORIA por PPI:
   → Duplicar por CPD (si impago acreditado)
```

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Créditos + PPI + CA + CPD")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template CR-A<br/>⚠️ Duplicable x2"]
    RESPUESTA -->|Incompleta| INC["Template CR-A<br/>⚠️ Duplicable x2"]
    RESPUESTA -->|Definitiva| DEF{¿Créditos<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["(g) NO PRESENTAR<br/>Contrato anulado"]
    DEF -->|❌ No| EVAL{Evaluar<br/>CA, PPI, CPD}

    EVAL --> CA{¿CA?}

    CA -->|❌ No| CA_NEG{PPI + CPD}
    CA -->|✅ Sí| CA_POS{PPI + CPD}

    CA_NEG -->|❌❌| CASO_A["(a) Template CR-A<br/>⚠️ Dup x2"]
    CA_NEG -->|❌✅| CASO_C["(c) Template CR-B<br/>⚠️ Dup PPI+CPD"]
    CA_NEG -->|✅❌| CASO_F["(f) Template CR-C<br/>⚠️ Dup CA"]
    CA_NEG -->|✅✅| CASO_G2["(g) Template CR-D<br/>❌ NO Dup"]

    CA_POS -->|❌❌| CASO_B["(b) Template CR-D<br/>❌ NO Dup"]
    CA_POS -->|❌✅| CASO_D["(d) Template CR-D<br/>❌ NO Dup"]
    CA_POS -->|✅❌| CASO_H["(h) Template CR-D<br/>❌ NO Dup"]
    CA_POS -->|✅✅| CASO_E["(e) Template CR-D<br/>❌ NO Dup"]

    classDef dupX2 fill:#4CAF50,color:white
    classDef dupX1 fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A dupX2
    class CASO_C,CASO_F dupX1
    class CASO_B,CASO_D,CASO_E,CASO_G2,CASO_H noDup
    class NO_PRES noPres
```

### Tabla de Decisión 3.2.1

| ID | Créditos | CA | PPI | CPD | Template | Duplicable | Condición |
|----|----------|----|----|-----|----------|------------|-----------|
| 0 | - | - | - | - | CR-A | ⚠️x2 | Desest. Int + Est. CA → PPI+CPD; Est. PPI → CPD |
| a | ❌ | ❌ | ❌ | ❌ | CR-A | ⚠️x2 | Igual que 0 |
| b | ❌ | ✅ | ❌ | ❌ | CR-D | ❌ | - |
| c | ❌ | ❌ | ❌ | ✅ | CR-B | ⚠️ | Desest. Int + Est. CA → PPI+CPD |
| d | ❌ | ✅ | ❌ | ✅ | CR-D | ❌ | - |
| e | ❌ | ✅ | ✅ | ✅ | CR-D | ❌ | - |
| f | ❌ | ❌ | ✅ | ❌ | CR-C | ⚠️ | Desest. Int + Est. PPI+CPD → CA |
| g | ❌ | ❌ | ✅ | ✅ | CR-D | ❌ | - |
| h | ❌ | ✅ | ✅ | ❌ | CR-D | ❌ | - |
| i | ✅ | * | * | * | - | ❌ | NO PRESENTAR |

### Templates 3.2.1

#### Template CR-A (Todo negativo - Máxima duplicación)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
6. Más subsidiariamente, nulidad CPD
```

#### Template CR-B (CA negativa, CPD positiva)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, nulidad CPD
```

#### Template CR-C (CA negativa, PPI positiva, CPD negativa)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, nulidad CPD
5. Más subsidiariamente, nulidad CA
```

#### Template CR-D (CA positiva o múltiples positivas - Sin duplicación)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, nulidad CPD
```

---

## 3.2.2 Créditos + PPI + CPD

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por PPI:
   → Duplicar por CPD (si impago acreditado)
```

### Tabla de Decisión 3.2.2

| ID | Créditos | PPI | CPD | Template | Duplicable | Condición |
|----|----------|-----|-----|----------|------------|-----------|
| 0 | - | - | - | CR-E | ⚠️ | Desest. Int + Est. PPI → CPD (impago) |
| a | ❌ | ❌ | ❌ | CR-E | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | CR-F | ❌ | - |
| c | ❌ | ❌ | ✅ | CR-F | ❌ | - |
| d | ❌ | ✅ | ✅ | CR-F | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 3.2.2

#### Template CR-E (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento PPI
5. Más subsidiariamente, nulidad CPD
```

#### Template CR-F (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI
4. Subsidiariamente, nulidad CPD
```

---

## 3.2.3 Créditos + PPI + CA

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por PPI:
   → Duplicar por CA
```

### Tabla de Decisión 3.2.3

| ID | Créditos | PPI | CA | Template | Duplicable | Condición |
|----|----------|-----|----|----------|------------|-----------|
| 0 | - | - | - | CR-G | ⚠️ | Desest. Int + Est. PPI → CA |
| a | ❌ | ❌ | ❌ | CR-G | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | CR-H | ❌ | - |
| c | ❌ | ❌ | ✅ | CR-H | ❌ | - |
| d | ❌ | ✅ | ✅ | CR-H | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 3.2.3

#### Template CR-G (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento PPI
5. Más subsidiariamente, nulidad CA
```

#### Template CR-H (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI o, subsidiariamente, anulabilidad error vicio consentimiento seguro
4. Subsidiariamente, nulidad CA
```

---

## 3.2.4 Créditos + PPI

### Tabla de Decisión 3.2.4

| ID | Créditos | PPI | Template | Duplicable |
|----|----------|-----|----------|------------|
| 0 | - | - | CR-I | ❌ |
| a | ❌ | ❌ | CR-I | ❌ |
| b | ❌ | ✅ | CR-J | ❌ |
| c | ✅ | * | - | NO PRESENTAR |

### Templates 3.2.4

#### Template CR-I (PPI negativa o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
```

#### Template CR-J (PPI positiva)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
```

---

## 3.2.5 Créditos + CA + CPD

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por CA:
   → Duplicar por CPD (si impago acreditado)
```

### Tabla de Decisión 3.2.5

| ID | Créditos | CA | CPD | Template | Duplicable | Condición |
|----|----------|----|----|----------|------------|-----------|
| 0 | - | - | - | CR-K | ⚠️ | Desest. Int + Est. CA → CPD (impago) |
| a | ❌ | ❌ | ❌ | CR-K | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | CR-L | ❌ | - |
| c | ❌ | ❌ | ✅ | CR-L | ❌ | - |
| d | ❌ | ✅ | ✅ | CR-L | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 3.2.5

#### Template CR-K (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad CPD
```

#### Template CR-L (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad CA
4. Subsidiariamente, nulidad CPD
```

---

## 3.2.6 Créditos + CA

### Tabla de Decisión 3.2.6

| ID | Créditos | CA | Template | Duplicable |
|----|----------|-----|----------|------------|
| 0 | - | - | CR-M | ❌ |
| a | ❌ | ❌ | CR-M | ❌ |
| b | ❌ | ✅ | CR-M | ❌ |
| c | ✅ | * | - | NO PRESENTAR |

### Template CR-M (Créditos + CA)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
```

---

## 3.2.7 Créditos + CPD

### Tabla de Decisión 3.2.7

| ID | Créditos | CPD | Template | Duplicable |
|----|----------|-----|----------|------------|
| 0 | - | - | CR-N | ❌ |
| a | ❌ | ❌ | CR-N | ❌ |
| b | ❌ | ✅ | CR-N | ❌ |
| d | ✅ | * | - | NO PRESENTAR |

### Template CR-N (Créditos + CPD)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CPD
```

---

# Resumen Completo Templates Escenario 3

## 3.1 Microcréditos (2 templates)

| Template | Cláusulas | Duplicable |
|----------|-----------|------------|
| MC-A | Micro + CPD | ❌ Nunca |
| MC-B | Solo Micro | ❌ Nunca |

## 3.2 Créditos (14 templates)

| Template | Subescenario | Cláusulas | Duplicable |
|----------|--------------|-----------|------------|
| CR-A | 3.2.1 | Cred+PPI+CA+CPD (todo neg) | ⚠️x2 |
| CR-B | 3.2.1 | CA neg, CPD pos | ⚠️ PPI+CPD |
| CR-C | 3.2.1 | CA neg, PPI pos | ⚠️ CA |
| CR-D | 3.2.1 | CA pos o varios pos | ❌ |
| CR-E | 3.2.2 | Cred+PPI+CPD (neg) | ⚠️ CPD |
| CR-F | 3.2.2 | Alguno pos | ❌ |
| CR-G | 3.2.3 | Cred+PPI+CA (neg) | ⚠️ CA |
| CR-H | 3.2.3 | Alguno pos | ❌ |
| CR-I | 3.2.4 | Cred+PPI (neg) | ❌ |
| CR-J | 3.2.4 | PPI pos | ❌ |
| CR-K | 3.2.5 | Cred+CA+CPD (neg) | ⚠️ CPD |
| CR-L | 3.2.5 | Alguno pos | ❌ |
| CR-M | 3.2.6 | Cred+CA | ❌ |
| CR-N | 3.2.7 | Cred+CPD | ❌ |

---

# Flujo de Duplicación Escenario 3.2

```mermaid
flowchart TD
    SENT1[("SENTENCIA<br/>1ª Demanda Créditos")] --> EVAL{Resultado<br/>Intereses}

    EVAL -->|Estimatoria| FIN1["✅ Contrato anulado<br/>Caso cerrado"]
    EVAL -->|Desestimatoria| CHECK{¿Qué se estimó?}

    CHECK -->|CA Estimada| DUP1["🔄 Duplicar por<br/>PPI + CPD"]
    CHECK -->|PPI Estimada| DUP2["🔄 Duplicar por<br/>CA o CPD"]
    CHECK -->|Nada Estimado| FIN2["❌ Sin duplicación<br/>posible"]

    DUP1 --> SENT2[("SENTENCIA<br/>2ª Demanda")]

    SENT2 --> EVAL2{¿PPI Estimada?}
    EVAL2 -->|Sí| DUP3["🔄 3ª Duplicación<br/>por CPD"]
    EVAL2 -->|No| FIN3["Caso cerrado"]

    DUP3 --> IMPAGO{¿Impago<br/>acreditado?}
    IMPAGO -->|Sí| SENT3["3ª Demanda CPD"]
    IMPAGO -->|No| FIN4["No procede"]

    classDef sentencia fill:#1976D2,color:white
    classDef duplicar fill:#FF9800,color:white
    classDef fin fill:#607D8B,color:white

    class SENT1,SENT2,SENT3 sentencia
    class DUP1,DUP2,DUP3 duplicar
    class FIN1,FIN2,FIN3,FIN4 fin
```

---

# Reglas de Negocio - Escenario 3

## Regla 1: Anulación por Préstamos Abusivos
```python
def debe_presentar_demanda_prestamos(respuesta_prestamos):
    """
    Si préstamos abusivos es positivo, el contrato está anulado.
    No se presenta demanda independientemente de otras cláusulas.
    """
    if respuesta_prestamos == "POSITIVA":
        return False
    return True
```

## Regla 2: Selección Microcréditos vs Créditos
```python
def seleccionar_tipo_prestamo(producto):
    if producto.tipo == "microcredito":
        return "3.1"  # Nunca duplicable
    elif producto.tipo in ["credito", "prestamo_consumo"]:
        return "3.2"  # Potencialmente duplicable
    return None
```

## Regla 3: Duplicación Condicional Créditos
```python
def puede_duplicar_creditos(caso, sentencia):
    """
    La duplicación en créditos depende del resultado de la sentencia
    """
    if sentencia.intereses == "DESESTIMATORIA":
        if sentencia.ca == "ESTIMATORIA":
            return {
                "puede": True,
                "clausulas": ["PPI", "CPD"],
                "cascada": True  # Puede haber 2ª duplicación
            }
        elif sentencia.ppi == "ESTIMATORIA":
            return {
                "puede": True,
                "clausulas": ["CA"] if caso.tiene_ca else ["CPD"],
                "requiere_impago": caso.clausulas == ["CPD"]
            }
    return {"puede": False}
```

## Regla 4: Suplico Base Préstamos Abusivos
```python
def construir_suplico_base():
    """
    Todos los templates de préstamos abusivos empiezan igual
    """
    return [
        {"orden": 1, "tipo": "principal", "clausula": "intereses_remuneratorios"},
        {"orden": 2, "tipo": "subsidiario", "clausula": "usura"}
    ]
```

---

# Estructura de Datos

```json
{
  "caso_id": "string",
  "escenario": "3",
  "categoria": "3.1 | 3.2",
  "subescenario": "3.1.1 | 3.2.1 | ...",
  "producto": {
    "tipo_prestamo": "microcredito | credito",
    "ppi": false,
    "ca": false,
    "cpd": true
  },
  "respuesta_banco": {
    "tipo": "sin_respuesta | definitiva | incompleta",
    "prestamos_abusivos": "positiva | negativa | null",
    "ppi": "positiva | negativa | null",
    "ca": "positiva | negativa | null",
    "cpd": "positiva | negativa | null"
  },
  "demanda": {
    "presentar": true,
    "template": "MC-A | CR-A | ...",
    "suplico": [...]
  },
  "duplicacion": {
    "posible": true,
    "tipo": "simple | cascada",
    "condiciones": {
      "sentencia_intereses": "desestimatoria",
      "sentencia_ca": "estimatoria",
      "impago_acreditado": true
    },
    "clausulas_1a_duplicacion": ["PPI", "CPD"],
    "clausulas_2a_duplicacion": ["CPD"]
  }
}
```

---

# Leyenda

| Símbolo | Significado |
|---------|-------------|
| ✅ | Presentar / Positivo |
| ❌ | No presentar / Negativo / No duplicable |
| ⚠️ | Duplicable condicional |
| ⚠️x2 | Doble duplicación posible |
| Micro | Microcréditos |
| Cred | Créditos/Préstamos al consumo |
| Int | Intereses remuneratorios |
| PPI | Seguro de Protección de Pagos |
| CA | Comisión de Apertura |
| CPD | Cláusula de Posiciones Deudoras |
