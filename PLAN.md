# Plan del proyecto: ¿Lanzarías la variante B?

20 dic 2026 · @vani

## Objetivo

El proyecto es un juego web en español de 8 rondas: la persona ve los datos de un A/B test, decide si lanzaría la variante B y después descubre qué pasaba de verdad, porque los datos están simulados con un efecto conocido.

Lo que demuestra a quien lo revise:

- Que sabes interpretar un test, no solo calcular un p-valor.
- Que conoces las trampas típicas: ruido, mirar los resultados antes de tiempo, métricas múltiples, repartos rotos y la paradoja de Simpson.
- Que sabes explicar estadística a personas sin perfil técnico.

Criterio de éxito: se juega en 5 minutos, el notebook reproduce todos los números y 3 personas lo completan sin que les expliques nada.

## Estructura del repositorio

Un repositorio con cuatro piezas: el notebook que genera los casos, los datos resultantes, la interfaz del juego y la documentación.

```text
variante-b/
  README.md
  requirements.txt
  notebooks/
    01_generar_casos.ipynb
  data/
    casos.json
  app/
    index.html
  docs/
    decisiones_estadisticas.md
```

Los conteos de cada ronda están fijados a mano en el notebook, así que `casos.json` siempre sale igual. Las simulaciones usan una semilla fija, para que cualquiera obtenga los mismos resultados.

## Las 8 rondas

Cada ronda enseña una lección distinta. Los p-valores se calcularon con chi-cuadrado sin corrección de continuidad (`chi2_contingency(..., correction=False)`) y los intervalos son del 95% para la diferencia entre B y A, en puntos porcentuales (pp). Los números de la tabla se verificaron antes de escribir este plan.

| # | Lección | Lo que ve el jugador | Verdad simulada | Mejor decisión |
| --- | --- | --- | --- | --- |
| 1 | Ruido con muestra pequeña | 200 visitas por grupo; A 24 conversiones (12,0%), B 32 (16,0%); p = 0,25; intervalo de -2,8 a +10,8 pp | Sin efecto | Seguir probando |
| 2 | Una victoria real | 5.000 por grupo; A 500 (10,0%), B 590 (11,8%); p = 0,004; intervalo de +0,6 a +3,0 pp | B mejora +1,8 pp | Lanzar B |
| 3 | Significativo no es importante | 500.000 por grupo; A 50.000 (10,00%), B 50.700 (10,14%); p = 0,02; intervalo de +0,02 a +0,26 pp; el contexto dice que implementar B cuesta 3 semanas de un equipo | B mejora +0,14 pp | Quedarte con A |
| 4 | Mirar antes de tiempo | Día 3: 1.500 por grupo; A 10,0%, B 12,8%; p = 0,016. Día 14: 7.000 por grupo; A 700 (10,0%), B 735 (10,5%); p = 0,33 | Sin efecto | Seguir probando hasta el día 14 |
| 5 | Paradoja de Simpson al cambiar el reparto durante la prueba | 5.000 por grupo; en total A 17,0% y B 9,2%. Semana 1 (temporada alta): A 800 de 4.000 (20,0%), B 220 de 1.000 (22,0%). Semana 2: A 50 de 1.000 (5,0%), B 240 de 4.000 (6,0%) | B mejora +2 pp en la semana 1 y +1 pp en la semana 2 | Algo falla en el test |
| 6 | Sin efecto también es respuesta | 10.000 por grupo; A 1.000 (10,00%), B 1.008 (10,08%); p = 0,85; intervalo de -0,75 a +0,91 pp | Sin efecto | Quedarte con A |
| 7 | Métricas múltiples | 5.000 por grupo; se miran 20 métricas y una sale con p = 0,028; las otras 19 no | Sin efecto en ninguna | Quedarte con A |
| 8 | Reparto roto | Planeado 50/50, real 5.300 contra 4.700 (chi-cuadrado de 36, p menor que 0,0001); A 530 (10,0%), B 536 (11,4%); p = 0,023 | Sin efecto; un error envió a A a unos 300 visitantes que debían ir a B | Algo falla en el test |

