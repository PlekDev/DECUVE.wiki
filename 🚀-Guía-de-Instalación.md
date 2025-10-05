
## 📋 Pre-requisitos

### Hardware Necesario

#### Esencial
- ✅ **Unicorn Hybrid Black** (o dispositivo EEG compatible)
- ✅ **Computadora**: 
  - CPU: Intel i5 o superior (4+ núcleos)
  - RAM: 8 GB mínimo (16 GB recomendado)
  - Almacenamiento: 5 GB libres
  - SO: Windows 10/11, Ubuntu 20.04+, o macOS 10.15+
- ✅ **Conexión a internet**: Para OpenAI API

#### Recomendado
- 🔊 Altavoces o audífonos (para TTS)
- 🖥️ Monitor: Mínimo 1920x1080, 60Hz+
- 🪑 Silla cómoda con soporte para cabeza
- 📷 Webcam (opcional, para monitoreo de usuario)

### Software Base

```bash
# Verificar versión de Python (3.8-3.11)
python --version

# Verificar pip
pip --version

# Git (para clonar repositorio)
git --version
```

## 📥 Instalación Paso a Paso

### Paso 1: Clonar el Repositorio

```bash
# Clonar proyecto
git clone https://github.com/tu-usuario/connect-brain-chatgpt.git
cd connect-brain-chatgpt

# Verificar contenido
ls -la
```

### Paso 2: Crear Entorno Virtual

#### Linux/macOS
```bash
# Crear entorno
python3 -m venv venv

# Activar
source venv/bin/activate

# Verificar
which python  # Debe mostrar path del venv
```

#### Windows
```cmd
# Crear entorno
python -m venv venv

# Activar
venv\Scripts\activate

# Verificar
where python  # Debe mostrar path del venv
```

### Paso 3: Instalar Dependencias Python

```bash
# Actualizar pip
pip install --upgrade pip setuptools wheel

# Instalar dependencias del proyecto
pip install -r requirements.txt

# Verificar instalación
pip list
```

**Si hay errores**, instalar dependencias manualmente:

```bash
# Procesamiento científico
pip install numpy scipy pandas matplotlib

# Machine Learning
pip install scikit-learn joblib

# Procesamiento de señales
pip install mne

# Interfaz gráfica (elegir una)
pip install pygame  # Recomendado para principiantes
# O alternativa:
# pip install psychopy

# OpenAI
pip install openai python-dotenv

# Text-to-Speech
pip install pyttsx3

# Utilidades
pip install tqdm colorama
```

### Paso 4: Instalar Unicorn SDK

#### Descargar SDK

1. Ir a: https://www.unicorn-bi.com/downloads
2. Descargar "Unicorn Python API" para tu sistema operativo
3. Descomprimir archivo

#### Instalación en Windows

```cmd
# Navegar a carpeta descomprimida
cd UnicornPy

# Instalar
python setup.py install

# Verificar
python -c "import UnicornPy; print('SDK instalado correctamente')"
```

#### Instalación en Linux

```bash
# Instalar dependencias del sistema
sudo apt-get update
sudo apt-get install libbluetooth-dev

# Navegar a carpeta
cd UnicornPy

# Instalar
sudo python3 setup.py install

# Configurar permisos Bluetooth
sudo usermod -a -G bluetooth $USER
# Cerrar sesión y volver a entrar

# Verificar
python -c "import UnicornPy; print('SDK instalado correctamente')"
```

#### Instalación en macOS

```bash
# Instalar Homebrew si no lo tienes
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Instalar dependencias
brew install libusb

# Navegar a carpeta
cd UnicornPy

# Instalar
sudo python3 setup.py install

# Verificar
python -c "import UnicornPy; print('SDK instalado correctamente')"
```

### Paso 5: Configurar OpenAI API

#### Obtener API Key

1. Crear cuenta en: https://platform.openai.com/signup
2. Ir a: https://platform.openai.com/api-keys
3. Crear nueva API key
4. **Guardar la key** (solo se muestra una vez)

