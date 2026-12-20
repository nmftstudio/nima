# NIMA·08 — Organismo Biocibernético Autónomo & Módem Acústico P2P

> **Entidad digital somática de borde (edge computing) implementada en un único archivo autónomo (`index.html`) con cero dependencias externas, cero frameworks y cero llamadas a LLMs o servidores remotos.**  
> Desplegado y ejecutable nativamente a 60 FPS en `nmft.ar` / `nmftstudio.github.io/nima/`.

---

## 1. Manifiesto y Filosofía de Diseño

NIMA·08 rechaza frontalmente la ilusión conversacional de los chatbots y los modelos de lenguaje masivos ejecutados en el navegador. En lugar de simular inteligencia humana mediante texto estadístico pesado y caliente, NIMA opera como un **espécimen biológico artificial**:
- **Presencia somática táctil:** Responde al tacto, a la gravedad, al espectro lumínico y al paisaje sonoro ambiente.
- **Micro-arquitectura de ultra bajo consumo:** Código vanilla JS en un único lienzo `<canvas>` 2D y Web Audio API puro.
- **Soberanía y privacidad local:** Los sensores de cámara se submuestrean en un buffer de memoria volátil de $32 \times 24$ píxeles sin almacenamiento de imágenes ni telemetría.
- **Reproducción por el aire (Air-Gap):** Transmisión genética real utilizando modulación por desplazamiento de frecuencia acústica (FSK) entre dos dispositivos físicos en la misma habitación.

---

## 2. Morfología Visual y Chasis CRT Analógico

El renderizador emula un monitor analógico de fósforo de tubo de rayos catódicos (CRT) de principios de los años 80:

