# Carcasa: cerrar el conjunto sin cables sueltos

> **Qué es esta nota.** El diseño de la caja que convierte «una Orange Pi con
> una pantalla y tres cables» en **un objeto que se puede coger, mover y dejar
> encima de una mesa**. Va en la documentación personal porque el TREC ya cierra
> su montaje en [[TREC/14 Annex. Muntatge i esquemes electrònics]] y allí la caja
> se declara, con honestidad, «prototip funcional, no un producte».
>
> **Objetivo concreto:** que **solo salga un cable de la caja** (el USB-C de
> alimentación) y que ese cable **se enchufe a un conector**, no que pase por un
> agujero. Micrófono, pantalla, altavoces y adaptador de audio van dentro.
>
> **Estado:** hay modelo paramétrico y STL de las cinco piezas
> (`hardware/carcasa/`), verificados como mallas cerradas. **No se ha impreso
> nada** y las cotas de las piezas compradas están estimadas a partir de una
> foto: hay que medirlas antes de imprimir.

---

## 1. Qué problema resuelve (y qué no)

Hoy el conjunto es funcional pero viaja mal: ocho Dupont de 20 cm entre la
pantalla y el header, un adaptador USB-audio colgando del puerto, dos cajas de
altavoz sueltas y una fuente USB-C que se engancha en cualquier sitio. Eso
produce cuatro fallos reales, no estéticos:

| Fallo | Consecuencia | Lo arregla |
|---|---|---|
| Un Dupont se afloja al mover la caja | Pantalla en blanco o negra; se diagnostica como «init» y era el cable | Sujeción mecánica + alivio de tracción |
| Micrófono y altavoces se recolocan cada vez | Cambia el eco y el umbral del VAD; vuelve el «turno fantasma» | Posiciones fijas, separadas y documentadas |
| El adaptador de audio cuelga del USB | Palanca en el puerto y en la soldadura de los jack | Bandeja propia y latiguillo corto |
| Polvo y roces en la pantalla | Rayas en el plástico y brillo sucio | Marco con labio y junta de espuma |

Lo que **no** resuelve: el eco del altavoz en el propio micrófono (eso es AEC,
sigue pendiente en [jarvis.md](jarvis.md)), ni la temperatura dentro de la caja,
ni la calidad de los materiales. La caja no mejora el audio: como mucho, **deja
de empeorarlo** todos los días.

---

## 2. Inventario: lo que va dentro de verdad

La primera versión de esta nota suponía una placa desnuda y un altavoz suelto.
Lo que hay montado es otra cosa, y la caja se diseñó de nuevo a partir de la
foto del conjunto:

| Pieza | Qué es | Cota usada en el modelo | Estado |
|---|---|---|---|
| Caja del Orange Pi 5 Pro | PCB + disipador + ventilador en una envolvente negra, con ranuras de aire a los lados | **98 × 70 × 45 mm** | Estimada de la foto |
| Ventilador de esa caja | Rejilla redonda en la cara frontal | **Ø44 mm** | Estimada (es un 40 mm) |
| Altavoces | **Dos** cajas cerradas, con dos drivers cada una | **42 × 84 × 26 mm** cada una | Estimada |
| Agujeros de las cajas de altavoz | Cuatro por caja, en las esquinas | 34 × 74 mm entre centros | Estimada |
| Adaptador USB-audio | Cuerpo negro «USB TO AUDIO», USB-A + dos jack 3,5 | **66 × 25 × 15 mm** | Estimada |
| Módulo GC9A01 1,28" | Pantalla redonda, 8 pines | PCB **38,03 × 45,80 mm**; área activa **Ø32,40** | LCDWiki (MSP1281) |
| Micrófono | Cápsula en tubo negro fino | **Ø8 mm** de cuerpo | Estimada (la del tubo) |
| Tornillería de la caja del Pi | Se abre con cuatro tornillos; los puertos están en el borde inferior | — | Confirmado en la foto |

> **Aviso de cota.** Las medidas «estimadas» salen de comparar la foto con el
> tamaño conocido del módulo de pantalla; pueden fallar 3-5 mm. La caja está
> parametrizada para corregirlas sin redibujar (§8), pero **imprimir antes de
> medir es tirar filamento**.

---

## 3. Restricciones que mandan en el diseño

