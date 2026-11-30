# Cómo funciona Parker, de principio a fin

> **Versión:** v6.18.0-sin-musica (30/11/2026)
>
> Esta es la guía única para entender **qué hace Parker, por qué lo hace y
> dónde está cada cosa en el código**. Está escrita para que puedas explicar
> cualquier parte del proceso sin haberlo programado tú. Los números finos de
> latencia están en [rendimiento.md](rendimiento.md); el detalle del cerebro
> doble, en [cerebro_doble.md](cerebro_doble.md); la agenda, en
> [agenda.md](agenda.md); el día a día, en [dia.md](dia.md); el hardware, en
> [placa.md](placa.md).

---

## 0. Resumen en 30 segundos

Parker es un **compañero de pantalla redonda**, no un asistente de chat. Corre
en una **Orange Pi 5 Pro (RK3588S, 8 GB)** con micrófono, altavoz y una pantalla
GC9A01 de 240×240 por SPI.

Su ciclo es siempre el mismo:

```
micrófono → ¿hay voz? → Whisper (texto) → ¿es una orden conocida?
                                             │ sí → la ejecuta y contesta (0 ms de LLM)
                                             │ no
                                             ▼
                                   cerebro (nube o local)
                                             │ frases en streaming
                                             ▼
                                   voz (Edge o Piper) → altavoz
                                             │
                                             ▼
                                   cara + memoria + ánimo
```

Y en paralelo, sin que nadie le hable:

- la **cara** sigue viva (parpadea, mira, gesticula);
- la **agenda** vigila alarmas cada segundo;
- la **autonomía** decide cada 15 minutos si hablar por su cuenta (y aprende
  cuándo hacerlo);
- el **ánimo** cambia con el tiempo y las conversaciones.

La idea que hay que llevarse: **Parker separa lo que sabe hacer con certeza de
lo que tiene que redactar un modelo**. Fecha, hora, nombre, agenda, apuntes,
tiempo, volumen, modos, wifi y apagado se resuelven con código; solo la
conversación abierta pasa por el LLM. Eso le da latencia baja, menos
invenciones y funcionamiento sin internet.

---

## 1. Las seis piezas (y sus módulos)

| Pieza | Qué hace | Módulo principal |
|---|---|---|
| **Oído** | Detecta voz, graba el turno y lo transcribe | `modulos/escucha.py` + `modulos/vad.py` + `modulos/filtro_stt.py` |
| **Cerebro** | Elige nube o local, compone el prompt, genera la respuesta y la limpia | `modulos/cerebro.py` |
| **Voz** | Convierte texto en audio y lo reproduce por frases | `modulos/voz.py` |
| **Memoria** | Guarda recuerdos, datos exactos y prosodia; los recupera | `modulos/memoria.py` + `modulos/hechos.py` + `modulos/prosodia.py` |
| **Cara** | Expresiones, gestos, parpadeo, lip-sync y pantalla SPI | `modulos/cara_parker.py` + `modulos/display_spidev.py` |
| **Autonomía** | Agenda, rutinas, iniciativa propia, ánimo y vínculo | `parker.py` + `modulos/agenda.py` + `modulos/rutinas.py` + `modulos/personalidad.py` |

Alrededor hay piezas que no son «IA», pero son las que hacen que Parker sea
útil: `acciones.py` (volumen, silencio, silbido), `apuntes.py` (notas y
contadores), `tiempo.py` (Open-Meteo), `wifi_setup.py` (configurar wifi sin
SSH), `pruebas.py` (autodiagnóstico por voz), `sonidos.py` (campana, silbido,
chime) y `version.py` (qué código corre).

---

## 2. El viaje de un turno, paso a paso

Este es el camino real que sigue una frase desde que la dices hasta que Parker
contesta. Es la parte que más te pueden preguntar.

### Paso 0 — Espera pasiva

El hilo de escucha tiene el micrófono abierto a **16 kHz, mono, bloques de
1024 muestras**. Cada bloque pasa por un filtro paso alto de 120 Hz (quita
ronquido y tele) y se mide su energía (RMS). En paralelo, si está disponible,
un **VAD neuronal Silero** dice la probabilidad de que sea voz, y un **AGC**
sube el nivel si hablas bajo.

No basta un golpe: hacen falta **dos bloques seguidos** de voz y un RMS mínimo.
Así una tos o una puerta no abren conversación.

### Paso 1 — Se abre el turno

Cuando hay voz:

- la cara pasa a `escuchando`;
- se guarda un **pre-roll de 0,3 s** para no perder la primera sílaba
  («Parker»);
- se lanza en segundo plano el precalentado del prefijo del cerebro (si está
  activado; ahora mismo `precalentar_turno: false`).

### Paso 2 — Se graba hasta el silencio

Se sigue leyendo audio mientras hablas. El turno se cierra cuando:

- pasan **0,6 s de silencio** (`silencio_corte_seg`), o
- se llega al máximo de **20 s** (`duracion_maxima_grabacion`).

Durante la grabación se usa un umbral más bajo (histéresis) para no cortar las
sílabas finales.

### Paso 3 — Se descarta lo que no es una frase

Antes de transcribir se comprueba que el turno tenga sentido:

- duración mínima **0,6 s** y al menos **5 bloques** con voz;
- se mide la **prosodia** (RMS, F0) para la señal débil de ánimo;
- se normaliza el pico del audio.

Si es un ruido corto, se descarta y se vuelve a escuchar sin molestar.

### Paso 4 — STT: voz → texto

`EscuchaParker.transcribir()` intenta primero la **nube** si el modo lo permite:

| Motor | Modelo | Tiempo típico | Cuándo |
|---|---|---|---|
| Nube | `whisper-large-v3-turbo` (Groq) | **~0,68 s** | modo online, o auto con red |
| Local | `faster-whisper base` int8 | **1,6-2,0 s** (hasta ~4,3 s con audio difícil) | modo local, o si la nube falla |

El local lleva `hotwords: "Parker, modo local…"` para que el modelo `base` no
transcriba «parquear». Si la nube falla, se cae al local durante 60 s y no se
reintenta en cada turno.

