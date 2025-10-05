
## 📐 Visión General

Nuestro sistema integra tres componentes principales en un pipeline de comunicación bidireccional entre el cerebro humano y ChatGPT.

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Cerebro del    │ ───▶ │   Sistema BCI    │ ───▶ │    ChatGPT      │
│    Usuario      │      │  (Procesamiento) │      │   (OpenAI API)  │
└─────────────────┘      └──────────────────┘      └─────────────────┘
        ▲                         │                          │
        │                         │                          │
        └─────────────────────────┴──────────────────────────┘
                        Feedback Visual/Auditivo
```

## 🧩 Componentes del Sistema

### 1. Módulo de Adquisición (Hardware)

#### Unicorn Hybrid Black
- **Fabricante**: g.tec medical engineering (NeuroTech)
- **Canales**: 8 canales EEG + sensores opcionales
- **Frecuencia de muestreo**: 250 Hz
- **Resolución**: 24-bit
- **Conectividad**: Bluetooth / USB

#### Configuración de Electrodos

```
Posiciones según Sistema 10-20:

        Fz (Frontal)
         |
    F3 --+-- F4
         |
    C3 --Cz-- C4  (Central)
         |
    P3 --Pz-- P4  (Parietal) ← Óptimo para P300
         |
        Oz (Occipital)
```

**Electrodos Utilizados:**
- **Pz**: Principal (mayor amplitud de P300)
- **Cz**: Complementario
- **Fz**: Detección de artefactos
- **P3, P4**: Procesamiento lateral
- **Oz**: Validación de estímulos visuales

### 2. Módulo de Procesamiento (Software)

#### 2.1 Capa de Adquisición

**Tecnología**: Unicorn Python SDK

```python
# Pseudo-código simplificado
import UnicornPy

# Inicialización del dispositivo
device = UnicornPy.Unicorn()
device.Open(SERIAL_NUMBER)

# Configuración de adquisición
config = device.GetConfiguration()
config.SamplingRate = 250  # Hz
config.Channels = 8

# Stream continuo de datos
while running:
    data = device.GetData(FRAME_LENGTH)
    process_data(data)
```

#### 2.2 Capa de Preprocesamiento

**Pipeline de Limpieza:**

```
Señal Raw (250 Hz)
    ↓
[1] Filtro Pasa-Banda: 0.1 - 30 Hz
    ↓
[2] Filtro Notch: 50/60 Hz (elimina interferencia eléctrica)
    ↓
[3] Re-referenciación: Promedio común (CAR)
    ↓
[4] Detección de artefactos (parpadeos, movimientos)
    ↓
Señal Limpia
```

**Bibliotecas utilizadas:**
- `scipy.signal` para filtros
- `numpy` para operaciones matriciales
- `mne` para análisis avanzado (opcional)

#### 2.3 Capa de Detección de Eventos

**Sincronización con Estímulos Visuales:**

```python
class EventDetector:
    def __init__(self):
        self.event_buffer = []
        self.timestamps = []
    
    def on_stimulus_presentation(self, stimulus_id, timestamp):
        """Marca cuándo se presenta cada estímulo"""
        self.event_buffer.append({
            'id': stimulus_id,
            'time': timestamp,
            'type': 'stimulus'
        })
    
    def extract_epochs(self, eeg_data):
        """Extrae ventanas de -200ms a +800ms de cada estímulo"""
        epochs = []
        for event in self.event_buffer:
            start = event['time'] - 0.2  # 200ms antes
            end = event['time'] + 0.8    # 800ms después
            epoch = eeg_data[start:end]
            epochs.append(epoch)
        return epochs
```

#### 2.4 Capa de Clasificación P300

**Detector de P300:**

```python
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis

class P300Classifier:
    def __init__(self):
        self.model = LinearDiscriminantAnalysis()
        self.is_trained = False
    
    def train(self, epochs_target, epochs_nontarget):
        """Entrena con ejemplos de P300 y no-P300"""
        X = np.concatenate([epochs_target, epochs_nontarget])
        y = [1]*len(epochs_target) + [0]*len(epochs_nontarget)
        
        # Extracción de características
        features = self.extract_features(X)
        
        # Entrenamiento
        self.model.fit(features, y)
        self.is_trained = True
    
    def predict(self, epoch):
        """Predice si una época contiene P300"""
        features = self.extract_features([epoch])
        probability = self.model.predict_proba(features)[0][1]
        return probability > 0.7  # Umbral de decisión
    
    def extract_features(self, epochs):
        """Características: amplitud en ventana 250-450ms"""
        features = []
        for epoch in epochs:
            # Área bajo la curva en ventana crítica
            p300_window = epoch[62:112]  # 250-450ms @ 250Hz
            feature = np.mean(p300_window, axis=0)
            features.append(feature)
        return np.array(features)
```

### 3. Módulo de Interfaz Visual

#### Sistema de Presentación de Estímulos

**Tecnología**: PyGame / PsychoPy

```python
import pygame

class VisualInterface:
    def __init__(self):
        self.screen = pygame.display.set_mode((1920, 1080))
        self.options = []
        self.flash_duration = 100  # ms
        self.isi = 150  # Inter-stimulus interval
    
    def create_menu(self, options):
        """Crea menú de opciones"""
        self.options = options
        self.render_options()
    
    def flash_option(self, option_index):
        """Destaca una opción brevemente"""
        # Cambiar color/brillo
        self.highlight(option_index)
        pygame.time.wait(self.flash_duration)
        self.unhighlight(option_index)
        pygame.time.wait(self.isi)
    
    def oddball_sequence(self):
        """Presenta secuencia aleatoria de estímulos"""
        sequence = list(range(len(self.options))) * 10
        random.shuffle(sequence)
        
        for idx in sequence:
            self.flash_option(idx)
            yield idx  # Retorna índice para sincronización
```

**Diseño de Interfaz:**

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│           CONECTA TU CEREBRO A CHATGPT             │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐│
│  │  Preguntar  │  │   Generar   │  │  Continuar  ││
│  └─────────────┘  └─────────────┘  └─────────────┘│
│                                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐│
│  │   Repetir   │  │ Configurar  │  │    Salir    ││
│  └─────────────┘  └─────────────┘  └─────────────┘│
│                                                     │
│  Estado: Esperando selección...                    │
│  Confianza: ████████░░ 80%                         │
└─────────────────────────────────────────────────────┘
```

### 4. Módulo de Integración con ChatGPT

#### Cliente de OpenAI API

```python
import openai
from typing import List, Dict

class ChatGPTBridge:
    def __init__(self, api_key: str):
        openai.api_key = api_key
        self.conversation_history = []
        self.max_tokens = 150
    
    def send_brain_command(self, command: str) -> str:
        """Envía comando del cerebro a ChatGPT"""
        
        # Agregar contexto especial
        system_message = {
            "role": "system",
            "content": "Eres un asistente que se comunica con "
                      "un usuario mediante interfaz cerebro-computadora. "
                      "Responde de forma clara y concisa."
        }
        
        # Construir mensaje
        user_message = {
            "role": "user",
            "content": command
        }
        
        messages = [system_message] + self.conversation_history + [user_message]
        
        # Llamada a API
        response = openai.ChatCompletion.create(
            model="gpt-4",
            messages=messages,
            max_tokens=self.max_tokens,
            temperature=0.7
        )
        
        # Extraer respuesta
        assistant_reply = response.choices[0].message.content
        
        # Actualizar historial
        self.conversation_history.append(user_message)
        self.conversation_history.append({
            "role": "assistant",
            "content": assistant_reply
        })
        
        return assistant_reply
    
    def format_for_speech(self, text: str) -> str:
        """Prepara texto para síntesis de voz"""
        # Simplificar para lectura
        text = text.replace('\n', '. ')
        text = text[:500]  # Limitar longitud
        return text
```

