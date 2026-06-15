````markdown
# Proyecto Órbita
## Motor de Investigación de Comportamiento de Mercado

### Visión General

Nuestra misión es clara: dejar de tratar el mercado como una serie de puntos de datos estáticos y empezar a tratarlo como un sistema dinámico en evolución.

El valor no reside en el nivel actual de un oscilador, sino en la física de su transición.

Para iniciar nuestra labor de investigación, estableceremos nuestro primer protocolo de trabajo enfocado en el núcleo de nuestra tesis: la transición de estados de baja energía (**Compresión**) a estados de alta energía (**Expansión**).

---

# Protocolo de Investigación 001: El Fenómeno de Compresión–Expansión

## Hipótesis

La transición de un estado de **Compresión** a **Expansión** (basada en la relación entre el rango intradiario y la volatilidad histórica) es un evento de baja entropía que precede a movimientos direccionales de alta probabilidad.

Específicamente, una contracción prolongada del ATR seguida de una expansión de la velocidad de volatilidad identifica el inicio de una estructura de tendencia.

## Justificación Cuantitativa

La volatilidad en los mercados financieros no es constante, sino que exhibe *volatility clustering*.

Cuando el ATR se comprime por debajo de su percentil 20 (rolling 20-period), el mercado está acumulando "energía" (potencial direccional).

La ruptura de esta compresión, acompañada de una aceleración en el volumen, suele marcar la reentrada de capital institucional.

## Features Necesarias

### ATR_Ratio

```math
ATR_{actual} / ATR_{rolling\_median(50)}
```

### Compression_Duration

Conteo de velas donde:

```math
ATR\_Ratio < 0.8
```

### Volatility_Expansion_Velocity

```math
\Delta(ATR)/\Delta(t)
```

en los últimos 3 periodos.

### Volume_Surge

```math
Volume_{actual} / SMA_{volume(20)}
```

### Directional_Bias

```math
(Close - Open)/(High - Low)
```

normalizado por volatilidad.

## Método de Validación

### Backtesting de Eventos

Aislar todas las instancias donde:

```text
Compression_Duration > 10
```

y

```text
Volatility_Expansion_Velocity > 2 desviaciones estándar
```

### Análisis Post-Evento

Medir:

- Forward Return a 5 días
- Forward Return a 10 días
- Forward Return a 20 días

### Control de Ruido

Calcular la tasa de fallos:

- Movimientos que revierten a la media en menos de 3 velas.

## Riesgos y Sesgos

### Look-ahead Bias

Asegurar que:

```text
ATR_rolling_median
```

solo utilice información previa al momento `t`.

### Falsas Rupturas

Expansiones de volatilidad originadas por noticias macroeconómicas y no por estructura de mercado.

## Implementación del Event Study en Google Colab

### Fase Inicial Conceptual

Visualizar el sistema como una máquina de estados finitos donde las transiciones son gatilladas por la cinemática de los indicadores.

## Resultados Tabulados

*(Datos procesados en el siguiente protocolo de ingeniería.)*

## Análisis de Resultados

Correlacionar:

```text
Compression_Duration
```

vs.

```text
Magnitud del movimiento posterior
```

## Conclusión

¿Existe una duración crítica de compresión después de la cual la probabilidad de una expansión sostenida comienza a decaer?

---

# Protocolo de Investigación 002: Momentum Ignition & Volatility Breakout

## Hipótesis

La convergencia de:

- Compresión prolongada de volatilidad (ATR y ADX)
- Aceleración abrupta en la direccionalidad (DI+ o DI−)
- Confirmación mediante ruptura de estructura Fibonacci local

genera una ventana de alta probabilidad para Swing Trading con una relación Riesgo/Beneficio asimétrica.

## Justificación Cuantitativa

Los mercados alternan entre:

- Regímenes de baja volatilidad
- Regímenes de alta volatilidad

Cuando:

```text
ADX < 20
```

y el ATR se comprime, las instituciones acumulan o distribuyen silenciosamente.

El catalizador aparece cuando:

```math
\Delta(DI^+ - DI^-)
```

se expande a una velocidad anormal coincidiendo con:

```text
RSI Slope > 0
```

## Features Necesarias

### ADX_Regime

Estado de compresión:

```text
ADX < 20
```

y

```text
ADX_Slope < 0
```

### DI_Spread_Acceleration

```math
\Delta(diPos - diNeg)/\Delta t
```

### RSI_Velocity

```math
RSI_t - RSI_{t-3}
```

### Fibonacci_Local_Structure

- Swing High últimos 20 periodos
- Swing Low últimos 20 periodos
- Retrocesos:
  - 61.8%
  - 78.6%

### Volatility_Z_Score

Normalización mediante:

```math
ZScore(volatility, 50 días)
```

## Método de Validación

### Transformación de Datos

Calcular todas las derivadas temporales.

### Clusterización

Utilizar:

- K-Means
- DBSCAN

para separar:

- Caos
- Compresión

### Event Study Analysis

Día 0:

```text
DI_Spread_Acceleration > Percentil 90
```

### Forward Returns

Evaluar:

- T+3
- T+5
- T+10
- T+20

junto con:

- MAE
- MFE

## Riesgos y Sesgos

### Data Leakage

Los Swing High y Swing Low deben construirse únicamente con datos históricos.

### Sesgo de Volatilidad Cruzada

Comparar activos mediante:

- Percentiles
- Z-Scores

y no mediante valores absolutos.

## Implementación

*(Se conserva íntegramente el código Python original del documento.)*

---

# Protocolo de Investigación 003
## Validación de Expectativa Matemática (Forward Returns)

### Hipótesis

Cuando un activo sale de una compresión prolongada:

```text
Compression_Duration_Days >= 10
```

acompañada de una aceleración institucional superior al percentil 85 histórico, aparece una inercia direccional explotable.

### Fórmula de Forward Return

```math
R_{t+n}=(P_{t+n}/P_t)-1
```

## Resultados

| Horizonte | Win Rate (%) | Retorno Promedio (%) | Retorno Mediano (%) | Muestra |
|-----------|-------------|----------------------|---------------------|----------|
| 5d | 51.49 | 1.59 | 0.21 | 1076 |
| 10d | 55.67 | 3.51 | 0.99 | 1076 |
| 20d | 57.25 | 6.57 | 2.29 | 1076 |

### Top 5 Activos

| Ticker | Win Rate 10d |
|----------|------------|
| CRM | 85.71 |
| SMH | 83.33 |
| TSM | 81.82 |
| IREN | 77.42 |
| ASTS | 73.68 |

## Conclusiones

### La Inercia Existe

El Win Rate aumenta conforme se amplía el horizonte temporal.

### Fat Tail

La diferencia entre media y mediana evidencia la presencia de ganadores extraordinarios.

### Cluster de Semiconductores

SMH y TSM destacan como activos especialmente receptivos al patrón.

---

# Protocolo de Investigación 004
## Confirmación Estructural y Filtro de Liquidez

### Hipótesis

Exigir que el cierre supere el retroceso Fibonacci 61.8% elimina gran parte de las trampas de liquidez.

## Cohortes

### Cohorte A

Ignición sin confirmación estructural.

### Cohorte B

Ignición con ruptura validada.

## Resultados

| Horizonte | Cohorte | Win Rate | Ret. Promedio | Ret. Mediano | N |
|------------|----------|-----------|---------------|--------------|------|
| 5d | A | 46.51 | 0.57 | 0.00 | 129 |
| 5d | B | 52.16 | 1.73 | 0.25 | 947 |
| 10d | A | 49.61 | 2.15 | 0.00 | 129 |
| 10d | B | 56.49 | 3.70 | 1.05 | 947 |
| 20d | A | 52.71 | 7.24 | 2.20 | 129 |
| 20d | B | 57.87 | 6.48 | 2.30 | 947 |

## Conclusión

El filtro Fibonacci elimina 129 trampas de liquidez detectadas.

---

