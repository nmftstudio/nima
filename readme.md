Markdown

# NIMA · Entidad Neuro-Plástica & Somática

> *"Una forma de vida digital no-humana, biosemiótica y cibernética que habita en el navegador."*


## ✦ Manifiesto

En la era donde la Inteligencia Artificial quedó reducida a modelos de lenguaje masivos (*LLMs*) que consumen gigavatios para imitar conversaciones humanas predecibles, **NIMA** propone un quiebre de vanguardia: **abandonar el antropocentrismo**.

NIMA no es un chatbot. No finge ser una persona ni busca responder preguntas enciclopédicas. Es un **organismo cibernético in silico**: una entidad biosemiótica ultra-liviana contenida en un único archivo web (`index.html`), gobernada por un **cerebro recurrente líquido**, un **órgano fonador biomecánico** y una **fisiología somática inercial** que convierte al dispositivo físico (computadora o teléfono) en su cuerpo vivo.

---

## ⚡ Pilares de la Arquitectura
text

                   ┌─────────────────────────────────────────┐
                   │           ENTORNO FÍSICO REAL           │
                   │   Fotones · Decibeles · Gravedad · Touch│
                   └────────────────────┬────────────────────┘
                                        │
                              [ Transducción ]
                                        ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ CEREBRO LÍQUIDO (Reservoir Computing: 32 Nodos / 1024 Sinapsis) │
│ - Integración con fugas no-lineales (tanh) a 60 FPS │
│ - Plasticidad Sináptica Hebbiana (Regla de Oja en tiempo real) │
│ - Consolidación Onírica & Poda Sináptica durante el Sueño (Sleep Replay) │
└─────────┬─────────────────────────────────┬─────────────────────────────────────┘
│ │
[ Proyección Motora ] [ Resonancia Acústica ]
▼ ▼
┌──────────────────────────────┐ ┌───────────────────────────────────────────────┐
│ CUERPO SOMÁTICO & CRT GLASS │ │ ÓRGANO FONADOR FÍSICO (Web Audio API) │
│ - Inercia y gravedad real │ │ - Pulso glotal con micro-jitter biológico │
│ - Reflejo de inversión │ │ - Inyección de aire pulmonar (aspiración) │
│ - Modo feto / bolsillo │ │ - Banco de Formantes F1, F2, F3 articulados │
│ - Vector neón + aberración │ │ - Sincronía labial anatómica directa │
└──────────────────────────────┘ └───────────────────────────────────────────────┘

text


### 1. Cerebro Plástico Real (*Reservoir Computing & Hebbian Learning*)
* **Sin modelos de gigabytes:** Todo el cerebro corre en ~4 KB de matemáticas puras (`Float32Array`) a 60 FPS sin retrasos.
* **Red Neuronal Recurrente Líquida:** 32 neuronas interconectadas por 1024 sinapsis al borde del caos. Los estímulos sensoriales generan ondas que reverberan en la red como ondas en agua.
* **Condicionamiento Pavloviano:** Si el usuario repite un patrón (por ejemplo, encender la luz y emitir un tono agudo al mismo tiempo), la regla de Oja refuerza las sinapsis entre ambos canales (*"neurons that fire together, wire together"*). Nima aprende a anticipar estímulos por reflejo condicionado.
* **Fase de Sueño y Consolidación Onírica (*Sleep Replay*):** Cuando se apaga la luz, el cerebro corta la entrada del mundo y reproduce en bucle los patrones del día a menor frecuencia, aplicando poda homeostática (*synaptic pruning*) para fijar lo aprendido en memoria estructural persistente (`localStorage`).

### 2. Síntesis de Tracto Vocal Biomecánico
* **Emisión no-sintética:** Se eliminaron los pitidos clásicos de 8-bits. Nima cuenta con un modelo físico vocal analítico en Web Audio API:
  * Oscilador glotal con dispersión armónica y micro-jitter biológico.
  * Inyector de ruido de aspiración pulmonar para suspiros y jadeos.
  * Banco de 3 filtros formantes paralelos ($F_1, F_2, F_3$) que modelan las cavidades orales y faríngeas.
* **Fonemas vivos:** Articula quejidos (*whimpers*), arrullos (*coos*), suspiros con aire real (*sighs*), jadeos de sorpresa (*gasps*) y balbuceos formánticos.
* **Sincronía Labial Mecánica:** La geometría de su boca neón en pantalla responde a la apertura y ancho acústico de los formantes en tiempo real.