### 5. Módulo de Feedback

#### Sistema de Text-to-Speech (TTS)

```python
import pyttsx3

class FeedbackSystem:
    def __init__(self):
        self.tts_engine = pyttsx3.init()
        self.tts_engine.setProperty('rate', 150)  # Palabras por minuto
        self.tts_engine.setProperty('volume', 0.9)
    
    def speak(self, text: str):
        """Lee respuesta de ChatGPT en voz alta"""
        self.tts_engine.say(text)
        self.tts_engine.runAndWait()
    
    def visual_feedback(self, message: str, color='green'):
        """Muestra confirmación visual"""
        # Renderizar en pantalla
        pass
    
    def haptic_feedback(self):
        """Feedback táctil (si hay dispositivo disponible)"""
        # Vibración o señal táctil
        pass
```

## 🔄 Flujo de Datos Completo

### Ciclo de Interacción

```
1. CAPTURA
   ┌─────────────────────────────────────┐
   │ Cerebro → Unicorn → Buffer (250Hz) │
   └─────────────────────────────────────┘
                    ↓
2. PROCESAMIENTO
   ┌─────────────────────────────────────┐
   │ Filtrado → Segmentación → Limpieza │
   └─────────────────────────────────────┘
                    ↓
3. PRESENTACIÓN DE ESTÍMULOS
   ┌─────────────────────────────────────┐
   │ Opciones parpadean en pantalla      │
   │ Usuario mira opción deseada         │
   └─────────────────────────────────────┘
                    ↓
4. DETECCIÓN
   ┌─────────────────────────────────────┐
   │ ¿Hay P300 cuando parpadea opción?  │
   │ Clasificador → Decisión             │
   └─────────────────────────────────────┘
                    ↓
5. COMUNICACIÓN CON IA
   ┌─────────────────────────────────────┐
   │ Comando → OpenAI API → Respuesta   │
   └─────────────────────────────────────┘
                    ↓
6. FEEDBACK
   ┌─────────────────────────────────────┐
   │ TTS lee respuesta + Visual display  │
   └─────────────────────────────────────┘
                    ↓
              [Reiniciar ciclo]
```

## ⚙️ Arquitectura de Software

### Estructura de Módulos

```
brain_chatgpt/
│
├── acquisition/
│   ├── __init__.py
│   ├── unicorn_device.py      # Interfaz con hardware
│   └── stream_manager.py      # Gestión de datos en tiempo real
│
├── processing/
│   ├── __init__.py
│   ├── filters.py             # Filtros de señal
│   ├── artifact_detection.py # Limpieza de señales
│   ├── event_detector.py     # Sincronización con estímulos
│   └── feature_extraction.py # Características para ML
│
├── classification/
│   ├── __init__.py
│   ├── p300_classifier.py    # Modelo de clasificación
│   ├── calibration.py        # Entrenamiento del modelo
│   └── models/               # Modelos pre-entrenados
│
├── interface/
│   ├── __init__.py
│   ├── visual_stimuli.py     # Presentación de estímulos
│   ├── menu_system.py        # Sistema de navegación
│   └── feedback.py           # TTS y feedback visual
│
├── ai_integration/
│   ├── __init__.py
│   ├── chatgpt_bridge.py     # Cliente de OpenAI
│   ├── command_parser.py     # Interpretación de selecciones
│   └── response_handler.py   # Procesamiento de respuestas
│
├── utils/
│   ├── __init__.py
│   ├── config.py             # Configuración global
│   ├── logger.py             # Sistema de logs
│   └── data_recorder.py      # Grabación para análisis
│
└── main.py                    # Punto de entrada principal
```

### Patrón de Diseño: Event-Driven

