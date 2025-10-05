## 🛠️ Configuración del Entorno

### Requisitos del Sistema

#### Hardware Mínimo
- **CPU**: Intel Core i5 o equivalente (4 núcleos)
- **RAM**: 8 GB (16 GB recomendado)
- **GPU**: No requerida (opcional para deep learning)
- **Puertos**: USB 3.0 o Bluetooth 4.0+
- **Pantalla**: 1920x1080, tasa de refresco ≥60Hz

#### Software
- **OS**: Windows 10/11, Linux (Ubuntu 20.04+), macOS 10.15+
- **Python**: 3.8 - 3.11
- **Drivers**: Unicorn Hybrid Black drivers instalados

### Instalación de Dependencias

```bash
# Crear entorno virtual
python -m venv brain_chatgpt_env
source brain_chatgpt_env/bin/activate  # Linux/Mac
# brain_chatgpt_env\Scripts\activate  # Windows

# Instalar dependencias principales
pip install --upgrade pip
pip install -r requirements.txt
```

**requirements.txt:**
```
# Procesamiento de señales
numpy>=1.21.0
scipy>=1.7.0
mne>=1.0.0

# Machine Learning
scikit-learn>=1.0.0
joblib>=1.1.0

# Interfaz gráfica
pygame>=2.1.0
# O alternativa: psychopy>=2022.1.0

# OpenAI Integration
openai>=0.27.0
python-dotenv>=0.19.0

# Text-to-Speech
pyttsx3>=2.90

# Unicorn SDK (instalación especial)
# Seguir instrucciones en: https://www.unicorn-bi.com/downloads

# Utilidades
pandas>=1.3.0
matplotlib>=3.5.0
```

### Instalación del Unicorn SDK

```bash
# Descargar desde sitio oficial de g.tec
# https://www.unicorn-bi.com/downloads

# Linux
cd UnicornPy
sudo python setup.py install

# Verificar instalación
python -c "import UnicornPy; print('SDK instalado correctamente')"
```

## 📝 Código Principal

### 1. Configuración Inicial

**config.py:**
```python
import os
from dataclasses import dataclass
from typing import List

@dataclass
class EEGConfig:
    """Configuración de adquisición EEG"""
    sampling_rate: int = 250  # Hz
    num_channels: int = 8
    buffer_length: int = 250  # muestras (1 segundo)
    
    # Posiciones de electrodos (según Sistema 10-20)
    channel_names: List[str] = None
    
    def __post_init__(self):
        if self.channel_names is None:
            self.channel_names = ['Fz', 'C3', 'Cz', 'C4', 
                                   'P3', 'Pz', 'P4', 'Oz']

@dataclass
class FilterConfig:
    """Configuración de filtros"""
    lowcut: float = 0.1   # Hz
    highcut: float = 30.0  # Hz
    notch_freq: float = 50.0  # Hz (60.0 para USA)
    notch_quality: float = 30.0

@dataclass
class P300Config:
    """Configuración de detección P300"""
    epoch_start: float = -0.2  # segundos antes del estímulo
    epoch_end: float = 0.8     # segundos después del estímulo
    p300_window_start: int = 250  # ms
    p300_window_end: int = 450    # ms
    classification_threshold: float = 0.7
    repetitions_per_stimulus: int = 5

@dataclass
class InterfaceConfig:
    """Configuración de interfaz visual"""
    screen_width: int = 1920
    screen_height: int = 1080
    flash_duration: int = 100  # ms
    inter_stimulus_interval: int = 150  # ms
    fixation_duration: int = 3000  # ms (3 segundos)
    
    # Colores
    bg_color: tuple = (20, 20, 30)
    text_color: tuple = (255, 255, 255)
    flash_color: tuple = (100, 200, 255)
    selected_color: tuple = (50, 255, 100)

@dataclass
class ChatGPTConfig:
    """Configuración de OpenAI"""
    api_key: str = os.getenv('OPENAI_API_KEY', '')
    model: str = 'gpt-4'
    max_tokens: int = 150
    temperature: float = 0.7
    system_prompt: str = (
        "Eres un asistente que se comunica con un usuario "
        "mediante interfaz cerebro-computadora. Responde de "
        "forma clara, concisa y empática."
    )

# Configuración global
config = {
    'eeg': EEGConfig(),
    'filter': FilterConfig(),
    'p300': P300Config(),
    'interface': InterfaceConfig(),
    'chatgpt': ChatGPTConfig()
}
```

### 2. Adquisición de Datos