### Paso 5 — Filtros anti-ruido y anti-eco

El texto pasa por varias defensas antes de ejecutar nada:

1. **Eco del prompt**: si Whisper devuelve el texto de sesgo, se ignora.
2. **Eco de la propia voz**: si se parece a lo que Parker acaba de decir
   (similitud ≥ 0,72 y dentro de 12 s), se ignora. El micro está pegado al
   altavoz.
3. **Transcripción dudosa**: alucinaciones conocidas («Gracias por ver el
   vídeo»), repeticiones sin sentido («¡Ah! ¡Ah! ¡Ah!»), `no_speech_prob`
   alto, compresión rara o `avg_logprob` muy bajo.
4. **Comillas sueltas** del prompt: se limpian, no invalidan la frase.

Si queda texto, se imprime `Usuario: …` y empieza el enrutado.

### Paso 6 — Enrutado: ¿esto lo sabe hacer Parker solo?

Antes de llamar al modelo, `parker.py` prueba una cadena de intérpretes **en
este orden** (el orden importa y está probado):

1. **Modo demo** de la cara («Parker, modo demo», «para la demo»).
2. **Autodiagnóstico** («Parker, prueba», «prueba rápida»).
3. **Configurar wifi** («Parker, configura el wifi»).
4. **Modo completo** («modo local», «modo online», «¿en qué modo estás?»).
5. **Idioma** («parla català», «torna al castellà»).
6. **Voz** («voz local», «voz de internet»).
7. **Oído** («oído local», «oído en la nube»).
8. **Internet** («comprueba internet», «¿tienes internet?»).
9. **Cerebro** («ponte en local», «vuelve a la nube», «¿qué cerebro usas?»).
10. **Modo desconocido** («modo silencio»): se contesta que no existe, para que
    no acabe silenciando a Parker ni el LLM se lo invente.
11. **Acciones directas** (`acciones.procesar`): volumen, silencio, silbido.
12. **`_responder_sin_llm`**: rutinas, estar dormido/callado, música retirada,
    contadores, tiempo, agenda, apuntes, modo desconocido y respuestas directas
    (fecha, hora, nombre, cuerpo, «me he liado»).
13. **Si nada de lo anterior contesta**, se llama al cerebro con streaming.

Los intérpretes de las órdenes están en `modulos/acciones.py`; la ejecución y
los datos viven en el módulo de cada función (`agenda.py`, `rutinas.py`,
`pruebas.py`, `wifi_setup.py`…). Todos devuelven `None` si la frase no es suya.
Así una frase puede pasar por todos sin que ninguno la capture.

### Paso 7 — El cerebro compone el prompt

`CerebroParker` no manda solo tu frase. Compone tres piezas:

| Bloque | Contenido | ¿Cambia? |
|---|---|---|
| **Sistema estable** | Identidad de Parker + datos exactos de la persona (tabla de hechos) | casi nunca; es cacheable |
| **Historial** | Últimos 4 mensajes (2 intercambios) | cada turno |
| **Bloque volátil** | Ánimo, fecha/hora, recuerdos recuperados e instrucción de conversación | cada turno; va pegado al mensaje del usuario |

El orden es deliberado: Ollama reutiliza el **prefijo cacheado**. Si el ánimo
fuera en el sistema, cambiaría el prefijo en cada frase y se reprocesaría todo
el historial (medido: 2-3 s más de primer token). Por eso el historial guarda
el **texto exacto enviado**, no la pregunta limpia.

Además, según el mensaje, el cerebro puede añadir una instrucción de **modo
apoyo**:

- `explorar`: primera señal de bajón; reflejar y preguntar, sin consejos.
- `consolar`: segundo turno de bajón; validar y acompañar.
- `actuar`: solo si pide consejo; una sugerencia pequeña y realista.

### Paso 8 — Nube o local

```
¿modo local?  → Ollama local (qwen3.5-local:2b)
¿nube activa y con clave? → Groq (qwen/qwen3.8-27b)
        │
        └─ si falla antes de decir nada → el mismo turno sigue en Ollama
```

- La nube es la primaria porque redacta en ~1 s; el local es el respaldo.
- Si la nube falla, se marca un **circuit breaker** de 60 s: los siguientes
  turnos van directos al local, sin pagar 3 s de timeout cada vez.
- Si falla a mitad de frase, se corta ahí; no se repite la respuesta entera.
- Al arrancar (si `llama.precalentar` está activo) se comprueba que el modelo
  configurado siga existiendo en el proveedor; si no, se elige uno de
  `online.modelos_alternativos` o el primer modelo de texto disponible.
- En modo local no se intenta la nube ni una vez.

### Paso 9 — Streaming y frases

La respuesta llega por trozos. `dividir_oraciones()` separa las **frases
completas** del resto incompleto. Cada frase completa:

1. se limpia (etiquetas `[CARA:…]`, markdown, nombres equivocados, frases
   inventadas, plantillas);
2. se encola para sintetizar;
3. se sintetiza y se reproduce mientras el modelo sigue generando la siguiente.

El corte real es `max_oraciones: 2` (dos frases completas). `max_tokens` es
solo una red de seguridad. Si el modelo se corta a media palabra, el resto
incompleto no se dice.

### Paso 10 — Se guarda y se aprende

Al terminar de generar:

- se guarda el turno en el historial (texto limpio);
- se guarda un **recuerdo** en Chroma si el mensaje merece la pena (no un
  «hola» ni una pregunta);
- se extraen **hechos exactos** («me llamo…», «mi dentista es…», «soy alérgico
  a…») a la tabla SQLite;
- se actualiza el **ánimo** (energía, curiosidad, cariño);
- la cara vuelve a `neutral` y Parker vuelve a escuchar tras un enfriamiento
  de 0,6 s para no oírse a sí mismo.

---

## 3. El oído, con más detalle

### 3.1 VAD y umbral

Hay dos capas:

- **Silero VAD v6** (ONNX, incluido en faster-whisper) da una probabilidad de
  voz. Inicio en **0,18**; para mantener el turno, **0,10**.
