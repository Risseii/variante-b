# Decisiones estadísticas

Todos los números salen de [el notebook](../notebooks/01_generar_casos.ipynb). Los datos son simulados.

## Pruebas usadas

| Para qué | Prueba | Detalle |
| --- | --- | --- |
| Comparar A y B | Chi-cuadrado de independencia | `scipy.stats.chi2_contingency(..., correction=False)` |
| Comprobar el reparto (ronda 8) | Chi-cuadrado de bondad de ajuste | `scipy.stats.chisquare` contra el 50/50 planeado |
| 20 métricas (ronda 7) | Corrección de Bonferroni | Umbral 0,05 / 20 = 0,0025 |
| Tamaño de muestra (ronda 1) | Fórmula normal para dos proporciones | 12% contra 16%, potencia 0,8, alfa 0,05 en dos colas: 1.181 por versión (en el juego, "unas 1.180"). Usa la tasa media de A y B, como la prueba de chi-cuadrado. La calculadora de Evan Miller usa solo la tasa actual y da 1.078 |

- **Sin corrección de continuidad:** es la misma prueba que un z de dos proporciones y es la que se usó para verificar la tabla del plan.
- **Con p > 0,05** se escribe "no hay evidencia suficiente para rechazar H0". No se afirma que H0 sea cierta.
- **Ronda 8:** el resultado es chi-cuadrado = 36. El juego cita el límite de p < 0,0005 que usa Microsoft ([artículo](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)), que con 1 grado de libertad equivale a un chi-cuadrado de 12,1.

## Intervalo de la diferencia

Método normal (Wald), al 95%:

`(pB − pA) ± 1,96 · √( pA(1 − pA)/nA + pB(1 − pB)/nB )`

Se eligió porque es sencillo y fácil de explicar. Es una aproximación: con muestras pequeñas o tasas cercanas a 0% o 100% conviene otro método, como el de Newcombe.

## Por qué los conteos están fijados a mano

Cada ronda debe enseñar una lección concreta (un p-valor alto, una paradoja de Simpson, un reparto roto). Si los conteos se sortearan, muchas veces la lección no aparecería. Al fijarlos, `casos.json` sale siempre igual.

La simulación va aparte: toma la verdad definida para cada ronda y mide con qué frecuencia aparece un resultado así.

## Verdad simulada

| Ronda | Tasa real de A | Tasa real de B |
| --- | --- | --- |
| 1 | 12% | 12% (sin efecto) |
| 2 | 10% | 11,8% |
| 3 | 10% | 10,14% |
| 4 | 10% | 10% (sin efecto) |
| 5 | 20% (semana 1) y 5% (semana 2) | 22% y 6% |
| 6 | 10% | 10% (sin efecto) |
| 7 | 10% en las 20 métricas | 10% |
| 8 | 10% | 10% (sin efecto) |

## Semillas

- **Ronda 7:** semilla 1, con `default_rng(1)`. Genera las 20 métricas que se muestran.
- **Simulaciones:** semilla 2026, con `default_rng([2026, ronda])` y 10.000 tests por ronda. La prueba del reparto sano usa `default_rng([2026, 80])`.

Las versiones de las librerías están fijadas en `requirements.txt` para que los números aleatorios se repitan.

## Qué muestran las simulaciones

Veces de cada 10.000:

| Ronda | Qué se cuenta | Veces |
| --- | --- | --- |
| 1 | Sin efecto, una diferencia al menos tan grande como la observada | 2.424 |
| 2 | p < 0,05 con el efecto real | 8.225 |
| 3 | p < 0,05 con el efecto real | 6.465 |
| 4 | Sin efecto, p < 0,05 el día 14 | 491 |
| 4 | Sin efecto, p < 0,05 el día 3 o el día 14 | 895 |
| 5 | El total dice que gana A, aunque B es mejor | 10.000 |
| 5 | B gana en las dos semanas | 8.164 |
| 6 | Sin efecto, p < 0,05 | 511 |
| 7 | Al menos una de 20 métricas con p < 0,05 | 6.520 |
| 7 | Alguna pasa Bonferroni | 501 |
| 8 | Sin efecto, p < 0,05 en las conversiones | 533 |
| 8 | Reparto 50/50 sano con un desvío de 300 o más | 0 |

## Decisiones que no estaban definidas en el plan

1. **Tasa base de la ronda 7:** 10% en las 20 métricas, igual para A y B.
2. **Métricas de la ronda 7:** cada una es la proporción de usuarios que hizo algo, para poder usar la misma prueba en todas. "Clics en el botón de ayuda" es la que sale significativa. Los nombres son etiquetas inventadas.
3. **Semilla de la ronda 7:** elegida a propósito. Es la primera, empezando en 0, con exactamente una métrica con p < 0,05, con B por encima de A en esa métrica y p = 0,028 como en el plan.
4. **Rondas sin efecto (1, 4, 6 y 8):** en la simulación, las dos versiones usan la tasa observada en A.
5. **"Un resultado como el observado":** sin efecto, una diferencia igual o mayor en cualquier dirección; con efecto (2 y 3), igual o mayor a favor de B. En la ronda 5, que el total favorezca a A al menos tanto como lo observado. En la ronda 7, exactamente una de las 20 métricas con p < 0,05.

## Cambios respecto al plan

- **Ronda 3:** el contexto añade que la tienda solo lanzaría B si supera a A en al menos 0,5 puntos. Así la decisión se toma con un mínimo fijado de antemano.
- **Ronda 4:** el contexto dice que la prueba está planeada para 14 días.
- **Ronda 8:** la causa del error no se muestra antes de decidir.
- **Perfiles:** si alguien cumple a la vez "Impulsivo" y "Cauteloso", gana "Impulsivo".

## Versiones usadas

Python 3.13.2, numpy 2.2.4, pandas 2.2.3 y scipy 1.16.3.
