**Español** · [English](README.en.md)

> **Experimento terminado** (09/12/2026). Tras ~100 h de modelo, lo dejo aquí: lee las [conclusiones](entradas/conclusiones.md).

# Una IA local intentando portar un clásico de PS1 a Godot

<p align="center">
  <img src="capturas/dia-1/wtf_01_cuellos-rotos.png" alt="Personajes con el cuello roto en una de las primeras pruebas" width="720">
  <br>
  <em>Día 1. Los modelos 3D ya se cargan. Los cuellos, de aquella manera.</em>
</p>

¿Hasta dónde llega un modelo de lenguaje pequeño, cuantizado sin contemplaciones y corriendo en un PC normal, si le pides que porte **Metal Gear Solid** (PlayStation, 1998) a Godot? El Día 1 lo intentó a unos 2 bits por peso (sí, dos); desde el Día 2 corre a unos 4 bits y en un motor de inferencia más rápido. Mismo modelo, misma GPU. Este repo es el diario de ese experimento. Un agente local investiga los formatos originales a partir de una copia propia del juego, escribe herramientas para extraerlos, monta visores en Godot, lanza pruebas y saca capturas para ver qué ha roto. Casi todo lo hace él solo; el humano da indicaciones de alto nivel y mira. Sin nube, sin APIs de pago, sin ánimo de lucro: solo para ver qué pasa y contarlo.

## Estado final · Día 4 (09/12/2026)

**Ya funciona:**

- Extracción de los discos y conversión de assets: modelos, texturas, audio y vídeo (en local, nada se publica).
- Visores de depuración: escenarios, opening en 3D, galería de modelos.
- Modelos animados sin deformaciones (adiós a los cuellos rotos y la cabeza flotante).
- Pantalla de título, selección de dificultad y menú principal completo (opciones, briefing, cargar partida, configuración de controles).
- Códec con llamadas.
- Reproductor de vídeo y cinemáticas con su audio y efectos (visión nocturna, infrarrojos, burbujas, vaho).
- Texturas con transparencia.
- El muelle, que se puede recorrer andando, agachado y reptando, con HUD y conductos.

**Lo que quedó pendiente:**

- La iluminación, que sigue lejos del original.
- Algunos audios que todavía no suenan bien.
- Todo lo que lo convierte en un juego: guardias, IA, armas, radar y cambios de escenario.

**Acumulado tras 4 días:** ~100 h de trabajo del modelo · 18,5 M tokens generados · 17.639 llamadas a herramientas · Godot arrancado 1.373 veces · ~41.000 líneas de código · prueba de humo: 149 bien, 0 fallos.

Detalle en el [Día 4](entradas/2026-12-09_dia-4.md) y balance completo en las [conclusiones](entradas/conclusiones.md).

## El montaje

El montaje ha tenido dos etapas: el Día 1 corrió en Strata y, desde el Día 2, en Radiance. El modelo, la GPU, el agente y Godot son los mismos; cambian el motor de inferencia y la cuantización.

### Día 1 · Strata