#### Configurar Variables de Entorno

**Crear archivo `.env` en la raíz del proyecto:**

```bash
# Crear archivo
touch .env  # Linux/Mac
# O: type nul > .env  # Windows

# Editar con tu editor favorito
nano .env  # O: code .env, vim .env, etc.
```

**Contenido de `.env`:**

```env
# OpenAI Configuration
OPENAI_API_KEY=tu-api-key-aqui
OPENAI_MODEL=gpt-4
OPENAI_MAX_TOKENS=150
OPENAI_TEMPERATURE=0.7

# Unicorn Device
UNICORN_SERIAL=tu-numero-serial  # Opcional, auto-detecta si vacío

# System Configuration
SAMPLING_RATE=250
NUM_CHANNELS=8
DEBUG_MODE=False
LOG_LEVEL=INFO

# Interface
SCREEN_WIDTH=1920
SCREEN_HEIGHT=1080
FULLSCREEN=True
```

**⚠️ IMPORTANTE:** Nunca subas el archivo `.env` a GitHub. Ya está en `.gitignore`.

### Paso 6: Configurar Unicorn Hybrid Black

#### Preparación Física

1. **Cargar el dispositivo** completamente
2. **Preparar electrodos**:
   - Limpiar con alcohol
   - Aplicar gel conductor si es necesario
3. **Preparar piel del usuario**:
   - Limpiar cuero cabelludo con alcohol
   - Secar bien

#### Colocación de Electrodos

```
Posiciones (Sistema 10-20):

        Fz
         │
    F3───┼───F4
         │
    C3───Cz───C4
         │
    P3───Pz───P4  ← Crítico para P300
         │
        Oz

GND: Mastoide izquierdo (detrás oreja)
REF: Mastoide derecho (detrás oreja)
```

**Orden de colocación recomendado:**
1. Pz (más importante)
2. Cz
3. Fz
4. P3, P4
5. C3, C4
6. Oz
7. GND y REF

#### Verificar Impedancia

```bash
# Ejecutar test de impedancia
python scripts/check_impedance.py

# Salida esperada:
# Fz: ✓ 5 kΩ (Bueno)
# Cz: ✓ 7 kΩ (Aceptable)
# Pz: ✓ 4 kΩ (Excelente)
# ...
```

**Valores objetivo:**
- ✅ Excelente: < 5 kΩ
- ✅ Bueno: 5-10 kΩ
- ⚠️ Aceptable: 10-20 kΩ
- ❌ Malo: > 20 kΩ

**Si impedancia es alta:**
- Limpiar mejor la piel
- Agregar más gel conductor
- Presionar electrodo más firmemente
- Mover cabello si es necesario

### Paso 7: Test del Sistema

#### Test de Conectividad

```bash
# Test básico de todos los componentes
python scripts/system_test.py
```

**Checklist automático:**
```
✓ Python version: 3.9.7
✓ Dependencies installed
✓ Unicorn SDK loaded
✓ OpenAI API key configured
✓ Device detected: UN-2021.05.01
✓ All channels responding
✓ Signal quality: Good (SNR > 10dB)
✓ Interface initialized
✓ TTS engine working

Sistema listo para usar!
```

#### Test de Calibración Rápida

```bash
# Calibración inicial (5 minutos)
python calibrate.py --quick

# Sigue las instrucciones en pantalla
```

**Proceso de calibración:**
1. Mira el centro de la pantalla
2. Aparecerán 6 opciones
3. Te dirán cuál mirar (ej: "Mira la opción 3")
4. Concéntrate en esa opción
5. Repite 10 veces por opción
6. Sistema aprende tus patrones de P300

## 🎮 Primera Ejecución

### Iniciar el Sistema

```bash
# Activar entorno virtual (si no está activo)
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate  # Windows

# Ejecutar aplicación principal
python main.py
```

### Interfaz de Inicio