- **Umbral por volumen** adaptativo: se mide el ruido de fondo y se exige
  `max(0,007; ruido_piso × 3,0)`. Sirve de respaldo si Silero no carga.

El AGC tiene ganancia máxima ×6 para voces bajas, pero el RMS mínimo
(**0,0035**) evita que el ruido de sala se convierta en «voz» y abra turnos
vacíos.

### 3.2 Micrófono por nombre, no por índice

`dispositivo_entrada: "usb"` busca el micro por nombre. Tras reiniciar la placa
los índices de ALSA cambian; buscar por índice dejó a Parker oyendo el códec
interno en silencio. Si el USB tarda en aparecer, se espera hasta 25 s al
arrancar, se refresca PortAudio y se avisa con un chime cuando está listo.

### 3.3 Vigilante del micrófono

Si la entrada entrega **silencio absoluto** (RMS < 0,0005) durante 90 s, se
cierra el flujo, se vuelve a buscar el micro por nombre y se reabre. Cubre el
caso de USB a medio conectar o índice cambiado sin reiniciar la placa.

### 3.4 Barge-in (interrumpir a Parker)

Mientras Parker habla, un hilo aparte abre el micro y transcribe ventanas de
**1,4 s** con **0,4 s de solape**. Solo corta si oye una orden de parada
(«Parker, para», «cállate», etc.) y la frase **no** es eco de lo que Parker
está diciendo. Si el micro no admite entrada y salida a la vez, el barge-in se
desactiva solo y el turno normal sigue.

---

## 4. El cerebro doble

### 4.1 Por qué hay dos

El cuello de la placa es la generación: el 3B anterior tardaba ~8,75 s al
primer token en caliente, y más cuando los núcleos grandes pasaban de 75 °C.
El 2B actual baja a ~3,0 s de TTFB; la nube responde en ~0,5-0,7 s al primer
token. Pero Parker no puede depender de internet: si se cae, el mismo turno lo
contesta el local.

**Lo que viaja al cerebro** es solo texto: identidad, ánimo, 3 recuerdos
recortados, los últimos turnos y tu frase. **No** viaja audio (salvo que el
STT esté en modo nube), ni la base de recuerdos, ni la cara, ni el estado
completo. Si la voz es Edge, el texto de la respuesta también viaja a
Microsoft; Piper es local.

### 4.2 Modos

Hay dos modos completos, y se guarda el modo entero, no las piezas sueltas:

| Modo | Cerebro | Oído | Voz |
|---|---|---|---|
| **online** | nube (Groq) con respaldo local | nube y, si falla, local | Edge (`es-ES-XimenaNeural`) |
| **local** | Ollama en la placa | Whisper local | Piper (`es_ES-davefx-medium`) |

Se guarda en `parker.modo.json` como `{"modo": "online"}` o `{"modo": "local"}`,
con `por_red` para saber si el paso a local lo provocó la falta de red. Si el
local fue por red, al volver internet se recupera solo; si lo pediste tú, se
respeta.

Las órdenes sueltas («voz local», «oído local», «cerebro local») siguen
existiendo. No se guardan por sí solas: si el conjunto queda mixto, no se
escribe nada y Parker lo avisa; si al cambiar una pieza el conjunto queda en un
modo completo, se guarda. Así un reinicio no deja un estado que nadie ha
pedido.

### 4.3 Qué hace el cerebro con la respuesta

Antes de hablar, la respuesta pasa por una cadena única de limpieza
(`_limpiar_respuesta`):

- quita `[CARA:…]`, tokens de canal, HTML, vallas y markdown;
- quita frases de plantilla («¿En qué puedo ayudarte?», «Estoy aquí para…»);
- quita frases meta («déjame analizar…»);
- quita actividades y recuerdos inventados («he estado escuchando graves», «la
  receta que te mencioné») si no hay un recuerdo real detrás;
- corrige el vocativo: Parker no llama «Parker» a su amigo, ni dice «Soy Alan»;
- si todo era invención, dice «Perdona, me he liado. ¿Me lo repites?».

### 4.4 Respuestas directas (sin LLM)

Antes de llamar al modelo, `respuesta_directa()` contesta con datos exactos:

- fecha y hora, incluidas «mañana», «ayer», «en 7 días», «el próximo lunes»;
- cómo se llama la persona, cómo se llama Parker;
- si tiene cuerpo o manos;
- cuánto tiempo os conocéis y el vínculo;
- «no te entiendo», «te has liado» → reparación breve;
- señal de riesgo → respuesta de contención determinista, sin LLM.

Esto evita que un modelo pequeño invente datos que Parker sabe con certeza.

---

## 5. La voz

### 5.1 Dos motores

| Motor | Cuándo | Ventaja | Coste |
|---|---|---|---|
| **Edge TTS** (`es-ES-XimenaNeural`) | modo online | voz natural | necesita internet; ~1,8-2,3 s por frase |
| **Piper** (`es_ES-davefx-medium`) | modo local o si Edge falla | 100 % local; ~0,36 s | voz más robótica |

Piper se carga **siempre** como respaldo. Si Edge falla, se marca un
enfriamiento de 60 s y se usa Piper sin dejar a Parker mudo. El volumen se
aplica al PCM en ambos motores, para que «baja el volumen» suene igual.

### 5.2 Cola de dos etapas (look-ahead)

No se sintetiza toda la respuesta y luego se reproduce. Hay dos hilos y dos
colas:

```
frase n     → cola_voz → hilo orador (sintetiza) → cola_audio → hilo reproductor (suena)
frase n+1   →              sintetiza mientras n suena
```

Así desaparece el hueco muerto entre frases. La boca se mueve con la
**envolvente real del audio** que suena, no con un temporizador a ciegas.

### 5.3 Silencio, volumen y silbido

- «baja el volumen», «súbelo», «volumen al 40 %» → cambios reales, guardados en
  `parker.volumen.json`.
- «silencia» / «quita el silencio» → mute y vuelta.
- «silba» → genera un silbido real con `sonidos.silbar()` y espera a que suene
  antes de volver a escuchar, para no contestarse a sí mismo.