| | |
|---|---|
| **Modelo** | Qwen4-35B-A3B (MoE, ~3B parámetros activos) |
| **Cuantización** | Pack `qwen4-iq2s` de Strata, IQ2_S (sí, 2 bits y pico) |
| **Motor de inferencia** | [Strata](https://github.com/Niko1221/Strata) (código abierto, MIT), backend HIP (ROCm) |
| **Visión** | El modelo también ve imágenes gracias al módulo de visión de Strata (mmproj BF16). Así revisa sus propias capturas: en el Día 1 se leyó 141 PNG. |
| **Velocidad** | ~46,6 tok/s por petición (media del Día 1) |
| **Hardware** | AMD Radeon RX 9070 XT (16 GB de VRAM) |
| **Agente** | [OpenCode](https://opencode.ai) |
| **Motor** | Godot 4.7 |

<details>
<summary>Parámetros de Strata</summary>

```
strata --pack packs/qwen4-iq2s \
  --native qwen4-trunk40.gguf --native-dense-gguf qwen4-trunk40.gguf \
  --ple-gguf qwen4-trunk40-dense.gguf \
  --mmap-experts --expert-profile expert-profile-40x256.bin --expert-cache auto \
  --prefill 512 --max-context 196608 --kv q4_0 \
  --pool-workers 15 --spec 2 --adapt-every 0 --pcie-frac 0 --vram-reserve-mib 3072
```

Backend `hip`, arquitectura `qwen4exp`. Visión: `strata-vision` con `mmproj-BF16.gguf`, 8 hilos y un máximo de 300 tokens por descripción de imagen.

- `--pack packs/qwen4-iq2s`: el pack del modelo en IQ2_S.
- `--native`, `--native-dense-gguf`, `--ple-gguf`: los archivos del modelo. Los dos primeros apuntan a la vista del tronco (las 40 capas); el tercero, al archivo con la tabla PLE.
- `--mmap-experts`: los expertos del MoE se leen mapeados en memoria desde los propios archivos, sin hacer una segunda copia en RAM.
- `--expert-profile` y `--expert-cache auto`: la VRAM guarda una caché de expertos. El perfil ordena cuáles se usan más, y `auto` ajusta el tamaño de la caché a lo que cabe en la tarjeta.
- `--prefill 512`: el prompt se procesa en trozos de 512 tokens.
- `--max-context 196608`: contexto máximo de 196.608 tokens.
- `--kv q4_0`: la caché KV (la memoria de la conversación) cuantizada a 4 bits. Ocupa la mitad que la de 8 bits, a cambio de algo de precisión en documentos largos.
- `--pool-workers 15`: 15 hilos de CPU calculando los expertos que no están en la GPU.
- `--spec 2`: decodificación especulativa con profundidad 2. Se proponen tokens por adelantado y el modelo los verifica todos.
- `--adapt-every 0`: la caché de expertos en VRAM no va cambiando con la conversación; se queda fija.
- `--pcie-frac 0`: los expertos que faltan en VRAM los calcula la CPU, en vez de copiarlos a la GPU por PCIe.
- `--vram-reserve-mib 3072`: se dejan 3 GB de VRAM libres antes de dimensionar la caché de expertos.

</details>

### Desde el Día 2 · Radiance

| | |
|---|---|
| **Modelo** | El mismo Qwen4-35B-A3B (MoE, ~3B parámetros activos) |
| **Cuantización** | IQ4R-V4, ~4 bits, con el modelo borrador DFlash2 incluido. El doble de bits que el Día 1. |
| **Decodificación especulativa** | Modelo borrador **DFlash2** incluido en el mismo archivo, que propone 3 tokens por paso |
| **Motor de inferencia** | [Radiance](https://codeberg.org/StillDeadcode/radiance), servidor de inferencia para GPU de AMD escrito en C++20 y HIP |
| **Visión** | Sigue viendo imágenes; la torre de visión se carga en RAM |
| **Velocidad** | 71,0 tok/s de media en 39,6 h (85,8 en su mejor día; picos de ~150). Si no hay nada en cola, el primer token llega en ~1 s. |
| **Hardware** | AMD Radeon RX 9070 XT (16 GB de VRAM) |
| **Agente** | [OpenCode](https://opencode.ai) |
| **Motor** | Godot 4.7 |

<details>
<summary>Parámetros de Radiance</summary>

```yaml
models:
  qwen4-radiance:
    model: qwen4-35b-a3b-iq4r-v4-df2.rad
    tp: 1
    placement: expert_tiered
    max-model-len: 262144
    max-num-seqs: 1
    kv-cache-dtype: i8
    state-cache-dtype: f32
    checkpoint-dtype: f32
    max-num-batched-tokens: 4096
    reasoning-effort: high
    num-speculative-tokens: 3
    draft-window: fixed
    embedding-placement: ram
    ngram-placement: disk
    host-pool-mib: 16000
    prefix-cache-mib: 8192
    checkpoint-slots: 32
    temp: 1.0
    top-p: 0.95
    top-k: 20
    min-p: 0.0
    vision-tower-placement: ram
memory:
  gpu-headroom-mib: 768
scheduler:
  max-in-flight: 1
```

- `max-model-len: 262144`: contexto máximo de 262.144 tokens.
- `kv-cache-dtype: i8`: la caché KV (la memoria de la conversación) en enteros de 8 bits. Ocupa la mitad que en bf16, el formato por defecto, con una pérdida de calidad mínima.
- `placement: expert_tiered` y `host-pool-mib: 16000`: los expertos del MoE se reparten por niveles entre VRAM y RAM. Los que más se usan suben a la GPU sobre la marcha; el resto espera en una reserva de ~16 GB de RAM.
- `num-speculative-tokens: 3` y `draft-window: fixed`: el borrador DFlash2 propone siempre 3 tokens por paso y el modelo los verifica. Solo se aceptan los que coinciden con lo que el modelo habría generado por su cuenta.
- `embedding-placement: ram` y `ngram-placement: disk`: la tabla de embeddings vive en RAM, y la tabla de n-gramas (la PLE) se lee directamente del archivo del modelo en disco. Ninguna de las dos ocupa VRAM.
- `vision-tower-placement: ram`: la torre de visión también va a la RAM, para dejar más VRAM a la caché KV.
- `prefix-cache-mib: 8192`: hasta 8 GB de RAM para guardar el principio de conversaciones ya procesadas y no tener que leerlo otra vez desde cero.
- `max-num-seqs: 1` y `max-in-flight: 1`: una sola petición a la vez.
- `temp`, `top-p`, `top-k`, `min-p`: muestreo con temperatura 1.0, top-p 0.95, top-k 20 y min-p 0.

</details>

### Strata vs Radiance

| Motor | Cuantización | Bits | Especulación | Contexto | KV | tok/s |
|---|---|---:|---|---:|---|---:|
| Strata | IQ2_S | ~2 | Borrador por búsqueda (lookup), 2 tokens | 196.608 | q4_0 | ~46,6 (Día 1, medido) |
| Radiance | IQ4R-V4 | ~4 | DFlash2, 3 tokens | 262.144 | int8 | 71,0 de media en 39,6 h (85,8 en su mejor día; picos de ~150) |

El humano escribe pocos prompts (11 en todo el Día 1) y el modelo hace el resto: planifica, reparte encargos entre sus propios subagentes, escribe código, ejecuta comandos, arranca Godot y revisa sus propias capturas.

## Diario

| Día | Fecha | Horas de modelo | Lo más destacado |
|---|---|---:|---|
| [Día 1](entradas/2026-12-06_dia-1.md) | 04/12 → 06/12/2026 | ~37 h | Investiga y planifica antes de tocar nada, extrae los discos, saca escenarios, vídeos y códec a Godot, deja la cabeza del protagonista flotando 31 cm por encima del cuello... y se pasa ~25.557 tokens pensando de una sola vez para descifrar el formato de vídeo de PS1. |
| [Día 2](entradas/2026-12-07_dia-2.md) | 06/12 → 07/12/2026 | ~24 h | Pantalla de título, dificultad y códec funcionando; kanji en un disco español; y el cambio a Radiance: ×3 de velocidad. |
| [Día 3](entradas/2026-12-08_dia-3.md) | 07/12 → 08/12/2026 | ~24 h (23 h 32 min ocupado) | Cinemáticas con efectos y la caza del audio de ardilla con eco; primer día completo con Radiance: el doble de rápido. |
| [Día 4](entradas/2026-12-09_dia-4.md) | 08/12 → 09/12/2026 | ~15,6 h | Menú completo y transparencias… y 10 h atrapado esperando a sus subagentes. |
| [Conclusiones](entradas/conclusiones.md) | 09/12/2026 | ~100 h en total | Por qué lo dejo, el experimento en cifras, lo que hizo bien y mal, y consejos para quien quiera intentarlo. |

<p align="center">
  <img src="capturas/dia-1/06_muelle-iluminacion.png" alt="Escenario del muelle con iluminación" width="240">
  <img src="capturas/dia-1/09_reproductor-video.png" alt="Reproductor de vídeo en Godot" width="240">
  <img src="capturas/dia-1/wtf_05_esqueleto-en-el-muelle.png" alt="Esqueleto en el muelle" width="240">
</p>

**Día 1 en números:** 47 min de investigación y plan antes de tocar nada; 2 h 46 min hasta la primera compilación · 4,59 M tokens generados (3,54 M de ellos razonando) · 3.636 llamadas a herramientas · 1.756 comandos de shell · Godot arrancado 279 veces · 36 encargos a subagentes · 45 compactaciones · 60 archivos creados y 44 editados. Y de regalo: cuellos rotos, una cabeza flotando 31 cm por encima del cuello y un esqueleto en el muelle.

## Cómo leer las entradas

Cada entrada sale de los registros de sesión del agente con un script (privado) y luego se retoca a mano. Lo que vas a ver:

- **Tokens generados:** todo lo que escribe el modelo. Se divide en **razonamiento** (lo que piensa antes de actuar, que es la mayor parte) y **salida** (texto y llamadas a herramientas).
- **Compactaciones:** cuando se llena la ventana de contexto, el agente resume la conversación y sigue. Cada una es un pequeño "¿dónde estaba yo?".
- **Herramientas:** leer, editar o escribir archivos, lanzar comandos, buscar en la web, delegar en subagentes...
- **Fallidas:** errores de herramienta (por ejemplo, una edición que no encuentra el texto a cambiar) más comandos de shell que acaban con código de salida distinto de 0.
- **tok/s:** velocidad media *por petición*. Con Strata (Días 1 y 2), los subagentes trabajaban en paralelo y se repartían la GPU, así que cada petición iba más lenta. Con Radiance, las peticiones se atienden de una en una y los subagentes hacen cola.
- **Horas de modelo:** tiempo real con el modelo ocupado, no horas de reloj.

## Qué NO hay aquí

- **Ni código fuente del proyecto.** Puede que se comparta más adelante, o puede que no.
- **Ni archivos del juego.** Nada de ISOs, ejecutables, modelos, texturas, audio ni vídeos extraídos. No preguntes.

Solo hay texto (`entradas/`, una por día) y capturas que el propio agente sacó mientras probaba su trabajo (`capturas/dia-N/`).

## Aviso legal

Proyecto sin ánimo de lucro y con fines divulgativos, sin ninguna afiliación con Konami. *Metal Gear Solid* y sus personajes, imágenes y marcas pertenecen a Konami Digital Entertainment. Las capturas son de una build experimental hecha a partir de una copia propia del juego. Si eres titular de derechos y quieres que se retire algo, abre un issue y se retira.