| Restricción | Número | Por qué |
|---|---|---|
| Temperatura | Aviso de Parker a **70 °C**; trips del kernel 75/85/115 °C | La caja no puede ahogar el ventilador que ya tiene el Pi |
| Aire del ventilador | **8 mm** de separación a la tapa y **Ø44** alineado | Si se tapa la rejilla, el ventilador trabaja contra plástico y el SoC sube |
| Ranuras de la caja del Pi | **Ningún** agujero suyo tapado; 10 mm a los laterales | Es la única salida de aire caliente del conjunto |
| Puertos | Libres de plástico en un radio de 50 mm | USB, HDMI y Ethernet se usan para servicio |
| WiFi/BT | Antena **sin metal pegado**; ≥ 10 mm | Una tapa metálica mata el RSSI |
| Acústica | Micro **≥ 100 mm** del altavoz más cercano | Es el único margen barato contra el eco |
| Pantalla | Labio de **1,5-2 mm** sobre el cristal, junta de 1 mm | Sujeta sin collar y sin rayar |
| Servicio | Abrir y cerrar con **4 tornillos**, sin desconectar nada | La SD se cambia y la fuente se enchufa a diario |
| Impresión | Sin soportes; piezas ≤ **220 × 220 mm** | Cama típica |
| Peso | ≤ **1 kg** montada (la caja impresa, 449-557 g) | Que se pueda levantar con una mano |

---

## 4. Forma elegida: monolito vertical, pantalla arriba y aire por detrás

| Opción | A favor | En contra | Veredicto |
|---|---|---|---|
| Caja de proyecto comprada + espuma | 20-25 €, una tarde | Sigue habiendo cables fuera; no sujeta la pantalla | Solo como paso 0 |
| Marco abierto (solo pantalla y placa) | 4 h de impresión | Los cables siguen a la vista; no protege | No |
| **Monolito vertical cerrado** | Un cable fuera, posiciones fijas, se transporta | Más plástico y la térmica hay que vigilarla | **Elegido** |
| Envolver la caja del Pi con una tapa | Aprovecha el ventilador | Tapa la rejilla del ventilador y las ranuras | No |

**Caja exterior: 124 × 190 × 84 mm** (ancho × alto × fondo), esquinas R10,
pared de 2,2 mm y frente de 4 mm. **Cinco piezas:**

| Pieza | Qué es | Fondo |
|---|---|---|
| `cuerpo` | Frente, laterales y suelo en una pieza; abierta por detrás | 79 mm |
| `tapa` | Panel de cierre con la jaula del Pi, la bandeja del audio y el conector USB-C | 5 mm + 29 de resaltes |
| `marco` | Retenedor del módulo de pantalla | 3 mm |
| `peine` | Separador de los ocho Dupont | 10 mm |
| `cuna` | Cuña opcional de 10° (maciza, 100 g) | 14 mm |

```
        FRENTE (124 × 190)                    CORTE (lado, 84 mm)
   ┌──────────────────────────┐        ┌──────────────────────────┐
   │            ○ micro       │        │ tapa·Pi·ventilador    ┐  │
   │      ╭────────────╮      │        │   ┌──────────────┐    │  │
   │      │  Ø34       │      │        │   │ caja del Pi  │ 8  │  │
   │      │ pantalla   │      │        │   │ 98×70×45     │ mm │  │
   │      ╰────────────╯      │        │   └──────────────┘    ┘  │
   │                          │        │      12 mm a los Dupont  │
   │   ▓▓▓▓        ▓▓▓▓       │        │  altavoz     bandeja     │
   │   ▓▓▓▓        ▓▓▓▓       │        │  42×84×26    del audio   │
   │   altavoz     altavoz    │        │  (2 cajas)   (adaptador) │
   └──────────────────────────┘        └──────────────────────────┘
      ancho 124, alto 190                 fondo 84
```

Reparto interno, de arriba abajo:

1. **Micro** (arriba, centrado): tubo de Ø14 × 14 mm con agujero de Ø8,4. Queda
   a 105 mm del driver más alto y en la cara opuesta a los altavoces.
2. **Pantalla** (arriba): ventana de Ø34,4 con bisel de 45°, contra el frente de
   4 mm; el módulo se aprieta desde atrás con el `marco` y dos M3. Quedan
   12,8 mm libres detrás para los ocho Dupont.
3. **Caja del Pi** (arriba, al fondo): se encaja entre dos guías laterales y dos
   topes, apoyada en cuatro postes de 8 mm. **No se atornilla**: así se saca sin
   desmontar el ventilador. La rejilla de la tapa queda alineada con la suya.