---

## 6. La memoria

Parker tiene **tres memorias distintas**, y conviene no mezclarlas:

### 6.1 Recuerdos conversacionales (ChromaDB)

- Modelo de embeddings: `paraphrase-multilingual-MiniLM-L12-v2`.
- Con `solo_recuerdos_usuario: true` se guarda **solo el mensaje del usuario**
  (con prefijo «Usuario:»), no la respuesta de Parker. El **vector se genera
  con ese mismo mensaje**: una pregunta nueva se compara con preguntas viejas
  y no se diluye con la respuesta.
- Se recuperan `top_k_recuerdos: 3`, recortados a 140 caracteres.
- Desde noviembre hay **búsqueda híbrida**: semántica (Chroma) + léxica (FTS5
  sobre un SQLite aparte) fundidas con Reciprocal Rank Fusion. La léxica
  rescata nombres propios y datos exactos que el embedding pierde.
- No se guarda cualquier cosa: `_merece_recuerdo()` descarta saludos,
  preguntas y frases vacías. Solo quedan experiencias y datos de la persona.

### 6.2 Hechos exactos (SQLite)

`modulos/hechos.py` extrae con regex datos como:

- dentista, médico, profesor, mascota, trabajo, estudios, edad, cumpleaños;
- alergias (se agrupan: penicilina y frutos secos son dos datos, no una
  corrección);
- ciudad (`vivo en`), familia y gustos favoritos.

El **nombre de la persona** no va en esta tabla: se aprende en
`personalidad.py` con «me llamo X» y se guarda en `parker.estado.json`.

No borra el valor viejo: lo invalida con `hasta`. El bloque de hechos va en el
**system estable** del prompt, así que no paga prefill en cada turno.

### 6.3 Prosodia (SQLite)

Cada turno guarda RMS (dB), F0 media y densidad de voz. `tendencia()` compara
los últimos 3 días con la línea base de 14 días de la propia persona. Es una
**señal débil**: solo sirve para que la iniciativa pregunte por el bienestar
si la voz suena más baja de lo habitual. No es un diagnóstico y no cambia las
respuestas.

### 6.4 Borrar la memoria

«Parker, borra tu memoria» **no borra a la primera**: pregunta y espera una
segunda orden en 60 s. Si se confirma, vacía Chroma y su índice FTS5, hechos,
prosodia y el historial de la sesión. **No** toca agenda, apuntes ni
personalidad. Para vaciar solo los recuerdos vectoriales (Chroma + FTS5) está
`tools/recuerdos.py --borrar`; el borrado por voz vacía además hechos y
prosodia.

---

## 7. La personalidad

### 7.1 La ficha

`modulos/personalidad.py` contiene el perfil original de Parker: gustos,
disgustos, sueños, manías, miedos, humor, muletillas y «qué hace cuando nadie
mira». No es un prompt suelto: es una ficha de datos que se convierte en texto.

La ficha **rota entre conversaciones**: cada 45 minutos de silencio (o al
arrancar tras un rato apagado) se enseña un gusto y un sueño distintos. Dentro
de una conversación no cambia, para no romper el prefijo cacheable.

### 7.2 Ánimo y vínculo

- **Ánimo**: tres números de 0 a 1 (`energia`, `curiosidad`, `carino`) en
  `parker.estado.json`. Sube al hablar, baja con el silencio; el `latido()` lo
  mueve sin conversación.
- **Vínculo**: 0-100 %, calculado, no guardado. Hasta 50 puntos por días (10
  días) y 50 por charlas (50 charlas). Sirve para que el primer día no finga
  conocerte de siempre. En el prompt solo va la **pauta de trato**, no el
  número, para que no lo recite.

### 7.3 Iniciativa con aprendizaje (bandit)

Cada 15 minutos de silencio, Parker puede tomar la iniciativa. Elige un
«brazo»:

| Brazo | Qué hace |
|---|---|
| `contar` | cuenta algo concreto de su ficha |
| `preguntar` | pregunta por algo pequeño de tu día |
| `proponer` | propone algo sencillo que hacer juntos |
| `eco` | menciona algo que le contaste antes |
| `callar` | no dice nada; solo un gesto de la cara |

Aprende con recompensas: +1 si respondes en menos de 120 s, 0 si respondes
tarde, −0,3 si no respondes en 30 min y −1 si te quejas («cállate», «ahora
no»). Así ajusta **cuándo** y **de qué** habla. La frase concreta sale de una
semilla de la ficha, no de una improvisación del LLM; si no hay semilla, se
calla.

---

## 8. La cara

- Escena vectorial de **400×400** con PySide6 (`QGraphicsScene`), sin vídeo.
- Se renderiza a **240×240 RGB16** y se envía por SPI a **24 MHz**, a **15 fps**
  (el techo teórico son ~26 fps; la medida real es **16,4 fps**, y a 25 fps la
  cola crecía).
- La pantalla va girada **90°** en la carcasa; se rota al dibujar cada
  fotograma.
- Pines declarados por nombre en `config.yaml`: `GPIO1_B0` (DC) y `GPIO4_B3`
  (RST). Recablear no exige tocar código.

### 8.1 Los 12 principios

`cara_parker.py` implementa los 12 principios de animación de Disney y los
documenta en el diccionario `PRINCIPIOS`:

- squash & stretch (respiración, estirón al despertar);
- anticipación (se hunde antes de estirarse);
- puesta en escena, acción directa, acción secundaria;
- continuidad y superposición (muelle de segundo orden: el dibujo persigue la
  pose con retardo);
- entradas y salidas suaves, arcos, exageración, dibujo sólido, atractivo.

`tests/test_animacion.py` falla si desaparece un principio o el método que
cita.

### 8.2 Vida en reposo

El **Alive Motion Engine** (tick de 33 ms) superpone flotación, microinclinación
y respiración. Un **director de gestos** lanza uno cada 4-13 s de una familia
que cambia con el silencio:

- `despierto` (< 1,5 min): miradas, cejas;
- `solo` (< 8 min): curiosear, mirar arriba;
- `aburrido` (más): bostezos y cabezadas.