```
┌──────────────────────────────────────┐
│  CONNECT YOUR BRAIN TO CHATGPT      │
├──────────────────────────────────────┤
│                                      │
│  Estado: Esperando dispositivo...   │
│                                      │
│  ⊙ Conectando a Unicorn...          │
│                                      │
│  Dispositivo: UN-2021.05.01          │
│  Canales: 8/8 OK                     │
│  Calidad señal: ████████░░ 80%       │
│                                      │
│  [Presiona ESPACIO para comenzar]   │
│                                      │
└──────────────────────────────────────┘
```

### Tutorial Interactivo

El sistema incluye un tutorial guiado para nuevos usuarios:

1. **Nivel 1**: Selección simple (2 opciones)
2. **Nivel 2**: Menú de 4 opciones
3. **Nivel 3**: Menú completo de 6 opciones
4. **Nivel 4**: Deletreo de palabras cortas
5. **Nivel 5**: Interacción completa con ChatGPT

Cada nivel debe completarse exitosamente (>70% precisión) antes de avanzar.

## 🔧 Solución de Problemas Comunes

### Problema 1: Dispositivo No Detectado

**Síntoma:** "No Unicorn devices found"

**Soluciones:**
```bash
# 1. Verificar Bluetooth activo
# Windows: Configuración > Bluetooth
# Linux: bluetoothctl
#   > power on
#   > scan on
# Mac: Preferencias > Bluetooth

# 2. Verificar drivers instalados
python -c "import UnicornPy; print(UnicornPy.GetAvailableDevices(True))"

# 3. Reinstalar SDK
cd UnicornPy
sudo python setup.py install --force

# 4. Reiniciar dispositivo
# Apagar Unicorn, esperar 10 segundos, encender
```

### Problema 2: Señal Ruidosa

**Síntoma:** "Signal quality: Poor" o alta variación

**Soluciones:**
1. Mejorar impedancia de electrodos
2. Alejarse de fuentes eléctricas (routers, microondas)
3. Desactivar WiFi/Bluetooth de otros dispositivos cercanos
4. Usuario debe relajarse y minimizar movimientos
5. Verificar cable de tierra

```bash
# Test de calidad de señal
python scripts/signal_quality.py --duration 30

# Muestra gráfica en tiempo real
```

### Problema 3: Baja Precisión en P300

**Síntoma:** Sistema selecciona opciones incorrectas

**Soluciones:**
1. **Recalibrar:**
   ```bash
   python calibrate.py --full --user mi_nombre
   ```

2. **Ajustar parámetros:**
   ```python
   # En config.py
   P300Config(
       repetitions_per_stimulus=10,  # Aumentar de 5 a 10
       classification_threshold=0.8   # Aumentar de 0.7 a 0.8
   )
   ```

3. **Mejorar atención del usuario:**
   - Descansar si hay fatiga
   - Reducir distracciones ambientales
   - Practicar concentración en objetivo

### Problema 4: OpenAI API Error

**Síntoma:** "Error 401: Invalid API key"

**Soluciones:**
```bash
# 1. Verificar API key en .env
cat .env | grep OPENAI_API_KEY

# 2. Verificar key es válida
python scripts/test_openai.py

# 3. Verificar créditos en cuenta
# Ir a: https://platform.openai.com/account/usage

# 4. Regenerar key si es necesario
# https://platform.openai.com/api-keys
```

### Problema 5: TTS No Funciona

**Síntoma:** Sin audio o error en síntesis de voz

**Linux:**
```bash
sudo apt-get install espeak

# Verificar
espeak "Test de audio"
```

**Windows:**
```cmd
# TTS debería funcionar por defecto
# Si no funciona, instalar SAPI5 voices
# Panel de Control > Voz > Text-to-Speech

# Verificar
python -c "import pyttsx3; engine = pyttsx3.init(); engine.say('Test'); engine.runAndWait()"
```