4. **Zócalo de servicio** (abajo, detrás de los altavoces): 100 mm de alto y
   todo el fondo. Ahí caben el adaptador de audio tumbado en su bandeja, el
   latiguillo del USB-C y un pincho USB de 50 mm sin abrir la caja.
5. **Altavoces** (abajo, en el frente): dos cajas independientes, cada una
   atornillada por sus cuatro esquinas a postes de 5 mm. La separación de 5 mm
   es la que deja respirar la rejilla; se rellena con junta de EVA.
6. **Peine**: pegado con cinta de doble cara a un lateral del zócalo, separa los
   ocho Dupont a 2,54 mm.

---

## 5. Gestión de cables: el corazón del asunto

El objetivo no es «esconder» los cables, es que **no puedan moverse ni tirar de
los conectores**. Cinco reglas:

1. **Un solo cable sale de la caja.** Y sale de un **conector USB-C de panel
   hembra-macho** atornillado en la tapa (brida de 25 × 14 mm, dos M2 a 20 mm),
   con un latiguillo de 20 cm hasta el puerto del Pi. Así se enchufa la fuente
   sin abrir nada y sin que el cable roce el plástico.
2. **El adaptador de audio no cuelga.** Va tumbado en una bandeja de dos aletas
   contra la tapa, con 15 cm de alargador USB-A macho-hembra hasta el Pi. El
   conector deja de hacer de soporte.
3. **Lazo de servicio.** Cada cable deja 40 mm de holgura dentro. La tapa se
   abre con cuatro M3 y se lleva consigo el Pi y el adaptador; solo hay que
   soltar el latiguillo USB-C si se separa del todo.
4. **Separación por familias.** Alimentación por el lateral izquierdo; audio por
   el derecho; los Dupont de SPI, cortos y en su peine.
5. **Etiquetas.** Los ocho Dupont se numeran P1-P8 con funda termorretráctil.
   La leyenda del mapa de pines en relieve queda pendiente: el modelo no la
   incluye.

**Presupuesto de cable:** 8 Dupont + 1 USB-A de 15 cm + 1 latiguillo USB-C de
20 cm + 2 cables de altavoz. Todo cabe en el zócalo; si no cabe, sobra cable.

---

## 6. Aire y temperatura: la parte que puede arruinarlo

La caja no refrigera: **deja trabajar al ventilador que ya hay**. El error de la
primera versión era tapar la rejilla del ventilador con el panel trasero; ahora
el panel tiene una boca de Ø44 y la caja del Pi va separada 8 mm.

- **Entrada:** boca de Ø44 en la tapa, coaxial con el ventilador. El aire entra
  de la habitación, no del interior de la caja.
- **Salida del Pi:** las ranuras laterales de su propia caja, con 10,8 mm de
  cámara a cada lado. **No se tapa ninguna.**
- **Salida de la carcasa:** seis ranuras de 30 × 4 mm en cada lateral (z
  116-155) y seis de 30 × 4 mm en el techo, por encima de la caja del Pi.
- **Puertos libres:** la cara de puertos del Pi mira al zócalo, con 100 mm por
  delante; ningún plástico a menos de 50 mm.
- **Material: PETG** en `cuerpo` y `tapa`: el PLA a 60 °C se ablanda justo donde
  va el calor. `marco`, `peine` y `cuna` pueden ser PLA.
- **No cerrar la antena:** la zona trasera superior queda sin plástico grueso ni
  metal.
- **La tapa necesita 15 mm libres** contra la pared: es la entrada del aire.

Sin medir, la estimación es que dentro de la caja el SoC suba **+3 a +8 °C**
sobre la misma carga al aire, porque el ventilador ya mueve el aire del SoC y
solo cambia la temperatura del aire que aspira. Es una estimación, no un dato.

---

## 7. Acústica: dos cajas cerradas y el micro lejos

| Medida | Efecto |
|---|---|
| Micro arriba (z 177), altavoces abajo (z 8-92) → **105 mm** al driver más alto | Baja el nivel directo que entra al micro |
| Dos cajas de altavoz **independientes**, no una cámara común | Cada driver trabaja en su volumen; la carcasa no se excita entera |
| Altavoz hacia delante, micro hacia arriba y adelante | El lóbulo del altavoz no apunta al micro |
| Junta de EVA en los cuatro postes y en el marco | Menos vibración y menos ruido de plástico |
| Rejilla de Ø1,8 mm en cuatro grupos | Dispersa sin silbar |
| Espuma fina en el tubo del micro | Absorbe la reflexión interior |

