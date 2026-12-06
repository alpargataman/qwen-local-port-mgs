**Español** · [English](README.en.md)

# Una IA local intentando portar un clásico de PS1 a Godot

<p align="center">
  <img src="capturas/dia-1/wtf_01_cuellos-rotos.png" alt="Personajes con el cuello roto en una de las primeras pruebas" width="720">
  <br>
  <em>Día 1. Los modelos 3D ya se cargan. Los cuellos, de aquella manera.</em>
</p>

¿Hasta dónde llega un modelo de lenguaje pequeño, cuantizado a lo bestia y corriendo en un PC normal, si le pides que porte **Metal Gear Solid** (PlayStation, 1998) a Godot? Este repo es el diario de ese experimento. Un agente local investiga los formatos originales a partir de una copia propia del juego, escribe herramientas para extraerlos, monta visores en Godot, lanza pruebas y saca capturas para ver qué ha roto. Casi todo lo hace él solo; el humano da indicaciones de alto nivel y mira. Sin nube, sin APIs de pago, sin ánimo de lucro: solo para ver qué pasa y contarlo.

## El montaje

| | |
|---|---|
| **Modelo** | Qwen4-35B-A3B (MoE, ~3B parámetros activos) |
| **Cuantización** | IQ2 (sí, 2 bits y pico) |
| **Hardware** | GPU AMD con 16 GB de VRAM |
| **Agente** | [OpenCode](https://opencode.ai) |
| **Motor** | Godot 4.7 |

El humano escribe pocos prompts (11 en todo el Día 1) y el modelo hace el resto: planifica, reparte encargos entre sus propios subagentes, escribe código, ejecuta comandos, arranca Godot y revisa sus propias capturas.

## Diario

| Día | Fecha | Horas de modelo | Lo más destacado |
|---|---|---:|---|
| [Día 1](entradas/2026-12-06_dia-1.md) | 04/12 → 06/12/2026 | ~37 h | Extrae los discos, saca escenarios, vídeos y códec a Godot... y se pasa ~25.557 tokens pensando de una sola vez para descifrar el formato de vídeo de PS1. |

<p align="center">
  <img src="capturas/dia-1/06_muelle-iluminacion.png" alt="Escenario del muelle con iluminación" width="240">
  <img src="capturas/dia-1/09_reproductor-video.png" alt="Reproductor de vídeo en Godot" width="240">
  <img src="capturas/dia-1/wtf_03_bloque-rojo.png" alt="El protagonista convertido en un bloque rojo" width="240">
</p>

**Día 1 en números:** 4,59 M tokens generados (3,54 M de ellos razonando) · 3.636 llamadas a herramientas · 1.756 comandos de shell · Godot arrancado 279 veces · 36 encargos a subagentes · 45 compactaciones · 60 archivos creados y 44 editados. Y de regalo: cuellos rotos, una cabeza flotante y el protagonista convertido en un bloque rojo.

## Cómo leer las entradas

Cada entrada sale de los registros de sesión del agente con un script (privado) y luego se retoca a mano. Lo que vas a ver:

- **Tokens generados:** todo lo que escribe el modelo. Se divide en **razonamiento** (lo que piensa antes de actuar, que es la mayor parte) y **salida** (texto y llamadas a herramientas).
- **Compactaciones:** cuando se llena la ventana de contexto, el agente resume la conversación y sigue. Cada una es un pequeño "¿dónde estaba yo?".
- **Herramientas:** leer, editar o escribir archivos, lanzar comandos, buscar en la web, delegar en subagentes...
- **Fallidas:** errores de herramienta (por ejemplo, una edición que no encuentra el texto a cambiar) más comandos de shell que acaban con código de salida distinto de 0.
- **tok/s:** velocidad media *por petición*. Sale más baja de lo que da la GPU con una sola petición porque los subagentes trabajan en paralelo y se reparten la máquina.
- **Horas de modelo:** tiempo real con el modelo ocupado, no horas de reloj.

## Qué NO hay aquí

- **Ni código fuente del proyecto.** Puede que se comparta más adelante, o puede que no.
- **Ni archivos del juego.** Nada de ISOs, ejecutables, modelos, texturas, audio ni vídeos extraídos. No preguntes.

Solo hay texto (`entradas/`, una por día) y capturas que el propio agente sacó mientras probaba su trabajo (`capturas/dia-N/`).

## Aviso legal

Proyecto sin ánimo de lucro y con fines divulgativos, sin ninguna afiliación con Konami. *Metal Gear Solid* y sus personajes, imágenes y marcas pertenecen a Konami Digital Entertainment. Las capturas son de una build experimental hecha a partir de una copia propia del juego. Si eres titular de derechos y quieres que se retire algo, abre un issue y se retira.