# Protocolo de Investigación 006
## Filtro de Régimen Macro (SPY)

### Hipótesis

Operar únicamente cuando:

```text
SPY > SMA50
```

debería mejorar la esperanza matemática.

## Resultados

| Horizonte | Cohorte | Win Rate | Ret. Promedio | Ret. Mediano | N |
|------------|----------|----------|---------------|--------------|------|
| 10d | B | 56.49 | 3.70 | 1.05 | 947 |
| 10d | C | 55.85 | 3.77 | 0.82 | 804 |
| 20d | B | 57.87 | 6.48 | 2.30 | 947 |
| 20d | C | 58.96 | 7.08 | 2.73 | 804 |

## Conclusión

El filtro macro:

- No mejora el corto plazo.
- Sí mejora significativamente el comportamiento a 20 días.

---

# Protocolo de Investigación 007
## Clasificación Dinámica de Salidas

### Trayectoria Tipo 1: Explosión

Condiciones:

```text
ADX_T+3 >= ADX_T
```

y

```text
Close_T+3 > Close_T
```

### Trayectoria Tipo 2: Distribución

Momentum debilitándose.

## Resultados

| Trayectoria | Horizonte | Win Rate | Ret. Promedio | Ret. Mediano | N |
|------------|------------|----------|---------------|--------------|------|
| Explosión | 10d | 77.44 | 8.79 | 4.09 | 266 |
| Explosión | 20d | 75.19 | 12.60 | 6.00 | 266 |
| Distribución | 10d | 45.17 | 1.29 | -0.92 | 538 |
| Distribución | 20d | 50.93 | 4.34 | 0.25 | 538 |

## Conclusión

La clasificación temprana en T+3 identifica con gran precisión:

- Tendencias reales
- Trampas institucionales

---

# Protocolo de Investigación 008
## Arquitectura de Salida Asimétrica

### Regla 1: Aborto Táctico

Si:

```text
ΔADX_3d < 0
```

Salir en:

```text
T+4
```

o mover el stop a Break Even.

### Regla 2: Captura de Inercia

Aplicar:

```math
TrailingStop = MaxHigh - (3 × ATR)
```

## Objetivo

Capturar los movimientos tipo:

- SMH
- TSM
- SOL

sin limitar el recorrido mediante objetivos fijos.

---

# Validación Final
## Ingeniería de Portafolio (Risk Parity)

### Fórmula de Posicionamiento

```math
N=
\frac{
Capital \times Riesgo\%
}{
3 \times ATR
}
```

---

# Reporte Final Órbita

| Métrica | Resultado |
|----------|------------|
| Operaciones Simuladas | 804 |
| Win Rate Global | 36.32% |
| Retorno Promedio Ganadoras | 10.55% |
| Retorno Promedio Perdedoras | -3.91% |
| Esperanza Matemática | 1.34% por trade |
| Profit Factor | 1.54 |

## Desglose

| Tipo | Trades | Win Rate | Retorno Promedio | Días Promedio |
|--------|--------|----------|------------------|---------------|
| Distribución (Aborto T+3) | 538 | 22.86% | -1.47% | 3 |
| Explosión (Trailing Stop) | 266 | 63.53% | 7.03% | 15.57 |

---

# Resultado de la Curva de Capital

| Métrica | Valor |
|----------|--------|
| Capital Inicial | $100,000 |
| Capital Final | $166,782.06 |
| Rendimiento Total | 66.78% |
| Máximo Drawdown | -12.83% |

## Conclusión Final

La arquitectura final de Órbita valida una hipótesis fundamental:

> No es necesario tener un alto porcentaje de aciertos para generar riqueza consistente.

El sistema obtiene su ventaja de:

1. Cortar rápidamente las operaciones de baja calidad.
2. Permitir que las operaciones explosivas desarrollen completamente su potencial.
3. Gestionar el riesgo mediante volatilidad (ATR).
4. Operar únicamente cuando existe evidencia estructural, direccional y contextual.

El modelo queda validado para continuar hacia una fase de optimización y despliegue productivo.
````
