# ¿Lanzarías la variante B?

Un juego de 8 rondas: ves los datos de un test A/B, decides si lanzarías la versión B y después descubres qué pasaba en realidad.

**Jugar:** <https://variante-b.netlify.app>. También puedes [probarlo en local](#cómo-probarlo-en-local).

## Cómo se juega

En cada ronda ves los datos de una prueba y eliges una de cuatro decisiones: lanzar B, quedarte con A, seguir probando o avisar de que algo falla en el test. La mejor decisión suma 10 puntos, una aceptable suma 5 y cualquier otra resta 10.

Seguir probando no significa mirar los resultados cada día hasta que salga algo. Significa seguir mostrando las dos versiones a más personas hasta alcanzar el tamaño de muestra fijado al principio, y decidir una sola vez al final.

## Qué problema aborda

Saber calcular un p-valor no basta para decidir bien. En un test A/B hay trampas habituales: muestras pequeñas, mirar los resultados antes de tiempo, demasiadas métricas, repartos rotos o la paradoja de Simpson. Este proyecto de aprendizaje las convierte en decisiones concretas y las explica en lenguaje sencillo.

En la vida real nunca sabes con certeza si la versión B es mejor: solo ves los datos de la prueba. En este juego sí se sabe, porque los datos son simulados. Por eso, después de cada decisión, el juego muestra lo que pasaba en realidad: si B era mejor o igual que A. Así puedes comparar tu decisión con la verdad.

## Qué aprende cada ronda

Esta es también la lista de comprobación de un buen test A/B.

| Ronda | Lección | Error que se evita | Buena práctica |
| --- | --- | --- | --- |
| 1 | Ruido con muestra pequeña | Decidir con pocos datos | Calcular antes cuánta gente necesitas |
| 2 | Una victoria real | Decidir solo por quien tiene más | Mirar el p-valor y el intervalo, no solo la diferencia |
| 3 | Significativo no es importante | Lanzar algo significativo pero minúsculo | Definir antes qué mejora mínima justifica el costo |
| 4 | Mirar antes de tiempo | Mirar los resultados antes de tiempo | Fijar de antemano cuánto dura la prueba y no decidir antes |
| 5 | Paradoja de Simpson | Cambiar el reparto a mitad de la prueba | Mantener el mismo reparto toda la prueba o analizar cada periodo por separado |
| 6 | Sin efecto también es respuesta | Seguir buscando un efecto que no aparece | Si la prueba tuvo datos suficientes y no aparece ninguna diferencia, eso también es una respuesta: quédate con lo que ya tienes y prueba otra idea, en vez de alargar la prueba. |
| 7 | Métricas múltiples | Mirar 20 métricas y quedarse con la que sale | Elegir una métrica principal antes de empezar |
| 8 | Reparto roto | Analizar con un reparto roto | Comprobar que el reparto real coincide con el planeado antes de analizar nada |

El reparto no tiene que ser siempre 50/50. Lo que importa es que coincida con el planeado y que la asignación sea al azar.

## Decisiones técnicas

- **Conteos fijados a mano.** Cada ronda está diseñada para enseñar una lección concreta. La excepción es la ronda 7, que se simula con una semilla elegida y documentada.
- **Simulaciones con semilla fija.** 10.000 tests por ronda muestran con qué frecuencia sale un resultado así si la verdad es la definida.
- **Pruebas.** Chi-cuadrado sin corrección de continuidad para comparar dos proporciones, chi-cuadrado de bondad de ajuste para el reparto y corrección de Bonferroni para las 20 métricas.
- **Intervalo.** Intervalo del 95% de la diferencia entre B y A con el método normal (Wald), sencillo y adecuado con muestras como estas.
- **Sin backend.** Un notebook genera `data/casos.json` y una sola página lo lee.

El detalle está en [docs/decisiones_estadisticas.md](docs/decisiones_estadisticas.md).

## Límites del proyecto

- **Datos y resultados inventados.** Las situaciones y los números son simulados, y en cada ronda elegí de antemano si B era mejor o igual que A. Por eso el juego no dice qué asunto de correo o qué botón funciona mejor en la vida real: solo sirve para practicar cómo leer los resultados de una prueba.
- **Solo 8 casos,** y solo en uno (la ronda 2) la mejor decisión es lanzar B. Eso no significa que casi nunca haya que lanzar.
- **No cubre** métodos bayesianos ni tests secuenciales. Quedan como mejora futura.
- **Las puntuaciones son un criterio didáctico.** En un caso real, la decisión depende también de costos y riesgos.

## Cómo reproducir los casos

Probado con Python 3.13. Desde la raíz del proyecto:

```powershell
python -m venv .venv
```

```powershell
.venv\Scripts\python -m pip install -r requirements.txt
```

```powershell
.venv\Scripts\python -m jupyter nbconvert --to notebook --execute --inplace notebooks/01_generar_casos.ipynb
```

En macOS o Linux, cambia `.venv\Scripts\python` por `.venv/bin/python`. También puedes abrir el notebook con `.venv\Scripts\python -m jupyter lab` y ejecutar todas las celdas.

El notebook comprueba los números con `assert` y vuelve a escribir `data/casos.json`. Los textos del juego se editan en el notebook, no en el JSON.

## Cómo probarlo en local

El juego lee `data/casos.json` con `fetch`, así que no funciona abriendo el archivo con doble clic. Desde la raíz del proyecto:

```powershell
python -m http.server
```

Después abre <http://localhost:8000/app/> en el navegador. Para detener el servidor, pulsa `Ctrl+C`.