No gesticula mientras habla (manda el lip-sync) ni dormido. «Parker, modo demo»
muestra la intro, las 8 expresiones y los 11 gestos una vez; «para la demo» lo
corta.

---

## 9. Lo que Parker hace sin LLM (chuleta de órdenes)

Esta tabla es la respuesta rápida a «¿esto lo piensa o lo ejecuta?». **Todo lo
de aquí se resuelve con código, en milisegundos, y no gasta tokens.**

### 9.1 Día y estado

| Le dices | Qué hace |
|---|---|
| «buenas noches», «a dormir» | se duerme; no contesta charla; la cara cierra los ojos |
| «buenos días», «despiértate» | despierta y dice el parte del día si hay algo |
| «cállate diez minutos» | silencio temporal; vuelve solo y lo avisa |
| «cállate» | 10 minutos por defecto |
| «no hables más» | silencio hasta que se lo levantes o reinicies |
| «Parker, apágate» | despedida, animación y `systemctl poweroff` |
| «Parker, reiníciate» | sale con código 75; el lanzador lo vuelve a levantar |
| «borra tu memoria» | pide confirmación; a la segunda borra Chroma+FTS/hechos/prosodia/historial |

### 9.2 Agenda, apuntes y tiempo

| Le dices | Qué hace |
|---|---|
| «pon una alarma a las 7:30» | alarma real, campana + frase a esa hora |
| «avísame en 10 minutos la lavadora» | temporizador |
| «apunta que el viernes a las 5 tengo al dentista» | cita con fecha/hora |
| «¿qué tengo mañana?», «¿qué alarmas tengo?» | lee la agenda |
| «borra la cita del dentista» | borra por texto |
| «apunta que compre leche» | nota sin hora |
| «apunta un litro de agua» | suma al contador de agua de hoy |
| «hoy he bebido dos litros de agua» | fija el total de hoy |
| «¿cuánta agua llevo hoy?» | dice el contador |
| «¿qué tiempo hace?», «¿va a llover mañana?» | Open-Meteo, cifras reales |
| «estamos en Madrid» | cambia la ciudad y la guarda |

### 9.3 Modos y sistema

| Le dices | Qué hace |
|---|---|
| «modo local» / «modo online» | cambia cerebro, oído y voz a la vez y lo guarda |
| «¿en qué modo estás?» | dice el modo real y las tres piezas |
| «ponte en local» / «vuelve a la nube» | cambia solo el cerebro; avisa si el modo queda mixto |
| «voz local» / «voz de internet» | cambia solo la voz |
| «oído local» / «oído en la nube» | cambia solo el STT |
| «comprueba internet» | mide la red de verdad; si no hay, baja todo a local |
| «parla català» / «torna al castellà» | cambia voz, oído y prompt |
| «Parker, configura el wifi» | levanta el AP `Parker-Setup` y la página 10.42.0.1:8080 |
| «Parker, prueba» | pasa la batería de tests y dice el resumen |
| «Parker, prueba rápida» | solo los 6 tests de órdenes/modo (~45 s) |
| «sube/baja el volumen», «volumen al 40 %» | cambia la ganancia real |
| «silencia» / «quita el silencio» | mute / vuelve |
| «silba» | silbido real por el altavoz |

### 9.4 Lo que ya no existe

La música se retiró en la **v6.18.0**. «Pon música» se contesta sin LLM: «Ya no
pongo música: esa función se retiró.» No hay módulo, hilo, cola ni búsqueda.
`docs/Otro/dia.md` conserva la sección histórica; el código actual no la tiene.

---

## 10. Autonomía y agenda

### 10.1 Hilos que corren siempre

| Hilo | Cada cuánto | Qué hace |
|---|---|---|
| Escucha | continuo | VAD, grabación, STT y turno |
| Orador | por frase | sintetiza texto → audio |
| Reproductor | por frase | reproduce audio y mueve la boca |
| Autonomía | 30 s (despierta cada 30 s; el intervalo configurado es 300) | parte del día, ánimo, temperatura, avisos, iniciativa |
| Agenda | 1 s | busca avisos vencidos y los hace sonar |

La autonomía comprueba la temperatura cada 60 s, lee los sensores y trips
reales del kernel y avisa al superar `temperatura.aviso_c` (70 °C por defecto).
No cambia hilos ni frecuencias por una lectura puntual.

### 10.2 El parte del día

A las **08:30** (`rutinas.hora_parte`), una vez al día, Parker lee la agenda:
citas del día y alarmas que aún no han sonado. Los temporizadores no entran:
son de la sesión. No lo inventa el modelo: es la agenda leída en voz alta. Si
no hay nada y `parte_si_vacio: false`, no dice nada.

### 10.3 La agenda

- Se guarda en `parker.agenda.json` con escritura atómica (`.tmp` + rename).
- Avisos vencidos hace más de **12 h** se descartan sin sonar (para que un
  temporizador de ayer no suene al encender).
- Al sonar: espera a que Parker no esté hablando (máx. 5 s), pone cara de
  sorpresa y suena la campana con un mínimo de 0,35 aunque la voz esté baja o
  silenciada (un aviso pedido a propósito tiene que oírse). La frase hablada
  sigue el volumen normal y el silencio.
- Las órdenes de agenda se registran en el historial del cerebro
  (`registrar_suceso`) para que el modelo sepa que existen y no diga que él no
  pone alarmas.

---

## 11. Arranque, hilos y estado

### 11.1 Del enchufe a «te escucho»

1. Arranca Linux y el servicio **Ollama**.
2. **cron** ejecuta `@reboot /home/orangepi/parker/tools/arrancar.sh`.
3. `arrancar.sh` rota el log si pasa de 2 MB, espera a Ollama hasta 60 s, sube
   la ganancia del micro USB, toma un `flock` para evitar dos instancias y
   lanza `parker.py` con `QT_QPA_PLATFORM=offscreen`.
4. `main()` toma un segundo candado (`~/.parker.runtime.lock`), crea la ventana
   y construye `Parker` en un hilo aparte para no congelar la cara.
