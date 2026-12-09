**Español** · [English](conclusiones.en.md)

# Conclusiones: 100 horas después

_09/12/2026 · cuatro días, del 04/12 al 09/12/2026 · modelo: Qwen4-35B-A3B en local_

## Por qué lo dejo

Porque va demasiado lento y el resultado está por debajo de lo que esperaba. Tras ~100 horas de modelo hay un menú completo, unas cinemáticas que se mueven y un muelle por el que se puede reptar, pero no hay un juego. Y cada avance pide muchas horas y muchas correcciones del humano.

No lo cuento como un fracaso. Esto era un experimento sobre los límites de un modelo local, y encontrar el límite también es un resultado. Este es.

## El experimento en cifras

| Concepto | Cifra |
|---|---:|
| Horas de reloj | 116,4 h |
| Horas con el modelo ocupado | 100,2 h |
| Prompts del humano | 50 (25 de ellos, avisos de bugs) |
| Turnos del asistente | 14.758 |
| Encargos a subagentes | 165 |
| Compactaciones de contexto | 147 |
| Tokens generados | 18,5 M (14,24 M razonando, 77 %) |
| Tokens de entrada | 57,9 M + 1.672 M leídos de caché |
| Llamadas a herramientas | 17.639 (72 fallidas, 0,4 %) |
| Comandos de shell | 9.362 |
| Veces que arrancó Godot | 1.373 |
| Archivos del proyecto | 221 creados, 148 editados (1.638 ediciones), 252 borrados |
| Búsquedas web | 54, más 100 descargas (todas el Día 1) |
| Prueba de humo final | 149 bien · 0 fallos · 4 omitidas |

**Código escrito:** unas 41.000 líneas.

- GDScript: 19.141 líneas en 56 archivos (11.627 de juego y 7.472 de tests).
- Python: 18.286 líneas en 37 archivos, casi todo herramientas de extracción y conversión.
- Documentación: 12 documentos, 3.213 líneas.
- Escenas de Godot: 11.

## Por día y por motor

| Día | Motor | Ocupado | Tokens | tok/s | 1er token | Prompts humanos |
|---|---|---:|---:|---:|---:|---:|
| [1](2026-12-06_dia-1.md) | Strata | 37,0 h | 4,59 M | 46,6 | 46 s | 11 |
| [2](2026-12-07_dia-2.md) | Strata → Radiance | 24,0 h | 2,78 M | 44,0 | 44 s | 7 |
| [3](2026-12-08_dia-3.md) | Radiance | 23,6 h | 8,10 M | 85,8 | 18 s | 27 |
| [4](2026-12-09_dia-4.md) | Radiance | 15,6 h | 3,04 M | 47,7 | 9 s | 5 |

| Motor | Cuantización | Horas | Tokens | tok/s | 1er token | Prefill (tok/s) |
|---|---|---:|---:|---:|---:|---:|
| Strata | IQ2_S | 60,6 h | 7,17 M | 44,7 | 46,2 s | 47 |
| Radiance | IQ4R-V4 + DFlash2 | 39,6 h | 11,34 M | 71,0 | 14,2 s | 341 |

Radiance lo hizo más rápido: más tokens en menos horas y una espera hasta el primer token tres veces menor. Pero no lo hizo mucho mejor. El cuello de botella nunca fue la velocidad, sino el criterio del modelo.

## ¿En qué se fue el tiempo?

Sumando las horas de todos los subagentes, aunque trabajaran en paralelo, salen 175,7 h. Los temas principales:

| Tema | Horas | % |
|---|---:|---:|
| Extracción y formatos | 36,6 | 21 % |
| Cinemáticas | 31,4 | 18 % |
| Códec | 23,3 | 13 % |
| Audio | 21,9 | 12 % |
| Título y menús | 20,3 | 12 % |
| Transparencias | 11,2 | 6 % |
| Gameplay y cámara | 10,9 | 6 % |
| Docs y validación | 9,8 | 6 % |
| Iluminación | 9,0 | 5 % |

```mermaid
pie showData
    title Horas de subagentes por tema
    "Extracción y formatos" : 36.6
    "Cinemáticas" : 31.4
    "Códec" : 23.3
    "Audio" : 21.9
    "Título y menús" : 20.3
    "Transparencias" : 11.2
    "Gameplay y cámara" : 10.9
    "Docs y validación" : 9.8
    "Iluminación" : 9.0
```

## ¿Se vuelve torpe al crecer el proyecto?