Notas de diseño por ronda:

- **Ronda 1**: la revelación indica cuánta gente haría falta para detectar esa diferencia. Para distinguir 12% de 16% con un 80% de probabilidad de detectarla y un umbral de 0,05, se necesitan unas 1.180 personas por versión, casi 6 veces más que las 200 de la prueba. El notebook hace este cálculo.
- **Ronda 4** tiene dos pantallas: primero se ve el día 3 y se decide, después se ve el día 14 y se muestra qué pasó.
- **Ronda 5**: el reparto se cambió a propósito durante la prueba (20% a B en la semana 1 y 80% en la semana 2), así que no hay error de asignación como en la ronda 8. Como la semana 1 convierte mucho más, el total favorece a A aunque B gana en cada semana. Ninguna semana es significativa por separado (p = 0,16 y p = 0,23). La lección es mantener el mismo reparto toda la prueba o analizar cada periodo por separado.
- **Ronda 7**: con 20 métricas y un umbral de 0,05, la probabilidad de al menos un falso positivo es de 64%. Con la corrección de Bonferroni el umbral baja a 0,0025.
- **Ronda 8**: el ejemplo del propio análisis de MuscleHub (2.504 contra 2.500) muestra cómo se ve un reparto sano.

### Situaciones de la vida real para cada ronda

Cada ronda abre con una situación cotidiana que el jugador reconozca, con la versión A y la versión B a la vista. Las situaciones son inventadas pero realistas, y los números son simulados. No los presentes como resultados de empresas reales. Si más adelante quieres añadir un caso real documentado, cita la empresa y la fuente.

| Ronda | Situación | Versión A | Versión B | Qué cuenta como éxito |
| --- | --- | --- | --- | --- |
| 1 | Correo de ventas a 400 contactos nuevos (200 por versión) | Asunto: “Propuesta de colaboración” | Asunto: “¿Hablamos 15 minutos esta semana?” | Abrieron el correo |
| 2 | Página de registro de una app (5.000 visitas por versión) | Botón: “Empieza gratis” | Botón: “Crear mi cuenta” | Se registraron |
| 3 | Tienda online (500.000 visitas por versión); B cuesta 3 semanas de un equipo | Carrito actual | Carrito nuevo de una sola página | Terminaron la compra |
| 4 | Mensaje push de una app de comida a domicilio | Texto: “Olvidaste algo en tu carrito” | Texto: “Tu carrito caduca hoy” | Abrieron la app en la hora siguiente |
| 5 | Página de reservas de un hotel (5.000 visitas por versión en total); por precaución se envió a B el 20% del tráfico en la semana 1, de temporada alta, y el 80% en la semana 2 | Página de reservas actual | Página con fotos más grandes | Hicieron una reserva |
| 6 | Curso online (10.000 visitas por versión) | Portada con la foto de la profesora | Portada con una ilustración | Se inscribieron |
| 7 | Nueva pantalla de inicio de una app (5.000 usuarios por versión); se miran 20 métricas, como clics por sección, tiempo y desplazamiento | Pantalla actual | Pantalla rediseñada | Una de las 20 métricas sale significativa: los clics en el botón de ayuda |
| 8 | Formulario de registro nuevo; se planificó 50/50 y un error envió a A a unos 300 visitantes que debían ir a B | Formulario actual | Formulario más corto | Completaron el formulario |

### Fuentes que respaldan cada explicación

Cada pantalla de revelación debe incluir un enlace a una fuente confiable, para que quien juegue pueda verificar la explicación. Parafrasea la fuente con tus palabras en vez de copiar su texto, y comprueba que cada enlace sigue abierto antes de publicar.