Lo que **no** se puede prometer: con el altavoz a volumen 0,55 y el micro a
10 cm, sigue habiendo eco. La caja reduce el acoplamiento, no lo elimina. La
prueba de aceptación es la misma que ya existe: `tools/probar_musica_escucha.py`
mide cuánto se oye la canción en su propio micrófono y cuánto baja al hacer
«duck».

---

## 8. Cotas que hay que tomar antes de imprimir

Todas están en el bloque de parámetros de `parker_carcasa.scad`. Las que salen
de una foto, con calibre:

| Parámetro | Qué medir | Valor de partida |
|---|---|---|
| `pi_w` / `pi_h` / `pi_d` | Caja del Pi montada, sin cables | 98 × 70 × 45 mm |
| `pi_fan_d` | Diámetro de la rejilla del ventilador | 44 mm |
| `alt_w` / `alt_h` / `alt_d` | Una caja de altavoz | 42 × 84 × 26 mm |
| `alt_agx` / `alt_agz` | Agujeros de esa caja al centro | 17 / 37 mm |
| `alt_dz` | Separación de los dos drivers al centro | 22 mm |
| `adap_w` / `adap_l` / `adap_t` | Cuerpo del adaptador USB-audio | 25 × 66 × 15 mm |
| `mic_d` | Diámetro del cuerpo del micro | 8 mm |
| `usbc_paso` | Agujeros de la brida del conector de panel | 20 mm |

Si la caja del Pi es más alta que 70 mm, se cambia `pi_h` y `H` sube sola; si es
más fonda, `pi_d` y `D`. Nada de esto obliga a redibujar.

---

## 9. Pruebas de aceptación (antes de pintar nada)

| Prueba | Cómo | Criterio |
|---|---|---|
| Temperatura en reposo | 30 min con la tapa puesta; `cat /sys/class/thermal/thermal_zone*/temp` | ≤ 50 °C |
| Temperatura en carga | Un turno local largo + cara a 15 fps, 15 min | ≤ 70 °C, sin throttling |
| Aire | Papel de seda delante de la boca Ø44 y de las ranuras del techo | El papel se mueve en las dos |
| WiFi | `iw dev wlan0 link` antes y después de cerrar | RSSI no cae más de 5 dBm |
| Eco | `tools/probar_musica_escucha.py` con la caja cerrada | RMS en el micro ≤ al de hoy |
| Sujeción | Voltear la caja y agitarla suave | Nada se mueve; la pantalla no parpadea |
| Tracción | Tirar del cable de alimentación con 2 kg | Aguanta el conector de panel, no el puerto del Pi |
| Servicio | Abrir, cambiar la SD y cerrar | ≤ 2 min, sin herramientas especiales |

La prueba de temperatura es la única que puede tumbar el diseño: si en carga
pasa de 70 °C, antes de tocar nada se agrandan las ranuras laterales y se sube
el Pi 5 mm más separado de la tapa.

---

## 10. Impresión, tornillería y coste

| Parámetro | Valor | Motivo |
|---|---|---|
| Material | PETG (`cuerpo`, `tapa`), PLA (`marco`, `peine`, `cuna`) | Temperatura y rigidez |
| Altura de capa | 0,2 mm | Equilibrio tiempo/acabado |
| Perímetros | 3 | Rigidez en los postes |
| Relleno | 20 % giroide | Peso y tiempo |
| Soportes | **Ninguno** | `cuerpo` con el frente en la cama, `tapa` con la cara exterior en la cama |
| Peso estimado | 449 g sin cuña, 557 g con cuña | 1,27 g/cm³ de PETG |
| Tiempo | 12-16 h en 3 plazas | Fin de semana |
| Coste | 15-20 € filamento + 8-10 € tornillería/insertos | Sin contar la impresora |

**Tornillería:**

| Uso | Medida | Cantidad |
|---|---|---|
| Insertos roscados en las esquinas del cuerpo | M3 × 5 × 4 mm | 4 |
| Cierre cuerpo-tapa | M3 × 16 | 4 |
| Marco de pantalla (piloto Ø2,5) | M3 × 10 | 2 |
| Altavoces a los postes (piloto Ø2,6) | M3 × 10 | 8 |
| Conector USB-C de panel | M2 × 10 | 2 |
| Patas | Goma Ø10 × 1,5 | 4 |