5. `Parker.__init__` carga config, memoria, hechos, escucha, personalidad,
   cerebro, prosodia, voz, modo, acciones, agenda, rutinas, apuntes y tiempo.
6. Arranca los hilos de voz y el de escucha **antes** de cargar el modelo: oír
   no depende del LLM. Si `llama.precalentar` está activo, el modelo se carga
   después, en segundo plano; ahora está en `false` para no gastar 1,8 GB y
   55 s de CPU cuando la nube funciona.
7. La cara hace la intro (~4,5 s) y se queda escuchando. No hay saludo
   prefabricado: la primera respuesta es contextual.

### 11.2 Candados

- `arrancar.sh` usa `flock` sobre `~/.parker.lock`.
- `parker.py` usa `flock` sobre `~/.parker.runtime.lock`.

Dos instancias se pelearían por el SPI y el micrófono; la segunda no arranca.

### 11.3 Archivos de estado (todos locales)

| Archivo | Qué guarda |
|---|---|
| `parker.db/` | ChromaDB: recuerdos vectoriales |
| `parker_fts.sqlite` | índice léxico FTS5 de los recuerdos |
| `parker.hechos.db` | datos exactos de la persona (SQLite) |
| `parker.prosodia.db` | RMS/F0 por turno (SQLite) |
| `parker.estado.json` | ánimo, nombre, rotación, charlas y bandits (el vínculo se calcula) |
| `parker.agenda.json` | alarmas, temporizadores y citas |
| `parker.apuntes.json` | notas y contadores |
| `parker.tiempo.json` | ciudad y coordenadas |
| `parker.volumen.json` | volumen de la voz |
| `parker.modo.json` | modo completo (`online`/`local`) |
| `parker.cerebro.json` | modo del cerebro (`auto`/`nube`/`local`) |
| `parker.pruebas.txt` | informe del último «Parker, prueba» |
| `~/parker.log` | log de arranque, latencias y errores |

### 11.4 Versión y huella

`modulos/version.py` es la única fuente de verdad de qué código corre. Al
arrancar se imprime:

```
[Parker] v6.18.0-sin-musica · compilado 2026-11-30 20:51 · código e1ec2784 · /home/orangepi/parker
```

La huella es un SHA-256 de 8 caracteres sobre `parker.py`, `config.yaml` y los
módulos que cambian el comportamiento. Si la huella del PC y la de la placa
coinciden, es **exactamente** el mismo código.

---

## 12. Fallos conocidos y defensas (para preguntas difíciles)

| Síntoma | Causa | Defensa en el código |
|---|---|---|
| Parker se contesta a sí mismo | micro pegado al altavoz | filtro de eco de voz (similitud 0,72, 12 s) + enfriamiento de 0,6 s |
| Contesta a la tele | Whisper alucina con ruido | filtro de alucinaciones, repeticiones y métricas de calidad |
| Se queda sordo | índice de ALSA cambiado o USB a medio conectar | micro por nombre + vigilante de silencio absoluto (90 s) |
| Dos instancias | se lanzó a mano | `flock` en el lanzador y en `parker.py` |
| Se queda en «pensando» | excepción en el cerebro | `ocupado` se suelta siempre al final del turno (try/except + línea común); cara vuelve a neutral |
| Repite la misma frase | wifi malo, respuesta idéntica | anti-repetición de las últimas 8 frases |
| Se queda mudo tras «para» | el audio sintetizado seguía sonando | `preparar_turno()` limpia el corte al empezar |
| La cara se congela | cola SPI o hilo Qt bloqueado | 15 fps, aviso de latido > 1,5 s, render offscreen |
| Config rota | YAML mal indentado | se avisa en el log y se usan valores por defecto |
| El modelo se retira | el proveedor cambia | `/models` al arrancar (si `precalentar` está activo) + alternativas |
| No hay internet | wifi caído | modo local completo + Parker-Setup + vuelta automática |

---

## 13. Mapa de archivos

| Archivo | Responsabilidad | Entradas clave |
|---|---|---|
| `parker.py` | Orquestación: ventana, hilos, escucha, enrutado, autonomía, apagado | `Parker`, `ParkerWindow`, `_bucle_escucha_continua`, `_responder_sin_llm`, `main` |
| `config.yaml` | Todos los ajustes | secciones `online`, `llama`, `escucha`, `voz`, `memoria`, `personalidad`, `autonomia`, `pantalla`… |
| `modulos/cerebro.py` | Prompt, nube/local, streaming, limpieza | `hablar_stream`, `pensar`, `respuesta_directa`, `cambiar_modo` |
| `modulos/escucha.py` | STT nube/local | `transcribir`, `cambiar_motor`, `cambiar_idioma` |
| `modulos/vad.py` | VAD Silero + AGC | `VADSilero.procesar` |
| `modulos/filtro_stt.py` | Descarta ruido/alucinaciones | `es_transcripcion_dudosa` |
| `modulos/barge_in.py` | Detecta «para» y eco | `parece_orden_de_parada`, `es_eco_de_lo_hablado` |
| `modulos/voz.py` | Edge/Piper, síntesis y reproducción | `sintetizar`, `reproducir`, `detener` |
| `modulos/memoria.py` | Chroma + FTS5 | `guardar_recuerdo`, `recuperar_recuerdos` |
| `modulos/hechos.py` | Datos exactos en SQLite | `actualizar_desde_texto`, `bloque_prompt` |
| `modulos/prosodia.py` | RMS/F0 y tendencia | `registrar`, `tendencia` |
| `modulos/personalidad.py` | Ficha, ánimo, vínculo, bandit | `identidad`, `contexto_volatil`, `elegir_iniciativa` |
| `modulos/acciones.py` | Órdenes sin LLM | `procesar`, `interpretar_orden_*` |
| `modulos/agenda.py` | Alarmas/temporizadores/citas | `procesar`, `vencidos`, `frase_aviso` |
| `modulos/rutinas.py` | Dormir/despertar/callar/parte | `procesar`, `parte_del_dia` |
| `modulos/apuntes.py` | Notas y contadores | `procesar`, `parece_contador` |
| `modulos/tiempo.py` | Open-Meteo y ciudad | `procesar`, `respuesta_clima` |
| `modulos/sonidos.py` | Silbido, campana, chime | `silbar`, `despertador`, `micro_listo` |
| `modulos/cara_parker.py` | Cara, gestos, lip-sync, 12 principios | `FaceController` |
| `modulos/display_spidev.py` | Driver SPI GC9A01 | `GC9A01Display.attach_scene` |
| `modulos/wifi_setup.py` | AP y página de configuración | `ejecutar`, `levantar_ap` |
| `modulos/pruebas.py` | Batería de tests por voz | `ejecutar`, `guardar_informe` |
| `modulos/version.py` | Versión y huella | `etiqueta`, `huella`, `linea_arranque` |
| `tools/arrancar.sh` | Arranque autónomo | cron `@reboot` |
| `tools/medir_latencia.py` | Mide STT/TTFB/TTS sin micro | 5 turnos |
| `tools/eval_cerebro.py` | Banco de latencia y contextos | `--local`, `--solo-contextos` |
| `tools/bench_online.py` | Compara modelos de nube | usa `.env` |
| `tools/recuerdos.py` | Ver/borrar recuerdos vectoriales | `--borrar` |
| `tools/probar_agenda.py` | Prueba real de la campana | micrófono |
| `tools/probar_dia.py` | Prueba real de rutinas/apuntes/tiempo | placa |