En las rondas 1, 2 y 6 usa el lenguaje correcto: con p mayor que 0,05 se dice que no hay evidencia suficiente para rechazar H0. No se dice que se acepta H0 ni que se demuestra que A y B son iguales.

| Ronda | Concepto | Fuente | Idioma |
| --- | --- | --- | --- |
| 1, 2 y 6 | Valor p y decisión de rechazar o no rechazar H0 | [OpenStax, Introducción a la estadística, sección 9.4](https://openstax.org/books/introducci%C3%B3n-estad%C3%ADstica/pages/9-4-eventos-poco-comunes-la-muestra-decision-y-conclusion) | Español |
| 3 | Significativo no es lo mismo que importante | [Nielsen Norman Group, What Is Practical Significance](https://www.nngroup.com/articles/practical-significance/) (inglés) y [LibreTexts Español, Pruebas de significación](<https://espanol.libretexts.org/Bookshelves/Estadisticas/Estadisticas_Introductorias/Libro%3A_Estad%C3%ADsticas_Introductorias_(Carril)/11%3A_L%C3%B3gica_de_las_pruebas_de_hip%C3%B3tesis/11.02%3A_Pruebas_de_significaci%C3%B3n>) (español) | Inglés y español |
| 4 | Mirar los resultados antes de tiempo | [Evan Miller, How Not To Run an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) | Inglés, con traducción al español |
| 5 | Paradoja de Simpson | [Stanford Encyclopedia of Philosophy, Simpson’s Paradox](https://plato.stanford.edu/entries/paradox-simpson/) | Inglés |
| 7 | Comparaciones múltiples y corrección de Bonferroni | [Springer, capítulo sobre el problema de las pruebas múltiples](https://link.springer.com/chapter/10.1007/978-3-030-03499-3_5) | Inglés |
| 8 | Reparto roto entre grupos (SRM) | [Microsoft Research, Diagnosing Sample Ratio Mismatch in A/B Testing](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/) | Inglés |

## Puntuación y perfil final

La puntuación premia la calidad de la decisión, no acertar por suerte. Cada ronda tiene una mejor decisión y, en algunas, una decisión aceptable.

El jugador elige entre cuatro botones: lanzar B, quedarte con A, seguir probando y “Algo falla en el test”.

| Decisión | Puntos |
| --- | --- |
| Mejor decisión de la ronda | +10 |
| Decisión aceptable | +5 |
| Cualquier otra | -10 |

| Ronda | Mejor decisión | Aceptable |
| --- | --- | --- |
| 1 | Seguir probando | Quedarte con A |
| 2 | Lanzar B | Ninguna |
| 3 | Quedarte con A | Ninguna |
| 4 | Seguir probando hasta el día 14 | Quedarte con A |
| 5 | Algo falla en el test | Seguir probando |
| 6 | Quedarte con A | Ninguna |
| 7 | Quedarte con A | Seguir probando |
| 8 | Algo falla en el test | Ninguna |

La puntuación máxima es 80. Solo en la ronda 2 conviene lanzar B, y eso puede enseñar sin querer que nunca hay que lanzar. Si al probar el juego lo notas, añade una segunda ronda ganadora en una versión futura.

Al final el jugador ve un perfil según sus decisiones:

- **Impulsivo:** lanzó B en 2 o más rondas donde no era la mejor decisión.
- **Cauteloso:** eligió seguir probando o quedarte con A en 3 o más rondas donde la mejor decisión era otra.
- **Equilibrado:** el resto de los casos.

El perfil muestra también en qué rondas falló y qué lección correspondía a cada una.

## Lista de comprobación de un buen test A/B

Cada ronda enseña un error típico y la buena práctica que lo evita. Esta tabla las reune y sirve de pantalla final del juego y de sección del README, para que quien juegue se lleve algo que pueda aplicar.

| Ronda | Error que se evita | Buena práctica |
| --- | --- | --- |
| 1 | Decidir con pocos datos | Calcular antes cuánta gente necesitas |
| 2 | Decidir solo por quien tiene más | Mirar el p-valor y el intervalo, no solo la diferencia |
| 3 | Lanzar algo significativo pero minúsculo | Definir antes qué mejora mínima justifica el costo |
| 4 | Mirar los resultados antes de tiempo | Fijar de antemano cuánto dura la prueba y no decidir antes |
| 5 | Cambiar el reparto a mitad de la prueba | Mantener el mismo reparto toda la prueba o analizar cada periodo por separado |
| 6 | Seguir buscando un efecto que no aparece | Aceptar “no se detecta efecto” como respuesta válida |
| 7 | Mirar 20 métricas y quedarse con la que sale | Elegir una métrica principal antes de empezar |
| 8 | Analizar con un reparto roto | Comprobar que el reparto real coincide con el planeado antes de analizar nada |

El reparto no tiene que ser siempre 50/50. Lo que importa es que coincida con el que planeaste y que la asignación sea al azar.

## Plan de construcción

La primera versión necesita unos dos fines de semana: los pasos 1 y 2 en el primero, los pasos 3 y 4 en el segundo.

1. **Paso 1: el notebook.** Hace dos cosas separadas. Primero, guarda los conteos fijos de cada ronda y calcula su p-valor y su intervalo, que deben coincidir con la tabla de las 8 rondas. Segundo, con semilla fija, simula miles de tests con la verdad de cada ronda para mostrar con qué frecuencia sale un resultado así; por ejemplo, cuántas veces aparece una diferencia como la de la ronda 1 sin efecto real. También calcula el tamaño de muestra de la ronda 1.
2. **Paso 2: los textos.** Para cada ronda escribe el contexto en una línea, la explicación del resultado en dos líneas, la lección y el enlace a la fuente que la respalda (ver la tabla de fuentes). Guárdalo todo en `casos.json`.
3. **Paso 3: la interfaz.** Pantalla de ronda con barras simples, cuatro botones de decisión, pantalla de revelación y marcador. Puedes hacerla en Lovable o en HTML con JavaScript, leyendo `casos.json`.
4. **Paso 4: perfil, prueba y publicación.** Añade el perfil final, haz que 3 personas lo jueguen sin ayuda y anota dónde dudan. Ajusta los textos, escribe el README y publica.

El proyecto está terminado cuando se juega en unos 5 minutos, el notebook reproduce todos los números y quien lo prueba entiende cada explicación sin preguntarte.

## README y presentación

El README debe poder leerse en 2 minutos y tener estas partes, en este orden:

1. Una frase de gancho y el enlace para jugar.
2. Por qué existe el proyecto, en un párrafo.
3. Qué aprende cada ronda, en una tabla de 8 filas.
4. Decisiones técnicas: conteos fijados a mano, simulaciones con semilla fija, pruebas usadas y por qué, y el método del intervalo (intervalo normal o de Wald).
5. Límites del proyecto.
6. Cómo reproducir los casos con el notebook.

Para el portafolio, enseña primero el juego y después el notebook. Cuenta en una o dos frases qué error típico evita cada ronda. Evita prometer impacto de negocio: es un proyecto de aprendizaje con datos simulados, y decírselo al lector da más credibilidad que ocultarlo.

## Límites y riesgos

- **Datos simulados.** El juego enseña razonamiento, no resultados de un negocio real. Dilo en el README.
- **Parecer un quiz más.** Lo evitan el notebook reproducible y el documento de decisiones estadísticas. Sin ellos, el proyecto vale mucho menos.
- **Alcance de 8 casos.** No cubre métodos bayesianos ni tests secuenciales. Menciónalo como mejora futura en vez de añadirlo ahora.
- **La verdad la defines tú.** Como el efecto real lo eliges al simular, documenta cada elección y la semilla.
- **Parecido con otras páginas.** Existen juegos de decisión con A/B tests, como el de Lukas Vermeer. Escribe tus propios casos y textos y no copies los de nadie.
