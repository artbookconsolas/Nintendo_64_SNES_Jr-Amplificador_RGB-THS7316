# Amplificador RGB THS7316 para Nintendo 64 y SNES Jr

![Chip](https://img.shields.io/badge/chip-THS7316-blue)
![Consolas](https://img.shields.io/badge/consolas-N64%20%7C%20SNES%20Jr-red)
![Idioma](https://img.shields.io/badge/idioma-espa%C3%B1ol-yellow)

Documentación en español del amplificador RGB de 3 canales basado en el **Texas Instruments THS7316**, usado para restaurar la salida RGB del **Nintendo 64 (VDC-NUS)** y del **SNES Jr / Super Famicom Jr**.

> [!WARNING]
> **Este mod puede destruir tu consola si se hace mal.** Se suelda directamente sobre la placa, en puntos muy pequeños y cerca de componentes delicados. Un cortocircuito, una soldadura fría, estaño de más o un cable que toque el chip equivocado pueden dejar la consola inservible de forma **permanente**.
>
> Antes de empezar: trabaja siempre con la consola **desconectada de la corriente**, verifica la **revisión de la placa y el chip** (un N64 con MAV-NUS no sirve para este mod), usa soldador de punta fina con flux y comprueba cada conexión con multímetro. Si no tienes experiencia soldando en placas de consola, practica primero en una placa de descarte o pide ayuda a alguien con experiencia. El autor de esta guía **no se hace responsable** de consolas dañadas.

## Contenido

- [Sobre este proyecto](#sobre-este-proyecto)
- [Compatibilidad](#compatibilidad)
- [Características del amplificador](#características-del-amplificador)
- [Materiales y herramientas](#materiales-y-herramientas)
- [El circuito](#el-circuito)
- [Fabricación](#fabricación)
- [Pinout del puerto MultiAV](#pinout-del-puerto-multiav)
- [Instalación en Nintendo 64](#instalación-en-nintendo-64)
- [Instalación en SNES Jr](#instalación-en-snes-jr)
- [Resumen de conexiones](#resumen-de-conexiones)
- [Ajuste de brillo](#ajuste-de-brillo)
- [Solución de problemas](#solución-de-problemas)
- [Fotos](#fotos)
- [Créditos y agradecimientos](#créditos-y-agradecimientos)
- [Licencia](#licencia)
- [Aviso legal](#aviso-legal)

## Sobre este proyecto

Este repositorio reúne, en español, todo lo necesario para montar un **amplificador RGB con THS7316** y conectarlo a dos consolas que no tienen RGB de fábrica o lo tienen deshabilitado:

- **Nintendo 64** con chip de video **VDC-NUS** (revisiones tempranas NTSC).
- **SNES Jr / SNES mini (SNS-101)** y **Super Famicom Jr (SHVC-101)**.

La documentación se centra en **los puntos de soldadura de cada consola**, el cableado al puerto MultiAV y los detalles prácticos del montaje. Las fotos del proceso están en la carpeta [`img/`](img/).

La PCB es un **diseño propio (v1.8)** e incluye **3 jumpers**, uno por canal, para habilitar la atenuación de 1,2 kΩ. Los archivos Gerber no están publicados por ahora; el circuito también se puede armar con un **adaptador SOIC-8 a DIP-8**, como se hizo en el prototipo.

## Compatibilidad

| Consola | Modelos / chip | ¿Compatible? | Notas |
| --- | --- | --- | --- |
| Nintendo 64 | NUS-CPU-01 a NUS-CPU-04 con **VDC-NUS** / **VDC-NUS A** (NTSC) | ✅ Sí | Se usan los vías **R8, R9 y R10**. Típicamente seriales `NS1` tempranos. |
| Nintendo 64 | **MAV-NUS** / **AVDC-NUS** (revisiones tardías y PAL) | ❌ No | Estos chips no exponen RGB analógico. Requieren un mod digital (N64RGB, N64Digital, etc.). |
| SNES Jr | **SNS-101** (NTSC) / **SHVC-101** (Japón) | ✅ Sí | Placa SNN-CPU-01. Se usan los vías RGB bajo el pin 10 del puerto de cartuchos. |
| SNES 1CHIP | SNS-CPU-1CHIP-01/02/03 | ⚠️ Posible | El amplificador sirve, pero el montaje es distinto. **No cubierto por esta guía.** |

> **Importante:** abre la consola y verifica el chip antes de comprar o soldar nada. Un N64 con MAV-NUS no se puede modificar con este amplificador analógico.

## Características del amplificador

| Característica | Valor |
| --- | --- |
| Chip | THS7316 (SOIC-8) |
| Canales | 3 (R, G, B) |
| Ganancia | 6 dB (2 V/V) |
| Filtro paso bajo | 5.º orden, 36 MHz (no afecta video SD) |
| Alimentación | 3 V a 5 V |
| Consumo | ≈ 19 mA |
| Salida | Diseñada para 75 Ω |
| Entradas | DC o AC con *sync-tip clamp* |

El THS7316 es la versión recomendada frente al THS7314: su filtro está sintonizado mucho más alto, por lo que en consolas de 240p/480i prácticamente no afecta la nitidez.

## Materiales y herramientas

### Componentes

| Ref. | Componente | Cant. | Notas |
| --- | --- | --- | --- |
| U1 | THS7316DR (SOIC-8) | 1 | Amplificador de 3 canales |
| R1–R3 | 75 Ω, 1 % | 3 | En serie en cada salida |
| R4–R6 | 1,2 kΩ, 1 % | 3 | Atenuación de entrada (SNES Jr) |
| C1 | 100 nF (0.1 µF) | 1 | Desacoplo entre V+ y GND |
| JP1–JP3 | Puentes/jumpers | 3 | Conectan R4–R6 a GND (uno por canal) |
| — | PCB v1.8 o adaptador SOIC-8 a DIP-8 | 1 | Diseño propio; el Gerber no está publicado |
| — | Cable 26–30 AWG | — | Para las conexiones internas |

### Herramientas

- Llave **gamebit de 4,5 mm** (abre la carcasa de ambas consolas).
- Destornillador **JIS/Philips**.
- Soldador de punta fina, estaño con flux y flux adicional.
- Multímetro (imprescindible para verificar continuidad y tensiones).
- Cinta Kapton o doble cara fina, tubo termorretráctil, pinzas y cortacables.
- Tercera mano, lupa o microscopio para el S-RGB (pines muy pequeños).

## El circuito

El THS7316 tiene tres entradas, tres salidas, alimentación y masa. Las salidas van en serie con **75 Ω** y la alimentación se filtra con **100 nF** entre V+ y GND.

```
                 ┌────────────────────┐
   R  ──────────►│ IN1 (1)   OUT1 (8) ├──[75 Ω]──► MultiAV pin 1 (R)
   G  ──────────►│ IN2 (2)   OUT2 (7) ├──[75 Ω]──► MultiAV pin 2 (G)
   B  ──────────►│ IN3 (3)   OUT3 (6) ├──[75 Ω]──► MultiAV pin 4 (B)
                 │                    │
   +5 V ─────────│ V+  (4)            │
   GND  ─────────│ GND (5)            │
                 └────────────────────┘
                C1 = 100 nF entre V+ y GND
```

### Pinout del THS7316 (SOIC-8)

| Pin | Nombre | Función |
| --- | --- | --- |
| 1 | CH.1 IN | Entrada R |
| 2 | CH.2 IN | Entrada G |
| 3 | CH.3 IN | Entrada B |
| 4 | **V+** | Alimentación 3–5 V |
| 5 | **GND** | Masa |
| 6 | CH.3 OUT | Salida B |
| 7 | CH.2 OUT | Salida G |
| 8 | CH.1 OUT | Salida R |

> **Ojo:** en el THS7316 el pin 4 es **V+** y el pin 5 es **GND**. No los confundas con el pinout de otros amplificadores.

### Atenuación de entrada con jumpers (JP1–JP3)

La placa lleva tres resistencias de **1,2 kΩ** (R4–R6) que van de cada entrada a GND, con un **jumper en serie** (JP1–JP3) para activarlas o desactivarlas sin soldar ni desoldar:

```
      Entrada (R, G o B)
            │
            ├──────────► pin IN del THS7316
            │
         [1,2 kΩ]        R4 (R), R5 (G) o R6 (B)
            │
           JP1           JP2 o JP3
            │
           GND
```

| Jumper | Canal | Resistencia |
| --- | --- | --- |
| JP1 | R (rojo) | R4 |
| JP2 | G (verde) | R5 |
| JP3 | B (azul) | R6 |

Un jumper por canal. Según la consola:

| Consola | JP1 (R) | JP2 (G) | JP3 (B) |
| --- | --- | --- | --- |
| **Nintendo 64** | abierto | abierto | abierto |
| **SNES Jr americana (SNS-101)** | cerrado | cerrado | cerrado |
| **Super Famicom Jr (SHVC-101)** | comprobar | comprobar | comprobar |

- **N64:** **ninguno** se cierra. El N64 no necesita atenuación y, con los jumpers cerrados, la imagen queda apagada.
- **SNES Jr americana (SNS-101):** se unen **los tres**. Es el ajuste que deja el brillo correcto.
- **Super Famicom Jr (SHVC-101):** el instalador debe **comprobarlo** en su unidad y decidir si conviene cerrarlos o dejarlos abiertos.

> **Serigrafía de la placa:** la cara trasera lleva la leyenda `[ ] = N64` y `[X] = SNES`. El recuadro vacío corresponde al jumper **abierto** (N64) y el recuadro con X al jumper **unido** (SNES). Es la referencia rápida para no equivocarse al soldar los tres.

> Usa **la misma posición en los tres jumpers**. Si activas la atenuación en un solo canal, ese color quedará más apagado que los otros dos.

Puedes usar puentes de estaño, resistencias de 0 Ω o un pin header de 2,54 mm con jumper removible (útil si mueves la placa entre consolas).

## Fabricación

| Dato | Valor |
| --- | --- |
| Diseño | Propio, desde cero |
| Revisión | v1.8 |
| Chip | THS7316DR (SOIC-8) |
| Atenuación | 3 jumpers, uno por canal (R, G, B), sobre R4–R6 |
| Serigrafía | `[ ] = N64` / `[X] = SNES` en la cara trasera |
| Archivos Gerber | **No publicados** |
| Montaje | Sobre los pines del puerto MultiAV o con cables |

La PCB se diseñó pensando en el montaje **directo sobre el puerto MultiAV**, con los tres canales alineados con los pines 1, 2 y 4. La lista de materiales está en la tabla de [componentes](#materiales-y-herramientas). En la cara trasera, la serigrafía `[ ] = N64` / `[X] = SNES` resume la posición de los tres jumpers.

**Sobre el Gerber:** por ahora no se publica. Cuando la placa esté probada en un número suficiente de consolas se subirá como *release* en `.zip`, no como archivos sueltos en el repositorio.

Si quieres armar el circuito sin la PCB, la alternativa que se usó en el prototipo es un **adaptador SOIC-8 a DIP-8** sobre placa perforada (o un adaptador SOIC-8 a través de agujeros). El circuito es el mismo: el chip, las tres resistencias de 75 Ω en las salidas, el capacitor de 100 nF y, si es para SNES Jr, los tres pulldowns de 1,2 kΩ.

## Pinout del puerto MultiAV

El conector MultiAV es el mismo en SNES y N64 (cambia la región y qué señales están conectadas).

| Pin | Señal | Uso en este mod |
| --- | --- | --- |
| 1 | **R** (rojo) | Salida del amplificador vía 75 Ω |
| 2 | **G** (verde) | Salida del amplificador vía 75 Ω |
| 3 | **CSYNC** (NTSC) / +12 V (PAL SNES) | Sync compuesto, si el cable lo usa |
| 4 | **B** (azul) | Salida del amplificador vía 75 Ω |
| 5 | GND | Masa del amplificador |
| 6 | GND | Masa del amplificador |
| 7 | Y (luma) | Sync-on-luma (recomendado en N64) |
| 8 | C (croma) | S-Video |
| 9 | CVBS | Video compuesto |
| 10 | **+5 V** | Alimentación del amplificador |
| 11 | Audio L | — |
| 12 | Audio R | — |

> En consolas PAL de SNES el pin 3 lleva **+12 V** en lugar de CSYNC. Nunca conectes el amplificador a ese pin. El THS7316 solo admite **3–5 V**.

## Instalación en Nintendo 64

> Requiere un N64 con **VDC-NUS**. Si tu consola tiene MAV-NUS o AVDC-NUS, este mod no funciona.

> ⚠️ Antes de soldar, lee la **advertencia de seguridad** al inicio del documento. Un corto entre R8–R10 o contra los pines del VDC-NUS puede dañar la consola de forma permanente.

### 1. Desmontaje

1. Retira el **Jumper Pak** o **Expansion Pak**.
2. Quita los **6 tornillos gamebit de 4,5 mm** de la carcasa.
3. Con la tapa superior fuera, quita **solo** los tornillos Philips/JIS que sujetan el disipador y el blindaje superior.
4. Levanta el blindaje completo y saca la placa madre.

### 2. Verificar el chip de video

Busca el chip marcado **`VDC-NUS`** o **`VDC-NUS A`** cerca del puerto MultiAV. Si no está, detente: tu consola necesita otro tipo de mod.

### 3. Localizar los puntos RGB

Da la vuelta a la placa. Junto al VDC-NUS están los vías marcados **R8, R9 y R10**:

| Vía | Señal | Alternativa (pin del VDC-NUS) |
| --- | --- | --- |
| R8 | Rojo | Pin 17 |
| R9 | Verde | Pin 19 |
| R10 | Azul | Pin 21 |

Aplica flux y estaña cada vía.

![Puntos RGB del N64](img/n64-puntos.jpg)

> **Cuidado:** el cable debe quedar **muy corto** del lado del chip. Si sobresale por la cara opuesta, puede tocar los pines del VDC-NUS y provocar un cortocircuito. Es el error más común en este mod.

### 4. Conectar las entradas del amplificador

Suelda un cable de 26–30 AWG a cada vía y llévalo a las entradas del amplificador:

- **R8 → IN1 (pin 1)**
- **R9 → IN2 (pin 2)**
- **R10 → IN3 (pin 3)**

### 5. Alimentación y masa

- **+5 V** desde el **pin 10 del MultiAV** → **V+ (pin 4)** del THS7316.
- **GND** desde los **pines 5/6 del MultiAV** → **GND (pin 5)** del THS7316.

Verifica con multímetro que haya 5 V entre los pines 4 y 5 antes de conectar nada más.

### 6. Salidas al MultiAV

Las salidas del amplificador (después de las resistencias de 75 Ω) van a:

- **OUT1 (pin 8) → MultiAV pin 1 (R)**
- **OUT2 (pin 7) → MultiAV pin 2 (G)**
- **OUT3 (pin 6) → MultiAV pin 4 (B)**

![Conexiones al MultiAV del N64](img/n64-multiav.jpg)

### 7. Sincronismo

- **Recomendado:** usa un cable RGB con **sync-on-luma** (toma sync del pin 7). No hay que cablear nada extra.
- Si tu cable usa **CSYNC**, hay que llevar la señal de sync al **pin 3**. Revisa tu revisión de placa: en algunos N64 el pin 3 no está conectado de fábrica y hay que añadir el cable desde el punto de CSYNC correspondiente.

### 8. Montaje y prueba

- Aísla la placa del amplificador con cinta Kapton o doble cara para que no toque el blindaje.
- Pasa los cables sin que queden pinzados al cerrar la carcasa.
- **Reinserta el Jumper/Expansion Pak**: sin él la consola no arranca.
- No dejes la consola encendida mucho tiempo con el disipador fuera.

![N64 con el amplificador instalado](img/n64-instalado.jpg)

## Instalación en SNES Jr

> Válido para **SNS-101** y **SHVC-101**. El amplificador se monta en la cara inferior de la placa, sobre los vías RGB que están **debajo del pin 10 del puerto de cartuchos**.

> ⚠️ Antes de soldar, lee la **advertencia de seguridad** al inicio del documento. Los vías RGB están muy cerca de otros puntos: revisa con lupa que no quede estaño puenteado antes de encender.

### 1. Desmontaje

1. Quita los **4 tornillos gamebit de 4,5 mm** de la base y separa la carcasa.
2. Quita los **7 tornillos JIS/Philips** que sujetan la placa.
   - Ojo: los **2 tornillos junto a la ranura de cartuchos** y el **del MultiAV** son más largos. No los uses en otro sitio.
3. Retira el blindaje.

Solo si vas a cablear **CSYNC** necesitarás quitar el disipador del regulador 7805 para acceder al chip **S-RGB** (dos tornillos con arandelas dentadas).

### 2. Localizar los vías RGB

Con la placa boca abajo, localiza los **tres vías RGB** situados **justo debajo del pin 10 del puerto de cartuchos**.

- Identifica cuál es R, cuál G y cuál B **antes de soldar**: verifica continuidad hacia el chip **S-RGB** (R → pin 5, G → pin 3, B → pin 1, según revisión).
- Respeta ese orden al conectar las entradas del amplificador: **R → IN1, G → IN2, B → IN3**.

![Puntos RGB del SNES Jr](img/snesjr-puntos.jpg)

### 3. Montar el amplificador

Dos opciones:

- **Directo sobre los vías:** usa las patas sobrantes de las resistencias como postes, suéldalas en los vías y monta la placa encima. Queda muy limpio, pero necesita buena técnica.
- **Con cables:** suelda tres cables cortos desde los vías a las entradas del amplificador y fija la placa con doble cara.

En ambos casos respeta el orden: **R → IN1, G → IN2, B → IN3**.

### 4. Atenuación de entrada (brightness fix)

El SNES Jr entrega las señales RGB a un nivel más alto de lo que espera el THS7316, por lo que la imagen suele salir **demasiado brillante y con ringing**. La solución es poner una resistencia de **1,2 kΩ desde cada entrada a GND**, en los mismos vías RGB.

En la **PCB v1.8** esto ya está resuelto: solo hay que **unir los jumpers JP1–JP3** (ver [atenuación con jumpers](#atenuación-de-entrada-con-jumpers-jp1jp3)). Si armas el circuito en un adaptador, suelda las tres resistencias directamente a GND.

- En **SNES Jr americana (SNS-101)** se unen **los tres jumpers**.
- En **Super Famicom Jr (SHVC-101)** hay que **comprobarlo** en la unidad: el instalador decide si los cierra o los deja abiertos.

> Si soldaste las resistencias en un adaptador, cúbrelas con termorretráctil o cinta aislante y recorta las patas sobrantes para que no toquen nada.

### 5. Alimentación y masa

- **+5 V** desde el **pin 10 del MultiAV** → **V+ (pin 4)**.
- **GND** desde los **pines 5/6 del MultiAV** → **GND (pin 5)**.

### 6. Salidas al MultiAV

- **OUT1 (pin 8) → MultiAV pin 1 (R)**
- **OUT2 (pin 7) → MultiAV pin 2 (G)**
- **OUT3 (pin 6) → MultiAV pin 4 (B)**

Las resistencias de 75 Ω van en serie en cada salida, antes de los capacitores de acoplo (si los usas).

### 7. CSYNC (opcional)

Si tu cable o tu monitor necesita CSYNC en lugar de sync-on-luma/composite:

1. Suelda un cable al **pin 18 del chip S-RGB** (salida de sync compuesto).
2. Pásalo por el hueco junto al disipador sin que quede pinzado.
3. Suéldalo al **pin 3 del MultiAV**.

Es una señal **TTL**: para SCART se recomienda unos **470 Ω en serie** en el cable.

![Cableado al MultiAV del SNES Jr](img/snesjr-multiav.jpg)

### 8. Montaje y prueba

- Aísla la parte inferior de la placa del amplificador (doble cara o Kapton).
- Comprueba que ningún componente toque la placa madre ni el blindaje.
- Cierra la consola con cuidado de no pinzar cables.
- Prueba primero con un juego que tenga colores claros en el menú (por ejemplo, el logo de Nintendo o un título con fondos rojos/verdes/azules).

![SNES Jr con el amplificador instalado](img/snesjr-instalado.jpg)

## Resumen de conexiones

### Nintendo 64 (VDC-NUS)

| Señal | Origen en la consola | Entrada del THS7316 | Destino final |
| --- | --- | --- | --- |
| R | Vía R8 (o pin 17 del VDC-NUS) | IN1 (pin 1) | MultiAV pin 1 vía 75 Ω |
| G | Vía R9 (o pin 19) | IN2 (pin 2) | MultiAV pin 2 vía 75 Ω |
| B | Vía R10 (o pin 21) | IN3 (pin 3) | MultiAV pin 4 vía 75 Ω |
| +5 V | MultiAV pin 10 | V+ (pin 4) | — |
| GND | MultiAV pines 5/6 | GND (pin 5) | — |
| Sync | Pin 7 (luma) o pin 3 (csync) | — | Directo al cable |

### SNES Jr (SNS-101 / SHVC-101)

| Señal | Origen en la consola | Entrada del THS7316 | Destino final |
| --- | --- | --- | --- |
| R | Vía RGB bajo pin 10 del puerto de cartuchos (S-RGB pin 5) | IN1 (pin 1) | MultiAV pin 1 vía 75 Ω |
| G | Vía RGB bajo pin 10 (S-RGB pin 3) | IN2 (pin 2) | MultiAV pin 2 vía 75 Ω |
| B | Vía RGB bajo pin 10 (S-RGB pin 1) | IN3 (pin 3) | MultiAV pin 4 vía 75 Ω |
| +5 V | MultiAV pin 10 | V+ (pin 4) | — |
| GND | MultiAV pines 5/6 | GND (pin 5) | — |
| CSYNC | Pin 18 del S-RGB | — | MultiAV pin 3 (470 Ω en cable) |

## Ajuste de brillo

| Consola | ¿Necesita atenuación? | Ajuste en la PCB v1.8 |
| --- | --- | --- |
| Nintendo 64 | **No** | JP1–JP3 abiertos (ninguno) |
| SNES Jr americana (SNS-101) | **Sí** | JP1–JP3 unidos (1,2 kΩ a GND) |
| Super Famicom Jr (SHVC-101) | Comprobar en la unidad | El instalador decide |

Si la imagen sigue demasiado brillante, aumenta la atenuación; si queda apagada, redúcela. Con la placa v1.8 los jumpers solo permiten activar o desactivar el valor fijo de 1,2 kΩ: si necesitas otro valor, cambia R4–R6. Ajusta siempre en el **lado de entrada**, nunca las resistencias de 75 Ω de salida.

## Solución de problemas

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| Pantalla negra o sin señal | Alimentación o masa mal conectadas | Mide 5 V entre los pines 4 y 5 del THS7316 y revisa las soldaduras |
| Colores intercambiados | Entradas R/G/B cruzadas | N64: R8/R9/R10 bien asignados. SNES: alinea los vías R, G, B |
| Imagen muy brillante o con ringing | Falta atenuación de entrada | SNES Jr: une JP1–JP3 |
| Imagen rodando o sin sincronismo | Tipo de sync del cable incorrecto | Usa sync-on-luma (pin 7) o cablea CSYNC al pin 3 |
| Ruido, líneas o interferencia | Cables largos o masa pobre | Acorta los cables, usa masa del MultiAV y apantalla si es necesario |
| N64 no arranca | Jumper/Expansion Pak fuera o corto en R8–R10 | Reinserta el Pak y comprueba que los cables no sobresalgan |
| Imagen oscura | Atenuación de más | Abre JP1–JP3 y revisa si el cable ya atenúa |
| Un color más apagado que los otros | Un solo jumper cerrado | Usa la misma posición en JP1, JP2 y JP3 |
| Un color desaparece al mover la consola | Soldadura fría en un vía | Reestaña el punto y verifica continuidad |

## Fotos

### La placa

<p align="center">
  <img src="img/placa-frontal.png" alt="Placa del amplificador THS7316, cara frontal" width="40%">
  <img src="img/placa-trasera.png" alt="Placa del amplificador THS7316, cara trasera" width="40%">
</p>

<p align="center"><em>Placa v1.8 del amplificador. La cara trasera lleva la serigrafía <code>[ ] = N64</code> / <code>[X] = SNES</code> para la posición de los jumpers JP1–JP3.</em></p>

Las imágenes del proceso están en [`img/`](img/):

| Archivo | Contenido |
| --- | --- |
| `img/placa-frontal.png` | Placa v1.8, cara frontal (con JP1–JP3) |
| `img/placa-trasera.png` | Placa v1.8, cara trasera (serigrafía `[ ] = N64` / `[X] = SNES`) |
| `img/n64-puntos.jpg` | Puntos RGB del N64 (R8, R9 y R10) |
| `img/n64-multiav.jpg` | Conexiones al MultiAV del N64 |
| `img/n64-instalado.jpg` | Amplificador montado en el N64 |
| `img/snesjr-puntos.jpg` | Puntos RGB del SNES Jr |
| `img/snesjr-multiav.jpg` | Conexiones al MultiAV del SNES Jr |
| `img/snesjr-instalado.jpg` | Amplificador montado en el SNES Jr |

## Créditos y agradecimientos

**Agradecimientos especiales a [ConsoleMods](https://consolemods.org)** por la documentación que sirvió de base para los puntos de soldadura y el montaje:

- [ConsoleMods – N64: RGB Mod DIY RGB Amp](https://consolemods.org/wiki/N64:RGB_Mod_DIY_RGB_Amp)
- [ConsoleMods – SNES: SNES Jr DIY Bypass](https://consolemods.org/wiki/SNES:SNES_Jr_DIY_Bypass)

También sirvieron de referencia la guía clásica del amplificador THS7314/THS7316 y otra documentación pública de la comunidad:

- [RetroRGB – N64 RGB Mod, DIY RGB Amp](https://retrorgb.com/n64rgb.html)
- [RetroRGB – SNES Mini DIY Amp Bypass](https://retrorgb.com/snesminidiybypass.html)
- [RetroRGB – THS7314/THS7316](https://retrorgb.com/thsamps.html)
- [Texas Instruments – Datasheet THS7316](https://www.ti.com/lit/ds/symlink/ths7316.pdf)

Documentación en español mantenida por [artbookconsolas](https://github.com/artbookconsolas).

## Licencia

El texto y las fotos propias de este repositorio se publican bajo **Creative Commons BY 4.0**. Puedes copiar, adaptar y redistribuir el contenido citando la fuente. Las marcas, esquemas y documentación de terceros pertenecen a sus respectivos autores.

## Aviso legal

Este es un proyecto de documentación hecho por aficionados y **no está afiliado a Nintendo**. Abrir y modificar una consola anula su garantía y conlleva el riesgo real de **destruirla de forma permanente**: un corto, una soldadura mal hecha o un cable suelto pueden dañar la placa o el chip de video sin posibilidad de reparación sencilla. Verifica siempre la revisión de tu placa y el chip antes de soldar, trabaja con la consola **desconectada** y usa la información bajo tu propia responsabilidad. Si no tienes experiencia, pide ayuda antes de intervenir la consola.