---

## 14. Tests y herramientas

Hay **34 ficheros** `tests/test_*.py`. No usan pytest: cada uno es un script
que se ejecuta con Python y devuelve código 0 si pasa.

- Con Parker en marcha, `Parker, prueba` salta los 4 que usan audio
  (`test_microfono`, `test_barge_in`, `test_voz_edge`, `test_escucha`) y pasa
  el resto. Cada uno tiene 120 s de timeout.
- `Parker, prueba rápida` pasa solo 6: acciones, modo completo, pruebas,
  cerebro doble, lipsync y config (~45 s).
- El informe queda en `parker.pruebas.txt` y el resumen se dice en voz alta.

Comandos útiles:

```bash
# En el PC o en la placa
QT_QPA_PLATFORM=offscreen python tests/test_pipeline.py
QT_QPA_PLATFORM=offscreen python tests/test_personalidad.py
QT_QPA_PLATFORM=offscreen python tests/test_cerebro_doble.py
QT_QPA_PLATFORM=offscreen python tools/medir_latencia.py
python tools/eval_cerebro.py --solo-latencia --turnos 6
python tools/eval_cerebro.py --solo-latencia --turnos 6 --local
python tools/recuerdos.py
```

---

## 15. Cómo explicarlo en un minuto

> «Parker es un compañero de escritorio con forma de cara en una pantalla
> redonda. Corre en una Orange Pi 5 Pro. Tiene seis piezas: oído, cerebro, voz,
> memoria, cara y autonomía. Cuando le hablas, un VAD detecta la voz y Whisper
> la transcribe. Antes de llamar a ningún modelo, un enrutador prueba si es una
> orden que ya sabe hacer —volumen, agenda, apuntes, tiempo, rutinas, modos,
> wifi— y la ejecuta en milisegundos. Solo si es conversación abierta llama al
> cerebro: por defecto redacta en la nube para responder en ~1 s, y si no hay
> internet el mismo turno lo contesta un modelo local. La respuesta llega en
> streaming, se corta en frases completas y se sintetiza con Edge o Piper
> mientras suena la anterior. La cara se mueve con el audio real. Mientras no
> le hablas, la agenda vigila alarmas cada segundo y la autonomía decide cada
> 15 minutos si decir algo, aprendiendo de si le contestas. La memoria guarda
> recuerdos en Chroma, datos exactos en SQLite y una señal débil de prosodia.
> En modo local completo todo se queda en la placa; en online, al cerebro solo
> va texto y la voz Edge manda el texto de la respuesta a Microsoft.»

---

## 16. Preguntas que te pueden hacer (y respuesta corta)

**¿Es ChatGPT?**
No. Es un sistema propio con piezas locales. Opcionalmente usa un LLM de nube
(Groq) solo para redactar la frase; el resto —oído, voz, memoria, cara,
agenda— es local.

**¿Qué se manda a internet?**
Con el cerebro en nube, texto: identidad, ánimo, 3 recuerdos recortados, los
últimos turnos y tu frase. Con el oído en nube, además el audio del turno. Con
la voz Edge, el texto de la respuesta va a Microsoft. En modo local completo
(Whisper local + Piper) no sale nada.

**¿Cuánto tarda?**
En modo online, ~1,6 s de punta a punta hasta que empieza a sonar (STT 0,68 s
+ primer token ~0,7 s + arranque de voz). En local, el turno completo ronda
5,5 s (TTFB ~3 s, 13,4 tok/s).

**¿Cómo sabe mi nombre?**
Lo aprende de «me llamo X» o «mi nombre es X» con una regex, lo guarda en
`parker.estado.json` y lo contesta sin LLM. Si no lo sabe, pregunta una vez y
usa «humano».

**¿Cómo recuerda?**
Guarda en Chroma los mensajes que merecen la pena, con embeddings
multilingües; recupera 3 por similitud + FTS5. Los datos exactos van a una
tabla SQLite que siempre está en el prompt.

**¿Por qué a veces dice «me he liado»?**
Porque hay un filtro que detecta invenciones y respuestas repetidas. Si todo
lo generado era falso, prefiere reconocerlo antes que decirlo.

**¿Se le puede interrumpir?**
Sí: mientras habla, un monitor escucha «Parker, para» o «cállate» y corta la
síntesis y la reproducción. Si el micro no admite dúplex, se desactiva solo.

**¿Qué pasa si no hay internet?**
El modo completo baja a local: cerebro Ollama, Whisper local y Piper. Si el
cambio fue por la red, al volver se recupera solo. Si lo pediste tú, se queda
en local.

**¿Cómo pone una alarma?**
Con regex sobre la frase, la guarda en JSON y un hilo la revisa cada segundo.
Suena una campana real y dice la frase. No pasa por el LLM.

