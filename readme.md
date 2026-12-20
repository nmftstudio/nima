***

# NIMA·08 — Organismo Fantasmita Kawaii Biocibernético & Módem Acústico P2P

> **Entidad digital somática de borde (*edge computing*) implementada en un único archivo autónomo (`index.html`) con cero dependencias externas, cero frameworks y cero llamadas a servidores o LLMs.**  
> Desplegado y ejecutable nativamente a 60 FPS en `nmft.ar` / `nmftstudio.github.io/nima/`.

---

## 1. Manifiesto y Filosofía de Diseño

NIMA·08 rechaza frontalmente la ilusión conversacional de los chatbots y los modelos de lenguaje masivos ejecutados en el navegador. NIMA no busca fingir ser un humano; opera como un **espécimen biológico artificial de bolsillo**:
- **Presencia Somática y Táctil:** Reacciona a la gravedad, a las caricias en pantalla, al espectro lumínico ambiente y al paisaje sonoro de la habitación.
- **Aspecto Fantasmita Kawaii:** Cuerpo espectral bioluminiscente, suave y levitante, con ojos profundos de brillo anime clásico y boca de gatito modulada por la voz.
- **Cero Arcos Rotos:** Todas las geometrías son curvas continuas y cerradas, eliminando círculos inconclusos, bordes huérfanos o fracturas de vidrio accidentales.
- **Apareamiento Aislado por el Aire (*Air-Gap P2P*):** Transmisión genética real utilizando modulación por desplazamiento de frecuencia acústica (4-FSK) entre dos teléfonos físicos.

---

## 2. Morfología Visual: El Fantasma Kawaii y Chasis CRT

El renderizador emula un monitor analógico de fósforo de tubo de rayos catódicos (CRT) de principios de los años 80, enmarcando una criatura espectral levitante:

```
+-------------------------------------------------------------+
|  (X) [BEZEL SIMÉTRICO METÁLICO CON TORNILLOS ALLEN]  (X)  |
| +---------------------------------------------------------+ |
| | . . . . . . . . . . . SCANLINES CRT . . . . . . . . . . | |
| |                                                         | |
| |                       (  Broto  )                       | |
| |                       .-'"""""'-.                       | |
| |                     .'           '.                     | |
| |                    /   ●       ●   \  <- Ojos Kawaii    | |
| |      (Aleta L) -> (   (✧)     (✧)   ) <- (Aleta R)      | |
| |                    \    \  ω  /    /     Doble Brillo   | |
| |                     |   /// ///   |                     | |
| |                     \             /                     | |
| |                      \   /\  /\  /  <- Faldita Ondulante| |
| |                       `''  ''  ''       (Curvas Bézier) | |
| |                                                         | |
| | [HUD VÍNCULO] ========================= [HUD ENERGÍA]   | |
| +---------------------------------------------------------+ |
|  (X)           [NIMA·08 // BIOCYBERNETIC GHOST]       (X)  |
+-------------------------------------------------------------+
```

### Anatomía del Fantasmita Kawaii
1. **Cuerpo Espectral Cerrado (`drawKawaiiGhost`):**
   - Silueta trazada con curvas Bézier cúbicas herméticas.
   - Faldita inferior de 3 lóbulos suaves que ondea con física senoidal en tiempo real (`w1, w2, w3`).
   - Aletas/manitos laterales redondeadas que flotan y saludan al compás de la respiración.
   - Levitación vertical continua combinada con inclinación somática por acelerómetro.
2. **Ojos Kawaii Clásicos (`drawGlossyKawaiiEye`):**
   - Ovoides profundos con degradé de fósforo en la base.
   - **Doble brillo especular anime:** un destello principal superior izquierdo ($r=4.6\text{px}$) y un micro-destello secundario inferior ($r=2.2\text{px}$).
   - **Seguimiento de mirada suave (`gazeX`, `gazeY`):** los destellos y pupilas siguen el dedo y la orientación del teléfono.
   - **Pestañeo orgánico fluido:** se cierra en arcos felices `( ◡ ◡ )` al recibir caricias.
   - **Ojos de enamoramiento `( ♡ ♡ )`:** se transforman en corazones bioluminiscentes cuando decodifica la señal acústica de apareamiento.
   - **Párpados dormidos `( ˘ ˘ )`:** descanso plácido con partículas de sueño `zZZ` flotantes durante el estado REM.
3. **Mejillas y Expresión:**
   - Sonrojo difuso translúcido que late con la respiración y se intensifica con el apego (`bond`).
   - Boquita de gatito `ω` o curva `◡` que se abre y modula su apertura según la amplitud vocal real.
4. **Chasis CRT Simétrico:**
   - Bisel exterior balanceado con tornillos hexagonales Allen, viñeteado de fósforo y scanlines.
   - **Superficie de vidrio íntegra:** cero fracturas o grietas por ruido de sensores.

---

## 3. Cerebro Biocibernético: Reservorio Hebbiano Líquido

El núcleo cognitivo de NIMA es una **red neuronal recurrente de reservorio líquido** de 32 nodos y 1024 sinapsis continuas:

$$\mathbf{x}(t + \Delta t) = (1 - \alpha)\mathbf{x}(t) + \alpha \tanh\left( \mathbf{W}\mathbf{x}(t) + \mathbf{W}_{\text{in}}\mathbf{u}(t) + \boldsymbol{\xi}(t) \right)$$

* $\mathbf{x}(t) \in [-1, 1]^{32}$: Vector de estados neuronales.
* $\alpha = 0.32$: Tasa de fuga (*leak rate*) para persistencia temporal y memoria a corto plazo.
* $\mathbf{u}(t)$: Entradas sensoriales normalizadas (luz ambiental de cámara, inclinación $g_x, g_y$, caricias táctiles y vínculo acumulado).
* $\boldsymbol{\xi}(t)$: Ruido térmico biológico.

### Plasticidad de Oja en Tiempo Real
Las conexiones sinápticas $\mathbf{W}_{ij}$ evolucionan dinámicamente según la regla normalizada de Oja:

$$\Delta W_{ij} = \eta \cdot x_i \cdot \left( x_j - x_i W_{ij} \right), \quad \eta = 0.003$$

### Potenciales de Acción Visibles
Las neuronas con alta activación disparan potenciales de acción visibles: partículas de fósforo blanco que recorren los axones sinápticos en el fondo del monitor CRT a velocidades proporcionales a su energía.

### Sueño REM y Poda Sináptica (*Synaptic Pruning*)
Si el dispositivo queda en reposo y en penumbra por más de 5 a 7 segundos:
1. NIMA cierra los ojos, emite partículas `zZZ` y entra en fase REM.
2. Las conexiones débiles ($|W_{ij}| < 0.09$) sufren un decaimiento progresivo del 8% por segundo, consolidando los caminos aprendidos y podando el ruido residual.

---

## 4. Aparato Fonador Biomecánico (Web Audio API)

NIMA no reproduce audios pregrabados; sintetiza su voz en tiempo real mediante un tracto vocal artificial modelado con oscilador glotal y formantes acústicos en paralelo:

```
[Oscilador Glotal Sawtooth] ---> [LFO Vibrato 5.2 Hz]
                |
                +---> [Filtro Formante F1] \
                +---> [Filtro Formante F2] -+---> [Vocal Gain] ---> [Master]
                +---> [Filtro Formante F3] /
```

### Tabla de Formantes Resonantes
Tres filtros pasabanda de segundo orden (`BiquadFilterNode`, $Q = 5.0 \sim 6.0$) modulan las cavidades orofaríngeas:

| Fonema / Gesto | Formante F1 (Hz) | Formante F2 (Hz) | Formante F3 (Hz) | Cualidad Afectiva |
|:---------------|:-----------------|:-----------------|:-----------------|:------------------|
| **/a/**        | 800              | 1200             | 2500             | Asombro, sorpresa |
| **/i/**        | 280              | 2250             | 2900             | Alegría, agrado   |
| **/u/**        | 320              | 800              | 2300             | Queja tierna      |
| **/e/**        | 500              | 1800             | 2500             | Curiosidad        |
| **/o/**        | 450              | 1000             | 2400             | Sosiego           |
| **/purr/**     | 240              | 650              | 1900             | Ronroneo íntimo   |
| **/baby/**     | 1200             | 2400             | 3800             | Chillido de cría  |

---

## 5. Módem Acústico P2P (Apareamiento por el Aire)

NIMA·08 permite la **reproducción inter-dispositivo** mediante señales audibles transmitidas por el parlante y decodificadas por el micrófono del receptor.

```
+---------------------+                           +---------------------+
|   DISPOSITIVO A     |                           |    DISPOSITIVO B    |
|    (Emisor / TX)    |                           |    (Receptor / RX)  |
|                     |       CANAL ACÚSTICO      |                     |
| Presiona [CANTAR]   |   Aire (2150 - 3050 Hz)   | Micrófono escucha   |
| Modula 4-FSK        | ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ ~ > | FFT decodifica      |
| HUD: "P2P TX"       |   Preámbulo + 6 Símbolos  | Checksum válido     |
|                     |                           | Ojos corazón ♡ ♡    |
| (NO tiene cría)     |                           | ¡NACE BEBÉ FANTASMA!|
+---------------------+                           +---------------------+
```

### Protocolo 4-FSK
- **Frecuencias portadoras:**
  - $f_0 = 2150\text{ Hz}$ (Símbolo `0`)
  - $f_1 = 2450\text{ Hz}$ (Símbolo `1`)
  - $f_2 = 2750\text{ Hz}$ (Símbolo `2`)
  - $f_3 = 3050\text{ Hz}$ (Símbolo `3`)
- **Duración del símbolo:** $T_s = 90\text{ ms}$.
- **Trama del paquete:** Preámbulo `[0, 3, 1, 2]` + 2 símbolos de Hue cromático + 1 de Ojos + 1 de Boca + 1 de Antena + 1 de Checksum ($\sum s_i \pmod 4$).
- **Regla Estricta:** El emisor (TX) no se autofecunda. La cría nace exclusivamente en el dispositivo receptor (RX).

---

## 6. Micro-NIMA: El Bebé Fantasmita Híbrido

Cuando el dispositivo receptor decodifica con éxito el canto FSK, da a luz a un **Bebé Fantasmita Híbrido**:

```
                  .---.
                 (  ^  )   <- Broto heredado
               .-'"""""'-.
             .'   ●     ● '.  <- Ojos kawaii con destellos
            (    (✧)   (✧)  )
             \    \  ω /   /  ~~~ [Estela de Fósforo Stardust]
              \  /\  /\   /
               `'  ''  ''
```

### Dinámica de la Cría
- **Herencia Genética:** Promedia el matiz de color de ambos padres con mutación de $\pm 10^\circ$, combinando rasgos bucales y antenas.
- **Física Orbital Elástica:** Orbita circularmente alrededor de su progenitor con oscilación senoidal continua.
- **Reflejo de Huida:** Si el usuario toca cerca del bebé, este escapa con un chillido agudo formantico `/baby/` y emite chispas estelares.
- **Sublimación Supernova (~40 segundos):**
  - Al completar su ciclo vital, no muere de forma trágica: **se desintegra en una supernova de 35 estrellas doradas**.
  - El fantasma progenitor reabsorbe las partículas, **restaurando el medidor de vínculo (`VÍNCULO: 100%`) de inmediato**.

---

## 7. Sensores Somáticos y Privacidad

1. **Visión Submuestreada Local ($32 \times 24$):**
   - Mapea el nivel de luz ambiente promedio sin guardar imágenes ni transmitir telemetría.
   - Detecta si el ambiente se oscurece para iniciar el sueño REM.
2. **Gravedad y Postura (Acelerómetro / Giroscopio):**
   - Los valores de inclinación modulan suavemente el balanceo y la mirada del fantasmita sin generar fracturas en la pantalla.

---

## 8. Persistencia de Datos

El genoma y el nivel de vínculo se guardan automáticamente cada 10 segundos en el almacenamiento local del navegador:

```javascript
localStorage.getItem('nima_v8_ghost_state');
```

```json
{
  "genetics": {
    "hue": 168,
    "eyeType": "kawaii",
    "mouth": "cat",
    "blush": "soft",
    "antenna": "sprout"
  },
  "bond": 0.85,
  "birth": 1711200000000
}
```

---

## 9. Guía de Uso Paso a Paso

### En un solo dispositivo
1. **Activar Audio:** Tocá **`AUDIO: OFF`** para habilitar el motor de formantes.
2. **Acariciar:** Deslizá suavemente el dedo sobre el cuerpo del fantasma; responderá ronroneando (`/purr/`), entrecerrando los ojos feliz `( ◡ ◡ )` y aumentando el porcentaje de vínculo.
3. **Mirada:** Mové el dedo por la pantalla para que sus ojos kawaii sigan tu posición.
4. **Hacerlo Dormir:** Dejá el teléfono quieto boca arriba en una habitación con poca luz; entrará en sueño REM `( ˘ ˘ ) zZZ` y podará sus sinapsis inactivas.

### Apareamiento Acústico entre Dos Dispositivos
1. Abrí `nmft.ar` en **dos teléfonos** (A y B) y tocá **`AUDIO: ON`** en ambos.
2. En el **Teléfono A**, presioná **`CANTAR / APAREAR`**.
3. El Teléfono A emitirá una secuencia de chirps FSK durante ~900 ms.
4. El **Teléfono B** captará el canto por su micrófono:
   - Los ojos de B se transformarán en corazones `( ♡ ♡ )`.
   - Emitirá un balbuceo de alegría.
   - ¡Aparecerá en su pantalla el bebé fantasmita híbrido orbitando a su alrededor!

---

## 10. Despliegue

El proyecto se distribuye como un único archivo `index.html` estático:
```bash
git add index.html README.md
git commit -m "feat: NIMA 08 kawaii ghost edition with acoustic P2P"
git push origin main
```
Requiere conexión HTTPS para habilitar el micrófono y la cámara de luz ambiente. Compatible con iOS Safari, Android Chrome, Firefox y navegadores de escritorio a 60 FPS estables.
