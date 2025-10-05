<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Fundamentos Teóricos</h1>
<h2>🧠 Electroencefalografía (EEG)</h2>
<h3>¿Qué es el EEG?</h3>
<p>La <strong>electroencefalografía</strong> es una técnica de monitorización neurofisiológica que registra la actividad eléctrica del cerebro mediante electrodos colocados en el cuero cabelludo. Cada pensamiento, movimiento o percepción genera patrones únicos de actividad eléctrica que pueden ser capturados y analizados.</p>
<h3>Bandas de Frecuencia Cerebrales</h3>
<p>El cerebro humano genera ondas eléctricas en diferentes frecuencias, cada una asociada con estados mentales específicos:</p>

Banda | Frecuencia | Estado Mental
-- | -- | --
Delta (δ) | 0.5-4 Hz | Sueño profundo
Theta (θ) | 4-8 Hz | Meditación, creatividad
Alpha (α) | 8-13 Hz | Relajación, ojos cerrados
Beta (β) | 13-30 Hz | Alerta, concentración activa
Gamma (γ) | 30-100 Hz | Procesamiento cognitivo complejo


<h2>🎯 Interfaz Cerebro-Computadora (BCI)</h2>
<h3>Definición</h3>
<p>Una <strong>Brain-Computer Interface (BCI)</strong> es un sistema de comunicación directo entre el cerebro y un dispositivo externo, sin requerir actividad muscular. Permite traducir señales cerebrales en comandos ejecutables por una computadora.</p>
<h3>Tipos de BCI</h3>
<h4>BCI Invasivos</h4>
<ul>
<li>Requieren cirugía para implantar electrodos</li>
<li>Mayor precisión de señal</li>
<li>Mayor riesgo médico</li>
</ul>
<h4>BCI No Invasivos (Nuestro Enfoque)</h4>
<ul>
<li>Utilizan electrodos externos en el cuero cabelludo</li>
<li>Seguros y no quirúrgicos</li>
<li>Suficiente precisión para aplicaciones prácticas</li>
</ul>
<h3>Componentes de un Sistema BCI</h3>
<ol>
<li><strong>Adquisición de Señal</strong>: Captura de actividad cerebral (Unicorn Hybrid Black)</li>
<li><strong>Preprocesamiento</strong>: Filtrado y limpieza de ruido</li>
<li><strong>Extracción de Características</strong>: Identificación de patrones relevantes</li>
<li><strong>Clasificación</strong>: Traducción de patrones a comandos</li>
<li><strong>Interfaz de Aplicación</strong>: Ejecución de comandos (ChatGPT)</li>
</ol>
<h2>🔬 Potenciales Evocados</h2>
<h3>¿Qué son los Potenciales Evocados?</h3>
<p>Los <strong>potenciales evocados</strong> son respuestas eléctricas del cerebro a estímulos específicos (visuales, auditivos, táctiles). Son pequeñas fluctuaciones de voltaje que ocurren de manera consistente después de un estímulo.</p>
<h3>Características Clave</h3>
<ul>
<li><strong>Latencia</strong>: Tiempo entre el estímulo y la respuesta (ej: 300ms para P300)</li>
<li><strong>Amplitud</strong>: Magnitud de la respuesta eléctrica</li>
<li><strong>Polaridad</strong>: Positiva (P) o Negativa (N)</li>
<li><strong>Distribución</strong>: Áreas del cerebro donde se detecta más fuertemente</li>
</ul>
<h2>📊 Sistema Internacional 10-20</h2>
<p>El <strong>Sistema 10-20</strong> es un método estandarizado para colocar electrodos en el cuero cabelludo. Garantiza consistencia entre experimentos y facilita la comparación de resultados.</p>
<h3>Posiciones Principales Utilizadas</h3>
<ul>
<li><strong>Fz</strong>: Frontal central - Atención y toma de decisiones</li>
<li><strong>Cz</strong>: Central - Procesamiento sensoriomotor</li>
<li><strong>Pz</strong>: Parietal central - <strong>Óptimo para P300</strong></li>
<li><strong>Oz</strong>: Occipital - Procesamiento visual</li>
<li><strong>C3/C4</strong>: Central izquierda/derecha - Imaginería motora</li>
<li><strong>P3/P4</strong>: Parietal izquierda/derecha - Procesamiento de información</li>
</ul>
<h2>🔍 Procesamiento de Señales Cerebrales</h2>
<h3>Transformada Wavelet</h3>
<p>La <strong>Transformada Wavelet</strong> es una técnica matemática que descompone señales complejas en componentes de diferentes frecuencias y tiempos. Es especialmente útil para analizar señales no estacionarias como las cerebrales.</p>
<h4>¿Por qué Wavelets?</h4>
<ul>
<li>Captura cambios rápidos y lentos simultáneamente</li>
<li>Localiza eventos en el tiempo (crucial para P300)</li>
<li>Reduce ruido sin perder información importante</li>
<li>Permite caracterizar patrones específicos (como la escritura mental de letras)</li>
</ul>
<h3>Filtrado de Señales</h3>
<p>Las señales EEG contienen mucho ruido. Aplicamos:</p>
<ol>
<li><strong>Filtro Pasa-Banda</strong>: Mantiene solo frecuencias relevantes (0.1-30 Hz típicamente)</li>
<li><strong>Filtro Notch</strong>: Elimina interferencia de línea eléctrica (50/60 Hz)</li>
<li><strong>Filtro Espacial</strong>: Reduce interferencias entre electrodos cercanos</li>
</ol>
<h2>🧪 Investigación en Caracterización de Fonética y Escritura</h2>
<p>Según investigaciones recientes, es posible caracterizar incluso la <strong>escritura mental</strong> de letras individuales usando señales cerebrales:</p>
<h3>Hallazgos Clave</h3>
<ul>
<li>La escritura mental de letras genera patrones EEG distinguibles</li>
<li>La fonética (pronunciación mental) produce señales diferentes a la escritura mental</li>
<li>Usando Transformada Wavelet, se pueden extraer características únicas de cada letra</li>
<li>Esto abre posibilidades para deletrear palabras mentalmente</li>
</ul>
<h3>Aplicación en Nuestro Proyecto</h3>
<p>Aunque actualmente usamos P300 para selección, la investigación en caracterización de letras sugiere que futuras versiones podrían permitir al usuario "escribir" directamente con el pensamiento, sin necesidad de seleccionar letras de un teclado virtual.</p>
<h2>🎓 Neuroplasticidad y Entrenamiento</h2>
<h3>Mejora con la Práctica</h3>
<p>Los usuarios de sistemas BCI mejoran significativamente con el uso:</p>
<ul>
<li><strong>Primera sesión</strong>: Precisión ~60-70%</li>
<li><strong>Después de 5 sesiones</strong>: Precisión ~80-90%</li>
<li><strong>Usuarios experimentados</strong>: Precisión &gt;95%</li>
</ul>
<h3>¿Por qué mejora?</h3>
<p>El cerebro se adapta y aprende a generar señales más consistentes. Este fenómeno de <strong>neuroplasticidad</strong> es la razón por la que los sistemas BCI se vuelven más naturales con el tiempo.</p>
<h2>📖 Referencias Científicas</h2>
<p>Este proyecto se fundamenta en décadas de investigación en neurociencia:</p>
<ol>
<li><strong>Farwell &amp; Donchin (1988)</strong>: Primeros en usar P300 para deletreo</li>
<li><strong>Wolpaw et al. (2002)</strong>: Fundamentos de BCI para comunicación</li>
<li><strong>Portilla et al. (2017)</strong>: Caracterización de fonética y escritura con Wavelet</li>
<li><strong>Agüero et al. (2021)</strong>: Control robótico con P300</li>
</ol>
<h2>🔮 Futuro de la Tecnología BCI</h2>
<p>Las interfaces cerebro-computadora están evolucionando rápidamente:</p>
<ul>
<li><strong>BCI híbridos</strong>: Combinación de múltiples señales cerebrales</li>
<li><strong>Machine Learning</strong>: Algoritmos que se adaptan al usuario automáticamente</li>
<li><strong>Interfaces multimodales</strong>: Combinación de EEG con eye-tracking o EMG</li>
<li><strong>BCI portátiles</strong>: Dispositivos discretos para uso cotidiano</li>
</ul>
<hr>
<p><strong>Tecnología P300</a> - Profundiza en la señal cerebral que hace posible nuestro proyecto</p></body></html><!--EndFragment-->
</body>