**¿Cómo apaga la placa?**
«Parker, apágate»: se despide, hace la animación y ejecuta
`systemctl poweroff` (con `loginctl` y `shutdown` como alternativas). Si no
tiene permiso, avisa y sigue vivo.

**¿Cómo se configura el wifi sin SSH?**
Si no hay red al arrancar, levanta el AP `Parker-Setup`
(`http://10.42.0.1:8080`), se elige la red desde el móvil y se conecta. Hay un
botón de cancelar y un modo de rescate independiente.

**¿Por qué no usa la NPU?**
Se evaluó RKLLM, pero su benchmark no es comparable con nuestro prompt ni
garantiza mejor TTFT o español. Ollama en CPU es el baseline medido y estable.
La NPU queda como experimento aislado, no como reemplazo.

**¿Cuántos tests tiene?**
34 ficheros. «Parker, prueba» pasa 30 (salta los 4 de audio) y «prueba rápida»
pasa 6. El informe queda en `parker.pruebas.txt`.

**¿Cómo se mide la latencia?**
El log imprime `[Latencia] STT`, `Primer token`, `Fin de frase lista para
hablar` y `Turno completo`. `tools/medir_latencia.py` y
`tools/eval_cerebro.py` lo reproducen sin micrófono.

**¿Qué no hace?**
No tiene cuerpo, no anda, no toca, no huele; no pone música (retirada en
v6.18.0); no reescribe su propio `config.yaml` ni su código; no es un
diagnóstico médico; no sustituye a un asistente de productividad.

**¿Cómo se actualiza?**
Se copian `parker.py`, `config.yaml` y `modulos/*.py` a la placa, se mata el
PID real y `arrancar.sh` lo relanza. La huella de versión confirma que el PC y
la placa tienen el mismo código.

**¿Por qué la cara no es un vídeo?**
Porque es una escena vectorial: se puede animar, exagerar y adaptar sin pesos
ni frames, y se envía a la pantalla SPI a 15 fps. Los 12 principios están en
el código y los tests vigilan que no desaparezcan.

**¿Qué es el bandit?**
Un aprendizaje simple de qué iniciativa funciona: contar, preguntar, proponer,
eco o callar. Suma puntos si contestas y resta si te quejas o le ignoras.

**¿Qué es la prosodia?**
Una señal débil de ánimo: mide RMS y F0 de tu voz y compara con tu propia
línea base. Solo sirve para preguntar por el bienestar si suenas más bajo; no
diagnostica ni cambia las respuestas.

**¿Qué pasa si hay dos Parker?**
No arranca el segundo: hay un `flock` en `arrancar.sh` y otro en `parker.py`.
Así no se pelean por el SPI ni por el micrófono.

---

## 17. Límites y cosas que conviene decir con honestidad

- **No es un modelo entrenado desde cero**: es un sistema que combina modelos
  existentes (Whisper, Qwen, Piper/Edge, MiniLM) con lógica propia.
- **La nube es opcional pero importante** para la latencia: sin ella, el modo
  local es correcto pero más lento (turno ~5,5 s).
- **No hay wake word**: Parker escucha siempre, con VAD. No distingue tu voz de
  otra persona.
- **No hay multiusuario**: el nombre, los recuerdos y el vínculo son de una
  persona.
- **La NPU no está integrada**: se usa la CPU. RKLLM está evaluado, no
  adoptado.
- **La memoria no es infinita ni perfecta**: recupera 3 recuerdos por turno;
  puede fallar y hay filtros para que no invente.
- **La música se retiró**: no hay reproducción, búsqueda ni «duck».
- **El modo local no es 100 % privado si el oído está en nube o la voz en
  Edge**: el audio o el texto salen para el servicio. Para privacidad total,
  modo local completo (Whisper local + Piper).

---

## 18. Frases para demostrarlo

```text
«Parker, ¿qué hora es?»              → respuesta directa, sin LLM
«Parker, pon una alarma a las 7:30»  → agenda, sin LLM
«Parker, apunta un litro de agua»    → contador, sin LLM
«Parker, ¿qué tiempo hace?»          → Open-Meteo, sin LLM
«Parker, modo local»                 → cerebro+oído+voz locales
«Parker, ¿en qué modo estás?»        → estado real de las tres piezas
«Parker, prueba rápida»              → 6 tests y resumen hablado
«Parker, cállate diez minutos»       → silencio temporal
«Parker, apágate»                    → despedida y apagado limpio
```

Para ver lo que está pasando por dentro:

```bash
ssh orangepi@192.168.1.130
tail -f ~/parker.log
# [Latencia] STT: 0.68s (nube)
# [Latencia] Primer token del cerebro: 0.67s
# [Latencia] Fin de frase lista para hablar: 1.20s
# [Cerebro] Motor del turno: nube (qwen/qwen3.8-27b)
```

---

## 19. Para seguir tirando del hilo

| Quiero entender… | Documento |
|---|---|
| Latencia, modelos y por qué se eligió cada uno | [rendimiento.md](rendimiento.md) |
| El cerebro doble y los modos | [cerebro_doble.md](cerebro_doble.md) |
| Alarmas, temporizadores y citas | [agenda.md](agenda.md) |
| Rutinas, apuntes, tiempo y apagado | [dia.md](dia.md) |
| Hardware, SPI/GPIO y pantalla | [placa.md](placa.md) |
| Arranque, cron y actualización | [inicio.md](inicio.md) |
| Glosario de siglas | [conceptos.md](conceptos.md) |
| Historia y evolución | [historia.md](historia.md) |
| Qué se investigó y qué se descartó | [investigacion_oct2026.md](investigacion_oct2026.md) |
| **Hoja de repaso de una página para la presentación** | [hoja_repaso_presentacion.html](hoja_repaso_presentacion.html) |

---

*Esta guía describe el código de la v6.18.0-sin-musica. Si cambias una pieza,
actualiza también la tabla de módulos y la chuleta de órdenes: son las dos
partes que más se usan para explicar el sistema.*