**unicorn_device.py:**
```python
import UnicornPy
import numpy as np
from threading import Thread, Event
from queue import Queue
import logging

class UnicornDevice:
    """Interfaz con el dispositivo Unicorn Hybrid Black"""
    
    def __init__(self, config: EEGConfig):
        self.config = config
        self.device = None
        self.is_running = Event()
        self.data_queue = Queue(maxsize=100)
        self.acquisition_thread = None
        
        logging.basicConfig(level=logging.INFO)
        self.logger = logging.getLogger(__name__)
    
    def connect(self, serial_number: str = None):
        """Conecta con el dispositivo Unicorn"""
        try:
            # Obtener dispositivos disponibles
            device_list = UnicornPy.GetAvailableDevices(True)
            
            if len(device_list) == 0:
                raise RuntimeError("No se encontró ningún dispositivo Unicorn")
            
            # Usar el primero disponible si no se especifica
            if serial_number is None:
                serial_number = device_list[0]
            
            self.logger.info(f"Conectando a dispositivo: {serial_number}")
            
            # Abrir dispositivo
            self.device = UnicornPy.Unicorn(serial_number)
            
            # Configurar
            self.device.StartAcquisition(False)
            
            self.logger.info("Dispositivo conectado exitosamente")
            return True
            
        except Exception as e:
            self.logger.error(f"Error al conectar: {e}")
            return False
    
    def start_acquisition(self):
        """Inicia la adquisición de datos en un thread separado"""
        if self.device is None:
            raise RuntimeError("Dispositivo no conectado")
        
        self.is_running.set()
        self.acquisition_thread = Thread(target=self._acquisition_loop)
        self.acquisition_thread.start()
        self.logger.info("Adquisición iniciada")
    
    def _acquisition_loop(self):
        """Loop de adquisición continua"""
        # Calcular tamaño de frame
        frame_length = self.config.buffer_length
        number_of_acquired_channels = self.device.GetNumberOfAcquiredChannels()
        
        # Buffer para datos
        receive_buffer = np.zeros((frame_length, number_of_acquired_channels))
        
        while self.is_running.is_set():
            try:
                # Obtener datos
                self.device.GetData(frame_length, receive_buffer, frame_length)
                
                # Extraer solo canales EEG (primeros 8)
                eeg_data = receive_buffer[:, :self.config.num_channels].copy()
                
                # Timestamp
                timestamp = self.device.GetTimestamp()
                
                # Poner en cola
                if not self.data_queue.full():
                    self.data_queue.put({
                        'data': eeg_data,
                        'timestamp': timestamp
                    })
                else:
                    self.logger.warning("Buffer lleno, descartando datos")
                    
            except Exception as e:
                self.logger.error(f"Error en adquisición: {e}")
                break
    
    def get_data(self, timeout=1.0):
        """Obtiene datos del buffer"""
        try:
            return self.data_queue.get(timeout=timeout)
        except:
            return None
    
    def stop_acquisition(self):
        """Detiene la adquisición"""
        self.is_running.clear()
        if self.acquisition_thread:
            self.acquisition_thread.join(timeout=2.0)
        self.logger.info("Adquisición detenida")
    
    def disconnect(self):
        """Desconecta el dispositivo"""
        if self.device:
            try:
                self.device.StopAcquisition()
                del self.device
                self.device = None
                self.logger.info("Dispositivo desconectado")
            except Exception as e:
                self.logger.error(f"Error al desconectar: {e}")
    
    def __enter__(self):
        """Context manager support"""
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """Context manager cleanup"""
        self.stop_acquisition()
        self.disconnect()
```

### 3. Procesamiento de Señales