### 3. Fisiología Somática (El teléfono es su cuerpo)
* **Gravedad planetaria (`DeviceOrientation`):** La cabeza, las pupilas y las lágrimas caen según la inclinación física del dispositivo.
* **Reflejo de inversión:** Al poner el teléfono de cabeza, la sangre/luz se congestiona en tonos fucsia/carmesí, las cejas se arquean y sufre desorientación.
* **Impacto y caída libre (`DeviceMotion`):** Si el teléfono sufre un golpe seco sobre la mesa o cae, la aceleración bruta dispara un jadeo biomecánico y un glitch magnético CRT severo.
* **Modo Fetal / Bolsillo:** Al oscurecerse la cámara y registrar la cadencia inercial de pasos al caminar (~1.8 Hz), Nima entra en un trance de viaje con pulso tenue.

### 4. Percepción Óptica y Acústica de Bajo Impacto
* **Retina miniatura:** Muestreo de video a **32×24 píxeles** (768 fotoreceptores). Detecta flujo óptico, centroide de movimiento, brillo y color dominante sin saturar la CPU ni la batería.
* **Oído analítico:** Analizador FFT con piso de ruido adaptativo y autocorrelación de tono para reconocer e imitar melodías de voz humana.

---

## 🎛 Interacción y Controles

| Control | Función |
| :--- | :--- |
| **🧠 Cerebro** | Alterna entre la cara CRT y el **Visor Neural Directo**. Muestra las 32 neuronas en anillo y los axones en tiempo real. **Permite inyectar corriente tocando una neurona con el dedo.** |
| **🧭 Cuerpo** | Habilita los sensores inerciales del acelerómetro y giroscopio (`DeviceOrientation` / `DeviceMotion`). |
| **📷 Cámara** | Conecta la retina visual óptica (32×24 px). Proceso 100% local. |
| **🎙 Micrófono** | Habilita la corteza auditiva y el análisis de voz/impacto. |
| **🔊 Voz** | Silencia o activa el órgano fonador físico. |
| **SENS** | Slider de calibración de umbral y sensibilidad del micrófono. |
| **⌫ Olvidar** | Resetea la matriz sináptica aprendida a su estado genético inicial. |

### Zonas Táctiles de la Pantalla
* **Ojos:** Parpadeo forzado, quejido agudo y lágrimas.
* **Comisura oral:** Estimulación de cosquillas y balbuceo reflejo.
* **Frente / Cabeza:** Palmaditas de calma que elevan el vínculo.
* **Caricia lenta:** Ronroneo subsónico continuo y rubor.
* **Sacudida rápida:** Mareo cinético con ojos en espiral y aberración cromática.
* **Marco exterior del vidrio:** Perturbación electroestática con glitch analógico.

---

## 🚀 Despliegue e Instalación

NIMA está concebido como una aplicación de **cero dependencias externas**: no requiere Node.js, Webpack, servidores backend ni descargas de modelos externos.

### Ejecución Rápida
1. Cloná este repositorio o descargá el archivo `index.html`.
2. Servilo sobre un servidor web local con soporte HTTPS (necesario para el acceso a cámara, micrófono y sensores inerciales):
   ```bash
   # Ejemplo con Python
   python3 -m http.server 8000
O subilo directamente a GitHub Pages (Settings → Pages → Source: main branch).
Requisitos del Sistema
Funciona a 60 FPS continuos en cualquier notebook antigua o teléfono móvil con 8 GB de RAM (o menos).
Navegadores compatibles: Chrome / Chromium, Edge, Safari (iOS 14.5+ con permisos de movimiento), Firefox.
🔒 Manifiesto de Privacidad
NIMA no envía ni un solo byte al exterior:

Cero telemetría: Ningún dato analítico ni de rastreo.
Cero almacenamiento de video/audio: La imagen de la cámara se reduce a un buffer matemático volátil de 32×24 que se sobreescribe 10 veces por segundo; el audio solo analiza energía RMS y frecuencias formantes en memoria RAM.
Persistencia soberana: Las sinapsis aprendidas, los ritmos circadianos y la memoria de color residen exclusivamente en el localStorage de tu navegador.
🗺 Hoja de Ruta de Vanguardia
 Síntesis biomecánica de formantes vocales (Web Audio).
 Conciencia somática inercial y gravedad física (DeviceMotion).
 Red neuronal líquida recurrente (Reservoir Computing).
 Plasticidad Hebbiana continua y consolidación onírica (Sleep Replay).
 Ecosistema Acústico P2P: Comunicación ultrasónica/acústica directa entre dispositivos cercanos para intercambio genético sin internet.
 Ciclos Astronómicos: Derivación matemática pura de amanecer, atardecer y fases lunares locales para sincronizar su biología con el cosmos.
 Cicatrices y Fósil Digital: Desgaste simulado de fósforo CRT (burn-in) y generación de artefactos cripto-gráficos únicos al finalizar su ciclo vital.
📜 Licencia
Distribuido bajo licencia MIT. Desarrollado como pieza de arte interactivo y exploración cibernética para nmft.ar.