**macOS:**
```bash
# Usar voces del sistema
# Preferencias > Accesibilidad > Contenido Hablado

# Verificar
say "Test de audio"
```

### Problema 6: Pantalla Parpadea Irregularmente

**Síntoma:** Estímulos visuales no son consistentes

**Soluciones:**
```bash
# 1. Desactivar VSync
# En interface/config.py:
VSYNC_ENABLED = False

# 2. Ajustar frecuencia de refresco
# Usar monitor de 60Hz+ sin "FreeSync" o "G-Sync"

# 3. Cerrar aplicaciones pesadas
# Liberar CPU/GPU para el sistema

# 4. Usar pygame en lugar de psychopy
pip install pygame
# Modificar main.py para usar pygame renderer
```

## 📊 Verificación de Instalación Completa

### Checklist Final

Ejecuta este script para verificar todo:

```bash
python scripts/installation_check.py
```

**Output esperado:**
```
=== VERIFICACIÓN DE INSTALACIÓN ===

[✓] Python 3.9.7
[✓] Entorno virtual activo
[✓] Dependencias instaladas (23/23)
[✓] Unicorn SDK v3.20.01
[✓] Dispositivo conectado: UN-2021.05.01
[✓] Calidad de señal: Buena (85%)
[✓] OpenAI API key válida
[✓] Créditos disponibles: $15.30
[✓] TTS funcionando
[✓] Interfaz gráfica inicializada
[✓] Archivos de configuración correctos
[✓] Calibración básica completa

¡Sistema 100% listo para usar!

Próximo paso: python main.py
```

## 🎓 Configuración Avanzada

### Perfiles de Usuario

Crear perfil personalizado para diferentes usuarios:

```bash
# Crear nuevo perfil
python scripts/create_profile.py --name "Juan" --age 35 --condition "ELA"

# El sistema guardará:
# - Calibración específica
# - Preferencias de interfaz
# - Historial de uso
# - Ajustes de precisión
```

**Estructura de perfil:**
```json
{
  "user_id": "juan_2024",
  "name": "Juan",
  "created_at": "2024-01-15",
  "calibration": {
    "model_path": "models/juan_2024_lda.pkl",
    "last_updated": "2024-01-20",
    "accuracy": 0.89
  },
  "preferences": {
    "flash_duration": 120,
    "isi": 180,
    "tts_rate": 140,
    "menu_style": "grid"
  },
  "stats": {
    "total_sessions": 45,
    "total_selections": 1234,
    "avg_accuracy": 0.87,
    "favorite_commands": ["preguntar", "continuar", "repetir"]
  }
}
```

### Modo de Investigación

Para recolectar datos para análisis:

```bash
python main.py --research-mode --record-all
```

Esto guardará:
- Señales EEG raw (formato .fif)
- Eventos y timestamps
- Predicciones del clasificador
- Interacciones con ChatGPT
- Metadata de sesión

**Ubicación:** `data/research_sessions/session_YYYYMMDD_HHMMSS/`

### Integración con Jupyter

Para análisis exploratorio:

```bash
# Instalar jupyter
pip install jupyter ipywidgets

# Iniciar notebook
jupyter notebook notebooks/analysis.ipynb
```

**Notebooks incluidos:**
- `signal_visualization.ipynb`: Visualizar señales en tiempo real
- `p300_analysis.ipynb`: Analizar calidad de detección P300
- `performance_metrics.ipynb`: Métricas de usuario
- `model_optimization.ipynb`: Optimizar clasificador

## 🔒 Configuración de Seguridad

### Protección de Datos

```bash
# Encriptar datos sensibles
python scripts/encrypt_data.py --profile juan_2024

# Configurar backup automático
# En config.py:
BACKUP_ENABLED = True
BACKUP_INTERVAL = 3600  # segundos
BACKUP_PATH = "/ruta/segura/backups/"
```

### Configuración de Red

Para uso en hospital o institución:

```python
# network_config.py
NETWORK_CONFIG = {
    'use_proxy': True,
    'proxy_url': 'http://proxy.hospital.com:8080',
    'ssl_verify': True,
    'firewall_compliant': True,
    'local_mode_fallback': True  # Si no hay internet, usar modelo local
}
```

## 📱 Configuración Móvil/Portable

### Laptop Setup

Para demosinciones o uso móvil:

```bash
# Optimizar para batería
python main.py --power-save

# Esto reduce:
# - Frecuencia de muestreo: 250 → 200 Hz
# - Resolución gráfica
# - Procesamiento continuo de señal
```

### Raspberry Pi Setup (Experimental)

Para sistema ultra-portable:

```bash
# En Raspberry Pi 4 (4GB+ RAM)
sudo apt-get update
sudo apt-get install python3-pip python3-venv

# Instalar dependencias optimizadas
pip3 install --prefer-binary numpy scipy scikit-learn

# Usar versión "lite" del sistema
python3 main_lite.py
```

**Limitaciones en RPi:**
- No machine learning pesado (usar modelo pre-entrenado)
- Reducir resolución de pantalla
- Posible mayor latencia

## 🌐 Configuración Multi-idioma

Soportar diferentes idiomas:

```bash
# Instalar paquetes de idioma
pip install googletrans==3.1.0a0

# Configurar idioma preferido
# En .env:
LANGUAGE=es  # Español
# Opciones: en, es, fr, de, pt, it

# TTS en español
# Linux: sudo apt-get install espeak-ng-data-es
# Windows: Descargar voz en español desde configuración
```

## 📞 Soporte y Comunidad

### Recursos de Ayuda

1. **Documentación oficial**: Este Wiki
2. **Issues de GitHub**: Reportar bugs o pedir features
3. **Discussions**: Preguntas generales y compartir experiencias
4. **Discord/Slack**: Comunidad en tiempo real (link en README)

### Reportar un Problema

```bash
# Generar reporte automático
python scripts/generate_bug_report.py

# Esto crea: bug_report_TIMESTAMP.txt
# Incluye:
# - Información del sistema
# - Logs de errores
# - Configuración (sin datos sensibles)
# - Última sesión de debug
```

### Contribuir al Proyecto

```bash
# Fork del repositorio en GitHub

# Clonar tu fork
git clone https://github.com/tu-usuario/connect-brain-chatgpt.git
cd connect-brain-chatgpt

# Crear rama para tu feature
git checkout -b feature/mi-mejora

# Hacer cambios, commit, push
git add .
git commit -m "Agrega nueva funcionalidad X"
git push origin feature/mi-mejora

# Crear Pull Request en GitHub
```

## 🎉 ¡Listo para Usar!

Si llegaste hasta aquí y todos los checks pasaron, **¡felicidades!** Tu sistema está listo.

### Primeros Pasos Recomendados

1. **Sesión de práctica** (sin ChatGPT):
   ```bash
   python main.py --practice-mode
   ```
   Practica selecciones por 15-20 minutos.

2. **Calibración completa**:
   ```bash
   python calibrate.py --full --duration 10
   ```
   Mejora la precisión del sistema.

3. **Primera conversación con ChatGPT**:
   ```bash
   python main.py --tutorial
   ```
   Sigue el tutorial guiado.

4. **Uso normal**:
   ```bash
   python main.py
   ```
   ¡Disfruta comunicándote con tu cerebro!

### Tips para Mejor Experiencia

✨ **Antes de cada sesión:**
- Verifica impedancia de electrodos
- Ajusta comodidad de la gorra
- Reduce distracciones del entorno
- Relájate 2-3 minutos

✨ **Durante uso:**
- Toma descansos cada 20-30 minutos
- Mantén postura cómoda
- Si precisión baja, descansa
- Hidrátate bien

✨ **Después de uso:**
- Limpia electrodos
- Carga el dispositivo
- Revisa logs si hubo problemas
- Guarda tus datos de sesión

---