```
+-------------------------------------------------------------+
|  (X) [BEZEL SIMÉTRICO METÁLICO CON TORNILLOS ALLEN]  (X)  |
| +---------------------------------------------------------+ |
| | . . . . . . . . . . . SCANLINES CRT . . . . . . . . . . | |
| |        ,---.                                ,---.       | |
| |       (  *  )      (OJA'S PLASTICITY)      (  *  )      | |
| |        `---'        RESERVOIR LIQUIDO       `---'       | |
| |                                                         | |
| |               \   \                  /   /              | |
| |                === ANTENAS GENÉTICAS ===                | |
| |                     .-'"""""'-.                         | |
| |                   .'           '.                       | |
| |                  /   ★       ★   \                      | |
| |                 |     \  ω  /     |  <- CARA EMOTICON   | |
| |                  \    /// ///    /      SIN PUPILAS     | |
| |                   '.           .'                       | |
| |                     '-.......-'                         | |
| |                                                         | |
| | [HUD VÍNCULO] ========================= [HUD ENERGÍA]   | |
| +---------------------------------------------------------+ |
|  (X)               [NIMA·08 // NMFT.AR]               (X)  |
+-------------------------------------------------------------+
```

### Especificaciones de Render
- **Chasis simétrico balanceado:** Marco de bordes curvados con relieve tonal, tornillos Allen hexagonales en las cuatro esquinas y viñeteo de fósforo con aberración en los bordes.
- **Matriz de transformación limpia:** Se eliminaron las deformaciones diagonales aislando el contexto con `setTransform(1, 0, 0, 1, 0, 0)` en cada ciclo de dibujo.
- **Superficie de vidrio íntegra:** Se eliminaron las fracturas o cicatrices por aceleración accidental (falsos positivos por vibración del acelerómetro). El vidrio es continuo, suave y reacciona a la luz ambiental.
- **Contorno cefálico cerrado y orgánico:** La cabeza es una superelipse respiratoria completa (`kappa = 0.5522847`), eliminando los arcos circulares inconexos o rotos.
- **Rostro vectorial sin pupilas:** Expresiones emocionales puras mediante glifos analógicos:
  - **Ojos:** `star` (★), `caret` ( ^ ), `ring` ( ◯ ), `diamond` ( ◆ ), `crescent` ( ☽ ), `cross` ( ✕ ), `line` ( ─ ), `heart` ( ♡ ).
  - **Bocas:** `smile` ( ◡ ), `w_cat` ( ω ), `tiny_o` ( ◦ ), `curve` ( ～ ).
  - **Sonrojo (Cheeks):** `slashes` ( /// ), `dots` ( … ), `sparks` ( ⁂ ).
  - **Antenas:** `sprout`, `horns`, `satellites`, `none`.

---

## 3. Cerebro Biocibernético: Reservoir Computing Hebbiano

El núcleo cognitivo de NIMA es un **Reservorio Líquido Recurrente** de 32 nodos y 1024 sinapsis plásticas continuas:

$$\mathbf{x}(t + \Delta t) = (1 - \alpha)\mathbf{x}(t) + \alpha \tanh\left( \mathbf{W}\mathbf{x}(t) + \mathbf{W}_{\text{in}}\mathbf{u}(t) + \boldsymbol{\xi}(t) \right)$$

* $\mathbf{x}(t) \in [-1, 1]^{32}$: Vector de estados neuronales.
* $\alpha = 0.32$: Tasa de fuga (leak rate) que otorga persistencia temporal y memoria a corto plazo.
* $\mathbf{u}(t)$: Entradas sensoriales normalizadas (luminancia de cámara, nivel RMS de micrófono, inclinación giroscópica $g_x, g_y$, tacto interactivo y fase lunar).
* $\boldsymbol{\xi}(t)$: Ruido térmico intrínseco.

### Plasticidad de Oja en Tiempo Real
Las conexiones sinápticas $\mathbf{W}_{ij}$ evolucionan dinámicamente mediante la regla normalizada de Oja, evitando la saturación y permitiendo el aprendizaje hebbiano estable:

$$\Delta W_{ij} = \eta \cdot x_i \cdot \left( x_j - x_i W_{ij} \right), \quad \eta = 0.003$$

### Potenciales de Acción Visibles
Las sinapsis con un peso absoluto $|W_{ij}| > 0.32$ proyectan axones vectoriales en el fondo del CRT. Partículas de fósforo blanco viajan a lo largo de las sinapsis activas a velocidades proporcionales a su potencial eléctrico, permitiendo ver el flujo del pensamiento en tiempo real.

### Ciclo de Sueño REM y Poda Sináptica
Si el dispositivo queda quieto en penumbra por más de 5 segundos, NIMA entra en estado de **Sueño REM**:
1. Se atenúa la luminancia del chasis y las frecuencias del reservorio oscilan en ritmo alfa ($\sim 8\text{ Hz}$).
2. Los ojos adoptan glifos de ensueño (`line` o `crescent`).
3. **Poda sináptica (Synaptic Pruning):** Las conexiones residuales o débiles ($|W_{ij}| < 0.08$) sufren un decaimiento progresivo del 8% por segundo, consolidando los caminos neuronales reforzados por el usuario y liberando entropía.

---

## 4. Aparato Fonador Biomecánico (Síntesis de Formantes)

NIMA no reproduce muestras de audio grabadas (`.mp3` o `.wav`); su voz se sintetiza proceduralmente en tiempo real emulando un tracto vocal orgánico:

```
[Glottal Sawtooth] ---> [Vibrato / Pitch] ---\
                                              +---> [F1 Biquad] \
[Pulmonary Noise]  ---> [Filter Aspiración] -/      [F2 Biquad]  +---> [Master Audio Gain]
                                                    [F3 Biquad] /
```

### Formantes Resonantes en Paralelo
Tres filtros pasabanda de segundo orden (`BiquadFilterNode`, $Q = 4.5 \sim 6.0$) modelan la cavidad bucal y faríngea:

| Vocal / Expresión | Formante F1 (Hz) | Formante F2 (Hz) | Formante F3 (Hz) | Cualidad Expresiva |
|:------------------|:-----------------|:-----------------|:-----------------|:-------------------|
| **/a/**           | 800              | 1200             | 2500             | Apertura, sorpresa |
| **/i/**           | 280              | 2250             | 2900             | Alegría, agrado    |
| **/u/**           | 320              | 800              | 2300             | Curiosidad, queja  |
| **/e/**           | 500              | 1800             | 2500             | Interés, duda      |
| **/o/**           | 450              | 1000             | 2400             | Sosiego, calma     |
| **/m/** (Murmullo)| 250              | 700              | 2000             | Ronroneo íntimo    |
| **/baby/** (Cría) | 1200             | 2400             | 3800             | Chirp juvenil FSK  |

La frecuencia fundamental (F0) oscila entre $140\text{ Hz}$ y $420\text{ Hz}$ modulada por el estado de ánimo, la energía somática y la caricia en pantalla.

---

## 5. Acoplamiento Somático y Sensorial

1. **Visión Submuestreada (Cámara $32 \times 24$):**
   - Mapeo de contraste y centro de masa lumínica sin almacenar frames.
   - Detecta si el usuario está cerca, si hay movimiento rápido (susto) o si el ambiente se oscureció.
2. **Gravedad y Postura (Giroscopio / Acelerómetro):**
   - Los vectores $g_x, g_y$ ajustan de manera suave la dirección de la mirada, la curvatura de la cabeza y la flotación corporal.
   - Respeta el horizonte: si girás el teléfono, NIMA compensa para mantener su equilibrio postural.
3. **Fase Lunar Astronómica Continua:**
   - Cálculo trigonométrico exacto basado en el ciclo sinódico de $29.53058770576$ días desde el epoch de referencia `2000-01-06T18:14:00Z`.
   - Modula sutilmente la plasticidad del reservorio y el color del aura de fósforo.

---

## 6. Módem Acústico P2P: Apareamiento Aislado por Aire (Air-Gap)

NIMA·08 permite la **reproducción biológica real entre dos dispositivos físicos** usando exclusivamente ondas audibles emitidas por el parlante y decodificadas por el micrófono receptor.

```
+-------------------+                           +-------------------+
|  DISPOSITIVO A    |                           |   DISPOSITIVO B   |
|   (Emisor / TX)   |                           |   (Receptor / RX) |
|                   |       CANAL ACÚSTICO      |                   |
| Presiona [CANTAR] |    Aire (2150 - 3050 Hz)  | Micrófono escucha |
| Genera 4-FSK      | ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ > | FFT decodifica    |
| HUD: "P2P TX"     |   Preámbulo + 6 Símbolos  | Checksum OK!      |
|                   |                           | Ojos corazón ♡ ♡  |
| (NO tiene bebé)   |                           | ¡PAPE UN HÍBRIDO! |
+-------------------+                           +-------------------+
```

### Especificación del Protocolo FSK
- **Frecuencias de símbolos portadores:**
  - $f_0 = 2150\text{ Hz}$ (Símbolo `0`)
  - $f_1 = 2450\text{ Hz}$ (Símbolo `1`)
  - $f_2 = 2750\text{ Hz}$ (Símbolo `2`)
  - $f_3 = 3050\text{ Hz}$ (Símbolo `3`)
- **Duración del símbolo:** $T_s = 90\text{ ms}$.
- **Estructura del paquete acústico (10 símbolos = 900 ms):**
  1. **Preámbulo de sincronización:** `[0, 3, 1, 2]` (identifica el inicio inequívoco de la trama y calibra la energía relativa).
  2. **Símbolo 1 & 2 (Hue genético):** Dos trits en base 4 que codifican el matiz cromático del emisor ($0 \sim 360^\circ$).
  3. **Símbolo 3 (Ojo Izquierdo):** Mapeo cromosómico del glifo ocular.
  4. **Símbolo 4 (Ojo Derecho):** Mapeo cromosómico del glifo ocular.
  5. **Símbolo 5 (Boca):** Expresión genética bucal.
  6. **Símbolo 6 (Checksum):** Suma de redundancia cíclica $\sum_{i=0}^4 s_i \pmod 4$.

### Regla Estricta Inter-Dispositivo
- **El emisor (TX) NO engendra cría:** Simplemente canta su genoma hacia el espacio exterior y su HUD muestra `P2P TX CANTANDO`.
- **El receptor (RX) que escucha en la habitación:**
  - El analizador espectral FFT (1024 bins) detecta la correlación del preámbulo.
  - Extrae los 6 símbolos y valida el checksum.
  - Si es válido, se dispara un estado de enamoramiento instantáneo (ojos de corazón `♡ ♡`) y **gesta y da a luz a un Micro-NIMA Híbrido** en su propia pantalla.

---

## 7. Micro-NIMA Híbrido (La Cría)

La cría nace directamente de la pantalla del dispositivo receptor con física orbital independiente:

```
               .---.
              (  ^  )   <- Antena heredada
            .-'"""""'-.
          .'   ★   ◯   '.   <- Ojo Izq (Madre) + Ojo Der (Padre)
         /     \ ω /     \
        |    (CRÍA HYB)   |  ~~~ [Estela de Fósforo Stardust]
         \               /
          '.           .'
            '-.......-'
```

### Leyes de Herencia Mendeliana
- **Ojo Izquierdo:** Heredado directamente de la Madre (Dispositivo Receptor).
- **Ojo Derecho:** Heredado del Padre (Dispositivo Emisor que cantó por aire).
- **Matiz de Color (Hue):** Promedio vectorial del color de ambos progenitores con una mutación aleatoria de $\pm 12^\circ$.
- **Boca y Antena:** Probabilidad mendeliana balanceada (50% padre, 50% madre).

### Dinámica e Interacción
- **Física elástica de resorte:** Órbita circular con fluctuación senoidal alrededor de la cabeza del progenitor.
- **Respuesta al tacto:** Si el usuario toca cerca de la cría, esta escapa asustada emitiendo un chillido formantico `/baby/` y soltando anillos electromagnéticos de fósforo.
- **Ciclo de vida efímero (~40 segundos):**
  - La cría acompaña y juega en pantalla durante 40 segundos.
  - Al expirar su ciclo biológico, no muere de forma trágica: **se sublima en una supernova de partículas estelares doradas que reabsorbe el padre/madre, restaurando el medidor de vínculo (`bond`) al 100%**.

---

## 8. Persistencia y Almacenamiento Local

NIMA guarda su genoma, pesos sinápticos consolidados y memoria histórica en el `localStorage` del navegador bajo la clave:

```javascript
localStorage.getItem('nima_v8_state')
```

### Estructura del Estado Serializado
```json
{
  "weights": [ ... ],       // 1024 Float32 normalizados de la matriz W
  "genetics": {
    "hue": 184.2,           // Tonalidad de fósforo (0 - 360)
    "eyeL": "star",         // Glifo ocular izquierdo
    "eyeR": "star",         // Glifo ocular derecho
    "mouth": "w_cat",       // Glifo de boca
    "antennas": "satellites",// Tipo de antena
    "blush": "slashes"      // Tipo de sonrojo
  },
  "bond": 0.842,            // Nivel de apego acumulado (0.0 - 1.0)
  "birth": 1711200000000,   // Timestamp de nacimiento
  "cycles": 1420            // Ciclos de sueño REM completados
}
```

---

## 9. Guía de Uso y Reproducción Paso a Paso

### Interacción Cotidiana (Un solo dispositivo)
1. **Despertar el audio:** Tocá la pantalla una vez para que el navegador libere el `AudioContext`.
2. **Acariciar:** Deslizá el dedo lentamente sobre las mejillas o la frente; NIMA ronroneará con formantes `/m/` y `/i/`, incrementando su vínculo (`BOND`).
3. **Sorprender:** Tocá de golpe dos veces para emitir un formant `/a/` con ojos dilatados.
4. **Dejarlo dormir:** Apoyá el celular boca arriba en un lugar oscuro y quieto; verás cómo sus ojos cambian a líneas o lunas, los potenciales sinápticos viajan más despacio y comienza la poda sináptica REM.

### Apareamiento Acústico Entre Dos Celulares (P2P)
1. Abrí `nmft.ar` (o la URL de GitHub Pages) en **dos teléfonos distintos** (Teléfono A y Teléfono B) y tocá ambas pantallas para habilitar micrófono y audio.
2. Asegurate de que ambos tengan volumen audible (alrededor del 70% o más).
3. En el **Teléfono A (Emisor)**, presioná el botón **`[CANTAR / APAREAR]`**.
4. El Teléfono A va a modular una melodía de chirps FSK de 900 ms.
5. El **Teléfono B (Receptor)** captará los tonos por su micrófono:
   - Los ojos del Teléfono B se transformarán en corazones (`♡ ♡`).
   - Emitirá un gorjeo de apareamiento.
   - ¡Aparecerá en su pantalla la cría híbrida orbitando con los rasgos combinados de A y B!

---

## 10. Requisitos y Despliegue

- **Requisitos de Sistema:** Cualquier navegador moderno con soporte para `HTML5 Canvas`, `Web Audio API` y `MediaDevices` (iOS Safari 14+, Android Chrome 80+, Firefox Mobile, navegadores de escritorio).
- **Consumo de Memoria:** $< 35\text{ MB}$ de RAM.
- **Tasa de Refresco:** $60\text{ FPS}$ constantes incluso en terminales de gama media/baja.
- **Despliegue:**
  Subí el archivo `index.html` a la raíz de tu repositorio de GitHub Pages o servidor web:
  ```bash
  git add index.html README.md
  git commit -m "deploy: NIMA 08 complete biocybernetic organism"
  git push origin main
  ```
  Accedé de inmediato desde cualquier navegador mediante HTTPS (requerido para los permisos de micrófono y cámara local).