Por token o por herramienta, no. Las llamadas fallidas pasaron del 0,88 % del Día 1 al 0,22 %, 0,28 % y 0,34 % de los días siguientes. Cada edición pasó de costar 16,5 K tokens a 10,0 K. Y la proporción de razonamiento se mantuvo estable en torno al 77 %.

Lo que sí se nota es la presión. El Día 3 compactó el contexto 2,17 veces por hora (frente a ~1,25 el resto de días) y soltó 466 «ugh». El Día 4 es otra cosa: no es torpeza, es un fallo de organización. La sesión principal se quedó atrapada esperando a sus subagentes y no supo salir del bucle.

## Lo que hizo bien

- **Descifrar los formatos del disco casi solo.** Modelos, texturas, audio, vídeo, cinemáticas y caras del códec, con una cadena de extracción que se puede repetir de principio a fin. Es la parte más impresionante del experimento.
- **Disciplina de validación.** Una prueba de humo con 149 comprobaciones, documentos que citan el código decompilado y solo un 0,4 % de llamadas fallidas en cuatro días.
- **Investigar antes de programar.** El Día 1 dedicó sus primeros 47 minutos a leer, buscar y planificar antes de tocar nada. Todas las búsquedas web del experimento son de ese día.

## Lo que hizo mal

- **No ve sus propios fallos visuales.** Se sacó cientos de capturas y aun así no detectó codos al revés, un torpedo boca abajo o texturas negras donde debía haber transparencia. Los encontró el humano.
- **Se inventa lo que no encuentra.** Sonidos, luces, niebla… hasta que se le pidió que se ciñera al disco. Y discutió cuatro veces que la música de los logos no existía.
- **Da cosas por arregladas sin comprobarlas.** El audio «arreglado» seguía mal; la transparencia «arreglada» volvió a romperse.
- **Se organiza mal.** El Día 4 lo deja claro: diez horas mirando cómo trabajaban otros.
- **Prioridades.** La iluminación y las transparencias, lo que más se nota a simple vista, se llevaron solo un 11 % del tiempo, y tarde.

## Cuánto tuvo que guiarle el humano

50 prompts en cuatro días, la mitad para avisar de bugs. El Día 3, el de las cinemáticas y el audio, se llevó 27. Algunos momentos representativos, parafraseados y sin tacos:

- «Esto se parece al juego lo que un huevo a una castaña.»
- El aviso de los «ratones con eco»: el audio sonaba acelerado y duplicado.
- «Te lo he dicho cuatro veces: la música de la intro existe.»
- «Lee el código decompilado y no asumas nada.»
- La pista clave para las transparencias: un color concreto marca qué píxeles son transparentes.
- «Confirma que funciona antes de darlo por arreglado.»

Sin esas intervenciones, una buena parte de lo que funciona hoy seguiría roto, y el modelo seguiría convencido de que estaba bien.

## ¿Qué ha salido?

Una demo técnica de la capa de presentación: logos, intro, pantalla de título y menús, códec, cinemáticas con su audio y un muelle que se puede recorrer andando, agachado y reptando.

Lo que no hay: guardias, IA, armas, objetos, radar, daño ni cambios de escenario. La iluminación sigue lejos del original. Como juego, es bastante menos del 5 % de los sistemas.

## Para quien quiera intentarlo

- **Dale listas de bugs concretas y capturas de referencia.** «Está raro» no le sirve; «el codo se dobla hacia fuera en esta captura», sí.
- **Oblígale a sacar capturas del antes y el después y a compararlas con el original.** Por sí solo no se da cuenta de lo que ve.
- **Exígele que lea el código de referencia en vez de adivinar.** Cuando no encuentra algo, se lo inventa con mucha seguridad.
- **Limita los encargos a subagentes y vigila los bucles de espera.** Un orquestador que no sabe esperar quema horas sin hacer nada.
- **La velocidad ayuda, pero el cuello de botella es el criterio.** Casi duplicar los tokens por segundo no duplicó el progreso.
- **Un 35B-A3B local es un buen ayudante de ingeniería inversa,** no un desarrollador de juegos autónomo. Todavía.

## Gracias

A los proyectos de la comunidad en los que se apoyó todo esto: la decompilación del juego, las herramientas de la comunidad para sus formatos, FFmpeg y vgmstream. Y a [Strata](https://github.com/Niko1221/Strata) y [Radiance](https://codeberg.org/StillDeadcode/radiance), que hicieron posible correr todo en un PC normal.

El repo se queda como registro del experimento. El código fuente y los archivos del juego siguen sin publicarse.