**filters.py:**
```python
import numpy as np
from scipy import signal
from scipy.signal import butter, filtfilt, iirnotch

class SignalProcessor:
    """Procesamiento y filtrado de señales EEG"""
    
    def __init__(self, config: FilterConfig, sampling_rate: int):
        self.config = config
        self.fs = sampling_rate
        
        # Diseñar filtros
        self._design_filters()
    
    def _design_filters(self):
        """Diseña los filtros digitales"""
        # Filtro pasa-banda
        nyquist = self.fs / 2
        low = self.config.lowcut / nyquist
        high = self.config.highcut / nyquist
        
        self.b_band, self.a_band = butter(4, [low, high], btype='band')
        
        # Filtro notch (50/60 Hz)
        self.b_notch, self.a_notch = iirnotch(
            self.config.notch_freq,
            self.config.notch_quality,
            self.fs
        )
    
    def apply_bandpass(self, data: np.ndarray) -> np.ndarray:
        """Aplica filtro pasa-banda"""
        # Procesar cada canal
        filtered = np.zeros_like(data)
        for ch in range(data.shape[1]):
            filtered[:, ch] = filtfilt(self.b_band, self.a_band, data[:, ch])
        return filtered
    
    def apply_notch(self, data: np.ndarray) -> np.ndarray:
        """Aplica filtro notch"""
        filtered = np.zeros_like(data)
        for ch in range(data.shape[1]):
            filtered[:, ch] = filtfilt(self.b_notch, self.a_notch, data[:, ch])
        return filtered
    
    def apply_car(self, data: np.ndarray) -> np.ndarray:
        """
        Common Average Reference (CAR)
        Re-referencia restando el promedio de todos los canales
        """
        mean_signal = np.mean(data, axis=1, keepdims=True)
        return data - mean_signal
    
    def process_pipeline(self, data: np.ndarray) -> np.ndarray:
        """Pipeline completo de procesamiento"""
        # 1. Filtro pasa-banda
        data = self.apply_bandpass(data)
        
        # 2. Filtro notch
        data = self.apply_notch(data)
        
        # 3. Common Average Reference
        data = self.apply_car(data)
        
        return data
    
    def detect_artifacts(self, data: np.ndarray, threshold: float = 100.0) -> bool:
        """
        Detecta artefactos (parpadeos, movimientos)
        Retorna True si se detecta artefacto
        """
        # Método simple: detectar amplitudes excesivas
        max_amplitude = np.max(np.abs(data))
        
        if max_amplitude > threshold:
            return True
        
        # Detectar cambios bruscos (derivada)
        diff = np.diff(data, axis=0)
        max_diff = np.max(np.abs(diff))
        
        if max_diff > threshold / 2:
            return True
        
        return False
```

### 4. Extracción de Épocas

**event_detector.py:**
```python
import numpy as np
from collections import deque
from datetime import datetime

class EventDetector:
    """Gestiona eventos y extracción de épocas"""
    
    def __init__(self, config: P300Config, sampling_rate: int):
        self.config = config
        self.fs = sampling_rate
        
        # Calcular tamaños de época en samples
        self.epoch_samples_before = int(abs(config.epoch_start) * self.fs)
        self.epoch_samples_after = int(config.epoch_end * self.fs)
        self.epoch_length = self.epoch_samples_before + self.epoch_samples_after
        
        # Buffer circular para datos continuos
        buffer_size = self.epoch_length * 2
        self.data_buffer = deque(maxlen=buffer_size)
        
        # Lista de eventos pendientes
        self.events = []
    
    def add_data(self, data: np.ndarray):
        """Agrega datos nuevos al buffer"""
        for sample in data:
            self.data_buffer.append(sample)
    
    def mark_event(self, event_type: str, event_id: int):
        """
        Marca un evento (estímulo presentado)
        
        Args:
            event_type: 'target' o 'nontarget'
            event_id: ID del estímulo
        """
        event = {
            'type': event_type,
            'id': event_id,
            'timestamp': datetime.now(),
            'buffer_position': len(self.data_buffer)
        }
        self.events.append(event)
    
    def extract_epoch(self, event: dict) -> np.ndarray:
        """
        Extrae época alrededor de un evento
        
        Returns:
            Array de forma (epoch_length, num_channels)
        """
        # Posición del evento en el buffer
        event_pos = event['buffer_position']
        
        # Calcular índices
        start_idx = event_pos - self.epoch_samples_before
        end_idx = event_pos + self.epoch_samples_after
        
        # Verificar que hay suficientes datos
        if start_idx < 0 or end_idx > len(self.data_buffer):
            return None
        
        # Extraer época
        epoch = np.array(list(self.data_buffer)[start_idx:end_idx])
        
        return epoch
    
    def extract_all_pending_epochs(self):
        """
        Extrae todas las épocas de eventos pendientes
        
        Returns:
            Dict con 'target' y 'nontarget' epochs
        """
        epochs = {'target': [], 'nontarget': []}
        
        for event in self.events:
            epoch = self.extract_epoch(event)
            
            if epoch is not None:
                epochs[event['type']].append(epoch)
        
        # Limpiar eventos procesados
        self.events.clear()
        
        return epochs
    
    def baseline_correction(self, epoch: np.ndarray) -> np.ndarray:
        """
        Corrección de línea base
        Resta el promedio de la ventana pre-estímulo
        """
        baseline = epoch[:self.epoch_samples_before, :]
        baseline_mean = np.mean(baseline, axis=0, keepdims=True)
        
        return epoch - baseline_mean
```