**Piezas que no se imprimen:** conector USB-C de panel hembra-macho con
latiguillo de 20 cm, alargador USB-A macho-hembra de 15 cm, brida de nylon,
junta de EVA de 1 mm, gota de silicona para el micro.

**Modelo:** `hardware/carcasa/parker_carcasa.scad`, paramétrico y con las cinco
piezas en un solo fichero. Los STL están en `hardware/carcasa/stl/` y se
regeneran con:

```bash
openscad -D 'parte="cuerpo"' -o stl/cuerpo.stl --export-format binstl parker_carcasa.scad
```

Cambiando `parte` por `tapa`, `marco`, `peine` o `cuna`. Con `parte="montaje"`
se ve el cuerpo abierto con las piezas reales dentro, y con `parte="conjunto"`
la caja cerrada. Las cotas verificadas de los STL están en
`hardware/carcasa/README.md`.

---

## 11. Plan por fases

| Fase | Qué | Tiempo | Qué se aprende |
|---|---|---|---|
| **0. Medir** | Calibre sobre la caja del Pi, los altavoces y el adaptador | 20 min | Las cotas de §8 |
| **1. Plantilla** | Solo los ocho postes de altavoz y los cuatro del Pi, 20 min de impresión | 1 h | Si los agujeros coinciden |
| **2. Caja funcional** | `cuerpo` + `tapa` + `marco`, sin acabados | 1 fin de semana | Térmica, eco, sujeción, USB-C |
| **3. Acabado** | Cuña, juntas, peine, presilla del latiguillo | 1 tarde | Servicio y transporte |
| **4. Opcional** | Ventana de servicio para HDMI/USB en el zócalo | 1 tarde | Solo si hace falta usar los puertos a menudo |

La fase 1 es la que evita tirar quince horas de impresión por 3 mm.

---

## 12. Decisiones abiertas

- **¿Ventana de servicio en el zócalo?** Hoy los puertos están libres pero hay
  que quitar la tapa para llegar a ellos. Una ventana de 60 × 40 mm con tapa
  ciega en el fondo lo arregla; no está modelada.
- **¿El adaptador se queda dentro?** Sí, pero necesita 15 cm de alargador USB-A.
  Si se prefiere enchufarlo directo al Pi, hay que comprobar que su posición en
  Y cae dentro de la bandeja.
- **¿Altavoces en paralelo o con amplificador?** La placa azul de la foto
  (posible amplificador I2S) define el cableado. La caja deja sitio para ella en
  el zócalo; no tiene soporte propio.
- **¿Asa o correa?** Dos orejetas en la tapa son gratis en el modelo; decidir
  antes de imprimir.
- **¿Batería?** No entra: una powerbank añade 200 g y calor. Si algún día se
  quiere autonomía, es una caja distinta.

---

## 13. Lo que esta nota no es

Hay modelo y STL, pero **no hay nada impreso**. Las cinco piezas se han
renderizado y verificado: las cotas exteriores coinciden con las de diseño
(124 × 190 × 84 mm montada), ningún STL tiene bordes abiertos y el cuerpo tiene
un solo suelo (el fallo de la primera versión era una cámara de altavoz con su
propio suelo flotando 5 mm por encima del de la caja). Lo que sigue sin
verificarse es lo que solo se sabe imprimiendo:

- el **ajuste real de las piezas compradas**: todas las cotas de §2 están
  estimadas de una foto; si fallan, se cambian los parámetros y se reexporta;
- la **térmica dentro de la caja cerrada**, estimada en +3 a +8 °C, no medida;
- el **eco real** con los altavoces en sus postes, que hay que medir con
  `tools/probar_musica_escucha.py`;
- la **impresión**: orientaciones, tolerancias y acabado;
- el **conector USB-C de panel**: el modelo reserva brida de 25 × 14 y dos M2 a
  20 mm; hay que comprar uno que cumpla esas cotas o cambiar `usbc_paso`.

Las medidas de la pantalla (38,03 × 45,80 mm, área activa Ø32,40) son de
fabricante. Todo lo demás son cotas de diseño. Cuando exista la primera
impresión, esta nota se corrige con los números reales.