```python
from typing import Callable, Dict, List

class EventBus:
    """Sistema central de comunicación entre módulos"""
    
    def __init__(self):
        self.listeners: Dict[str, List[Callable]] = {}
    
    def subscribe(self, event_type: str, callback: Callable):
        """Registra un listener para un evento"""
        if event_type not in self.listeners:
            self.listeners[event_type] = []
        self.listeners[event_type].append(callback)
    
    def publish(self, event_type: str, data: any):
        """Publica un evento a todos los listeners"""
        if event_type in self.listeners:
            for callback in self.listeners[event_type]:
                callback(data)

# Uso
bus = EventBus()

# Módulo de adquisición publica datos
def on_new_eeg_data(data):
    bus.publish('eeg_data', data)

# Módulo de procesamiento escucha
def process_eeg(data):
    filtered = apply_filters(data)
    bus.publish('filtered_data', filtered)

bus.subscribe('eeg_data', process_eeg)
```

## 🔐 Seguridad y Privacidad

### Protección de Datos Cerebrales

```python
class PrivacyManager:
    def __init__(self):
        self.anonymization_key = generate_key()
    
    def anonymize_data(self, eeg_data):
        """Anonimiza datos antes de almacenar o transmitir"""
        # No guarda datos personales identificables
        # Solo patrones necesarios para funcionamiento
        return anonymized_data
    
    def secure_api_call(self, command):
        """Asegura que comandos no contengan info sensible"""
        # Filtra datos personales antes de enviar a OpenAI
        safe_command = self.filter_sensitive_info(command)
        return safe_command
```

### Consideraciones Éticas

- ✅ Datos cerebrales no se almacenan sin consentimiento
- ✅ Comunicación con API cifrada (HTTPS)
- ✅ Usuario puede pausar/detener en cualquier momento
- ✅ No se comparten datos con terceros
- ✅ Opción de modo offline (sin API)

## 📊 Monitoreo y Diagnóstico

### Sistema de Métricas en Tiempo Real

```python
class SystemMonitor:
    def __init__(self):
        self.metrics = {
            'signal_quality': [],
            'classification_confidence': [],
            'response_time': [],
            'errors': []
        }
    
    def check_signal_quality(self, eeg_data):
        """Evalúa calidad de señal EEG"""
        snr = calculate_snr(eeg_data)
        impedance = check_electrode_impedance()
        
        if snr < THRESHOLD_SNR:
            self.alert("Señal débil - verificar electrodos")
        
        return {'snr': snr, 'impedance': impedance}
    
    def log_interaction(self, command, response, confidence):
        """Registra cada interacción para análisis"""
        self.metrics['classification_confidence'].append(confidence)
        
        if confidence < 0.6:
            self.alert("Baja confianza - considerar recalibración")
```

## 🚀 Optimizaciones

### Performance

1. **Procesamiento paralelo**: Usar threading para captura y procesamiento
2. **Buffer circular**: Gestión eficiente de memoria para stream continuo
3. **Cache de modelos**: Predicciones más rápidas
4. **Compresión de datos**: Reducir latencia en transmisión

### Experiencia de Usuario

1. **Predicción de intención**: Reducir selecciones necesarias
2. **Adaptación dinámica**: Ajustar umbrales según desempeño
3. **Comandos frecuentes**: Acceso rápido a acciones comunes
4. **Sistema de deshacer**: Permitir corrección de errores

## 🧪 Modo de Desarrollo/Debug

```python
class DebugMode:
    def __init__(self):
        self.recording = True
        self.visualize_signals = True
    
    def real_time_plot(self, eeg_data):
        """Muestra señales en tiempo real"""
        # Gráficas de cada canal
        # Marcadores de eventos
        # Predicciones del clasificador
        pass
    
    def save_session(self):
        """Guarda sesión completa para análisis offline"""
        # EEG raw data
        # Eventos/timestamps
        # Predicciones y decisiones
        # Metadata (configuración, usuario, etc.)
        pass
```

---

**Próximo:** [[Implementación Técnica](https://claude.ai/chat/Implementaci%C3%B3n-T%C3%A9cnica)](Implementación-Técnica) - Código detallado y ejemplos prácticos