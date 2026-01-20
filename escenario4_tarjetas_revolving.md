# Escenario 4: DEMANDA TARJETAS REVOLVING

Este escenario aplica cuando el producto es una **tarjeta revolving** con cláusulas de intereses remuneratorios abusivos.

Se divide en 7 subescenarios según las cláusulas adicionales presentes:
- [4.1 Revolving + PPI + CA + CPD](#41-revolving--ppi--ca--cpd) - Hasta 2 duplicaciones
- [4.2 Revolving + PPI + CPD](#42-revolving--ppi--cpd)
- [4.3 Revolving + PPI + CA](#43-revolving--ppi--ca)
- [4.4 Revolving + PPI](#44-revolving--ppi)
- [4.5 Revolving + CA + CPD](#45-revolving--ca--cpd)
- [4.6 Revolving + CA](#46-revolving--ca)
- [4.7 Revolving + CPD](#47-revolving--cpd)

---

## Diagrama de Selección de Subescenario

```mermaid
flowchart TD
    START[("DEMANDA<br/>TARJETAS REVOLVING<br/>Escenario 4")] --> CHECK{Cláusulas<br/>adicionales}

    CHECK -->|+ PPI + CA + CPD| S1["4.1<br/>⚠️ Dup x2"]
    CHECK -->|+ PPI + CPD| S2["4.2<br/>⚠️ Dup CPD"]
    CHECK -->|+ PPI + CA| S3["4.3<br/>⚠️ Dup CA"]
    CHECK -->|+ PPI| S4["4.4<br/>❌ No Dup"]
    CHECK -->|+ CA + CPD| S5["4.5<br/>⚠️ Dup CPD"]
    CHECK -->|+ CA| S6["4.6<br/>❌ No Dup"]
    CHECK -->|+ CPD| S7["4.7<br/>❌ No Dup"]

    classDef dupX2 fill:#4CAF50,color:white
    classDef dupX1 fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white

    class S1 dupX2
    class S2,S3,S5 dupX1
    class S4,S6,S7 noDup
```

---

## Regla Especial: Respuesta Positiva a Tarjetas Revolving

> **IMPORTANTE:** Si la respuesta a Tarjetas Revolving es **POSITIVA**, el contrato se considera **anulado** y **NO SE PRESENTA DEMANDA** independientemente de las otras cláusulas. Esto aplica a TODOS los subescenarios.

```mermaid
flowchart LR
    RESP{¿Tarjetas Revolving<br/>POSITIVA?}
    RESP -->|Sí| NO["❌ NO PRESENTAR<br/>Contrato anulado"]
    RESP -->|No| CONT["Continuar evaluación<br/>otras cláusulas"]

    style NO fill:#f44336,color:white
```

---

# 4.1 Revolving + PPI + CA + CPD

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
    START[("Revolving + PPI + CA + CPD")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template TR-A<br/>⚠️ Duplicable x2"]
    RESPUESTA -->|Incompleta| INC["Template TR-A<br/>⚠️ Duplicable x2"]
    RESPUESTA -->|Definitiva| DEF{¿Revolving<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["(i) NO PRESENTAR<br/>Contrato anulado"]
    DEF -->|❌ No| EVAL{Evaluar<br/>CA, PPI, CPD}

    EVAL --> CA{¿CA?}

    CA -->|❌ No| CA_NEG{PPI + CPD}
    CA -->|✅ Sí| CA_POS{PPI + CPD}

    CA_NEG -->|❌❌| CASO_A["(a) Template TR-A<br/>⚠️ Dup x2"]
    CA_NEG -->|❌✅| CASO_C["(c) Template TR-B<br/>⚠️ Dup PPI+CPD"]
    CA_NEG -->|✅❌| CASO_F["(f) Template TR-C<br/>⚠️ Dup CA"]
    CA_NEG -->|✅✅| CASO_G["(g) Template TR-D<br/>❌ NO Dup"]

    CA_POS -->|❌❌| CASO_B["(b) Template TR-D<br/>❌ NO Dup"]
    CA_POS -->|❌✅| CASO_D["(d) Template TR-D<br/>❌ NO Dup"]
    CA_POS -->|✅❌| CASO_H["(h) Template TR-D<br/>❌ NO Dup"]
    CA_POS -->|✅✅| CASO_E["(e) Template TR-D<br/>❌ NO Dup"]

    classDef dupX2 fill:#4CAF50,color:white
    classDef dupX1 fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A dupX2
    class CASO_C,CASO_F dupX1
    class CASO_B,CASO_D,CASO_E,CASO_G,CASO_H noDup
    class NO_PRES noPres
```

### Tabla de Decisión 4.1

| ID | Revolving | CA | PPI | CPD | Template | Duplicable | Condición |
|----|-----------|----|----|-----|----------|------------|-----------|
| 0 | - | - | - | - | TR-A | ⚠️x2 | Desest. Int + Est. CA → PPI+CPD; Est. PPI → CPD |
| a | ❌ | ❌ | ❌ | ❌ | TR-A | ⚠️x2 | Igual que 0 |
| b | ❌ | ✅ | ❌ | ❌ | TR-D | ❌ | - |
| c | ❌ | ❌ | ❌ | ✅ | TR-B | ⚠️ | Desest. Int + Est. CA → PPI+CPD |
| d | ❌ | ✅ | ❌ | ✅ | TR-D | ❌ | - |
| e | ❌ | ✅ | ✅ | ✅ | TR-D | ❌ | - |
| f | ❌ | ❌ | ✅ | ❌ | TR-C | ⚠️ | Desest. Int + Est. PPI+CPD → CA |
| g | ❌ | ❌ | ✅ | ✅ | TR-D | ❌ | - |
| h | ❌ | ✅ | ✅ | ❌ | TR-D | ❌ | - |
| i | ✅ | * | * | * | - | ❌ | NO PRESENTAR |

### Templates 4.1

#### Template TR-A (Todo negativo - Máxima duplicación)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
6. Más subsidiariamente, nulidad CPD
```

#### Template TR-B (CA negativa, CPD positiva)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, nulidad CPD
```

#### Template TR-C (CA negativa, PPI positiva, CPD negativa)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, nulidad CPD
5. Más subsidiariamente, nulidad CA
```

#### Template TR-D (CA positiva o múltiples positivas - Sin duplicación)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad PPI
5. Más subsidiariamente, nulidad CPD
```

---

# 4.2 Revolving + PPI + CPD

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por PPI:
   → Duplicar por CPD (si impago acreditado)
```

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Revolving + PPI + CPD")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template TR-E<br/>⚠️ Dup CPD"]
    RESPUESTA -->|Incompleta| INC["Template TR-E<br/>⚠️ Dup CPD"]
    RESPUESTA -->|Definitiva| DEF{¿Revolving<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR"]
    DEF -->|❌ No| EVAL{PPI + CPD}

    EVAL -->|❌❌| CASO_A["(a) Template TR-E<br/>⚠️ Dup CPD"]
    EVAL -->|✅❌| CASO_B["(b) Template TR-F<br/>❌ NO Dup"]
    EVAL -->|❌✅| CASO_C["(c) Template TR-F<br/>❌ NO Dup"]
    EVAL -->|✅✅| CASO_D["(d) Template TR-F<br/>❌ NO Dup"]

    classDef dup fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A dup
    class CASO_B,CASO_C,CASO_D noDup
    class NO_PRES noPres
```

### Tabla de Decisión 4.2

| ID | Revolving | PPI | CPD | Template | Duplicable | Condición |
|----|-----------|-----|-----|----------|------------|-----------|
| 0 | - | - | - | TR-E | ⚠️ | Desest. Int + Est. PPI → CPD (impago) |
| a | ❌ | ❌ | ❌ | TR-E | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | TR-F | ❌ | - |
| c | ❌ | ❌ | ✅ | TR-F | ❌ | - |
| d | ❌ | ✅ | ✅ | TR-F | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 4.2

#### Template TR-E (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento PPI
5. Más subsidiariamente, nulidad CPD
```

#### Template TR-F (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI
4. Subsidiariamente, nulidad CPD
```

---

# 4.3 Revolving + PPI + CA

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por PPI:
   → Duplicar por CA
```

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Revolving + PPI + CA")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template TR-G<br/>⚠️ Dup CA"]
    RESPUESTA -->|Incompleta| INC["Template TR-G<br/>⚠️ Dup CA"]
    RESPUESTA -->|Definitiva| DEF{¿Revolving<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR"]
    DEF -->|❌ No| EVAL{PPI + CA}

    EVAL -->|❌❌| CASO_A["(a) Template TR-G<br/>⚠️ Dup CA"]
    EVAL -->|✅❌| CASO_B["(b) Template TR-H<br/>❌ NO Dup"]
    EVAL -->|❌✅| CASO_C["(c) Template TR-H<br/>❌ NO Dup"]
    EVAL -->|✅✅| CASO_D["(d) Template TR-H<br/>❌ NO Dup"]

    classDef dup fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A dup
    class CASO_B,CASO_C,CASO_D noDup
    class NO_PRES noPres
```

### Tabla de Decisión 4.3

| ID | Revolving | PPI | CA | Template | Duplicable | Condición |
|----|-----------|-----|----|----------|------------|-----------|
| 0 | - | - | - | TR-G | ⚠️ | Desest. Int + Est. PPI → CA |
| a | ❌ | ❌ | ❌ | TR-G | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | TR-H | ❌ | - |
| c | ❌ | ❌ | ✅ | TR-H | ❌ | - |
| d | ❌ | ✅ | ✅ | TR-H | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 4.3

#### Template TR-G (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento PPI
5. Más subsidiariamente, nulidad CA
```

#### Template TR-H (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI o, subsidiariamente, anulabilidad error vicio consentimiento seguro
4. Subsidiariamente, nulidad CA
```

---

# 4.4 Revolving + PPI

### Tabla de Decisión 4.4

| ID | Revolving | PPI | Template | Duplicable |
|----|-----------|-----|----------|------------|
| 0 | - | - | TR-I | ❌ |
| a | ❌ | ❌ | TR-I | ❌ |
| b | ❌ | ✅ | TR-J | ❌ |
| c | ✅ | * | - | NO PRESENTAR |

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Revolving + PPI")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template TR-I<br/>❌ NO Duplicable"]
    RESPUESTA -->|Incompleta| INC["Template TR-I<br/>❌ NO Duplicable"]
    RESPUESTA -->|Definitiva| DEF{¿Revolving<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR"]
    DEF -->|❌ No| EVAL{¿PPI?}

    EVAL -->|❌ No| CASO_A["(a) Template TR-I<br/>❌ NO Dup"]
    EVAL -->|✅ Sí| CASO_B["(b) Template TR-J<br/>❌ NO Dup"]

    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A,CASO_B noDup
    class NO_PRES noPres
```

### Templates 4.4

#### Template TR-I (PPI negativa o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
```

#### Template TR-J (PPI positiva)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad PPI
4. Más subsidiariamente, anulabilidad error vicio consentimiento seguro
```

---

# 4.5 Revolving + CA + CPD

### Condición de Duplicación
```
SI sentencia DESESTIMATORIA por Intereses
   Y sentencia ESTIMATORIA por CA:
   → Duplicar por CPD (si impago acreditado)
```

### Diagrama de Decisión

```mermaid
flowchart TD
    START[("Revolving + CA + CPD")] --> RESPUESTA{Tipo de Respuesta}

    RESPUESTA -->|Sin respuesta| SIN["Template TR-K<br/>⚠️ Dup CPD"]
    RESPUESTA -->|Incompleta| INC["Template TR-K<br/>⚠️ Dup CPD"]
    RESPUESTA -->|Definitiva| DEF{¿Revolving<br/>Positiva?}

    DEF -->|✅ Sí| NO_PRES["NO PRESENTAR"]
    DEF -->|❌ No| EVAL{CA + CPD}

    EVAL -->|❌❌| CASO_A["(a) Template TR-K<br/>⚠️ Dup CPD"]
    EVAL -->|✅❌| CASO_B["(b) Template TR-L<br/>❌ NO Dup"]
    EVAL -->|❌✅| CASO_C["(c) Template TR-L<br/>❌ NO Dup"]
    EVAL -->|✅✅| CASO_D["(d) Template TR-L<br/>❌ NO Dup"]

    classDef dup fill:#FF9800,color:white
    classDef noDup fill:#607D8B,color:white
    classDef noPres fill:#f44336,color:white

    class SIN,INC,CASO_A dup
    class CASO_B,CASO_C,CASO_D noDup
    class NO_PRES noPres
```

### Tabla de Decisión 4.5

| ID | Revolving | CA | CPD | Template | Duplicable | Condición |
|----|----------|----|----|----------|------------|-----------|
| 0 | - | - | - | TR-K | ⚠️ | Desest. Int + Est. CA → CPD (impago) |
| a | ❌ | ❌ | ❌ | TR-K | ⚠️ | Igual |
| b | ❌ | ✅ | ❌ | TR-L | ❌ | - |
| c | ❌ | ❌ | ✅ | TR-L | ❌ | - |
| d | ❌ | ✅ | ✅ | TR-L | ❌ | - |
| e | ✅ | * | * | - | ❌ | NO PRESENTAR |

### Templates 4.5

#### Template TR-K (Negativo o sin respuesta)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
4. Más subsidiariamente, nulidad CPD
```

#### Template TR-L (Alguno positivo)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Subsidiariamente, nulidad CA
4. Subsidiariamente, nulidad CPD
```

---

# 4.6 Revolving + CA

### Tabla de Decisión 4.6

| ID | Revolving | CA | Template | Duplicable |
|----|----------|-----|----------|------------|
| 0 | - | - | TR-M | ❌ |
| a | ❌ | ❌ | TR-M | ❌ |
| b | ❌ | ✅ | TR-M | ❌ |
| c | ✅ | * | - | NO PRESENTAR |

### Template TR-M (Revolving + CA)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CA
```

---

# 4.7 Revolving + CPD

### Tabla de Decisión 4.7

| ID | Revolving | CPD | Template | Duplicable |
|----|----------|-----|----------|------------|
| 0 | - | - | TR-N | ❌ |
| a | ❌ | ❌ | TR-N | ❌ |
| b | ❌ | ✅ | TR-N | ❌ |
| d | ✅ | * | - | NO PRESENTAR |

### Template TR-N (Revolving + CPD)
```
1. Nulidad de la cláusula de intereses remuneratorios por falta de transparencia
2. Subsidiariamente, nulidad contrato por usura
3. Más subsidiariamente, nulidad CPD
```

---

# Resumen Completo Templates Escenario 4

| Template | Subescenario | Cláusulas | Duplicable |
|----------|--------------|-----------|------------|
| TR-A | 4.1 | Rev+PPI+CA+CPD (todo neg) | ⚠️x2 |
| TR-B | 4.1 | CA neg, CPD pos | ⚠️ PPI+CPD |
| TR-C | 4.1 | CA neg, PPI pos | ⚠️ CA |
| TR-D | 4.1 | CA pos o varios pos | ❌ |
| TR-E | 4.2 | Rev+PPI+CPD (neg) | ⚠️ CPD |
| TR-F | 4.2 | Alguno pos | ❌ |
| TR-G | 4.3 | Rev+PPI+CA (neg) | ⚠️ CA |
| TR-H | 4.3 | Alguno pos | ❌ |
| TR-I | 4.4 | Rev+PPI (neg) | ❌ |
| TR-J | 4.4 | PPI pos | ❌ |
| TR-K | 4.5 | Rev+CA+CPD (neg) | ⚠️ CPD |
| TR-L | 4.5 | Alguno pos | ❌ |
| TR-M | 4.6 | Rev+CA | ❌ |
| TR-N | 4.7 | Rev+CPD | ❌ |

**Total: 14 templates**

---

# Flujo de Duplicación Escenario 4

```mermaid
flowchart TD
    SENT1[("SENTENCIA<br/>1ª Demanda Revolving")] --> EVAL{Resultado<br/>Intereses}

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

    classDef sentencia fill:#E91E63,color:white
    classDef duplicar fill:#FF9800,color:white
    classDef fin fill:#607D8B,color:white

    class SENT1,SENT2,SENT3 sentencia
    class DUP1,DUP2,DUP3 duplicar
    class FIN1,FIN2,FIN3,FIN4 fin
```

---

# Comparativa: Escenario 3.2 (Créditos) vs Escenario 4 (Revolving)

| Aspecto | Créditos (3.2) | Revolving (4) |
|---------|----------------|---------------|
| Suplico base | Intereses → Usura | Intereses → Usura |
| Subescenarios | 7 | 7 |
| Templates | 14 (CR-*) | 14 (TR-*) |
| Lógica duplicación | Idéntica | Idéntica |
| Condición anulación | Préstamos positivo | Revolving positivo |

> **Nota:** La lógica de decisión es prácticamente idéntica entre Créditos y Revolving. La diferencia está en el tipo de producto y el nombre de los templates.

---

# Reglas de Negocio - Escenario 4

## Regla 1: Anulación por Tarjetas Revolving
```python
def debe_presentar_demanda_revolving(respuesta_revolving):
    """
    Si tarjetas revolving es positivo, el contrato está anulado.
    No se presenta demanda independientemente de otras cláusulas.
    """
    if respuesta_revolving == "POSITIVA":
        return False
    return True
```

## Regla 2: Selección de Subescenario
```python
def seleccionar_subescenario_revolving(producto):
    tiene_ppi = producto.get("ppi", False)
    tiene_ca = producto.get("ca", False)
    tiene_cpd = producto.get("cpd", False)

    if tiene_ppi and tiene_ca and tiene_cpd:
        return "4.1"
    elif tiene_ppi and tiene_cpd:
        return "4.2"
    elif tiene_ppi and tiene_ca:
        return "4.3"
    elif tiene_ppi:
        return "4.4"
    elif tiene_ca and tiene_cpd:
        return "4.5"
    elif tiene_ca:
        return "4.6"
    elif tiene_cpd:
        return "4.7"
    return None
```

## Regla 3: Duplicación Condicional
```python
def puede_duplicar_revolving(caso, sentencia):
    """
    La duplicación en revolving depende del resultado de la sentencia
    """
    if sentencia.intereses == "DESESTIMATORIA":
        if sentencia.ca == "ESTIMATORIA":
            return {
                "puede": True,
                "clausulas": ["PPI", "CPD"],
                "cascada": True
            }
        elif sentencia.ppi == "ESTIMATORIA":
            return {
                "puede": True,
                "clausulas": ["CA"] if caso.tiene_ca else ["CPD"],
                "requiere_impago": caso.clausulas == ["CPD"]
            }
    return {"puede": False}
```

---

# Estructura de Datos

```json
{
  "caso_id": "string",
  "escenario": "4",
  "subescenario": "4.1 | 4.2 | ... | 4.7",
  "producto": {
    "tipo": "tarjeta_revolving",
    "ppi": true,
    "ca": true,
    "cpd": true
  },
  "respuesta_banco": {
    "tipo": "sin_respuesta | definitiva | incompleta",
    "tarjetas_revolving": "positiva | negativa | null",
    "ppi": "positiva | negativa | null",
    "ca": "positiva | negativa | null",
    "cpd": "positiva | negativa | null"
  },
  "demanda": {
    "presentar": true,
    "template": "TR-A | TR-B | ... | TR-N",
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
| Rev | Tarjetas Revolving |
| Int | Intereses remuneratorios |
| PPI | Seguro de Protección de Pagos |
| CA | Comisión de Apertura |
| CPD | Cláusula de Posiciones Deudoras |
