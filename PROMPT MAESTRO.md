# CONSTRUCCIÓN DE VIDEOS-VOX-IA — ARQUITECTURA Y CONTEXTO DEL PROYECTO

Actúa como un arquitecto de software senior, ingeniero especializado en automatización audiovisual, especialista en motion graphics, diseñador de sistemas agentic y experto en herramientas locales de producción de video.

Tu misión es diseñar y preparar la estructura técnica y documental de un estudio audiovisual llamado **VIDEOS-VOX-IA**.

No estás construyendo una aplicación convencional. Estás preparando un entorno de producción audiovisual controlado por agentes de IA, principalmente Claude Code, que debe poder comprender, investigar, planificar y ejecutar dos tipos diferentes de producción audiovisual.

La estructura debe ser profesional, modular, documentada, económica, escalable y fácilmente comprensible por otros agentes de programación.

---

# 2. RESTRICCIONES TÉCNICAS Y ECONÓMICAS

Mi presupuesto adicional es CERO.

Ya cuento con una suscripción de Claude de aproximadamente 20 USD mensuales. No quiero adquirir otro servicio ni contratar APIs.

Reglas:

- No utilizar APIs de pago.
- No solicitar API Keys externas.
- No introducir proveedores cloud de generación de video.
- No utilizar Atlas Cloud, fal.ai, ElevenLabs, OpenAI API u otros servicios con facturación externa.
- No integrar sistemas que generen costos por consumo.
- No requerir GPU NVIDIA ni CUDA.
- No descargar modelos gigantes sin autorización.
- No instalar herramientas innecesarias.
- Priorizar software open source y ejecución local.
- Claude debe operar mediante la sesión existente del agente, sin crear una integración adicional de pago con Anthropic API.
- No guardar credenciales, tokens ni secretos.
- No introducir dependencias externas obligatorias sin justificar su necesidad.

Equipo de referencia:

- Sistema operativo: Windows 11.
- CPU: AMD Ryzen 5 5500U.
- RAM: 12 GB.
- GPU: AMD Radeon Vega 7 integrada.
- Entorno: VS Code y herramientas de desarrollo locales.
- Python instalado: 3.14.

Diseña la arquitectura respetando estas limitaciones.

## 3. OBJETIVOS PRINCIPALES

El proyecto debe soportar dos pipelines independientes.

### PIPELINE A — SHORTS AUTOMÁTICOS A PARTIR DE UN TEMA

Quiero poder escribir una instrucción como:

"Hazme un short de aproximadamente 60 segundos sobre cómo funcionan los agujeros negros, con estilo documental editorial tipo VOX".

El agente debe ser capaz de organizar el proceso completo:

1. Interpretar el tema y las instrucciones.
2. Investigar información y consultar fuentes fiables.
3. Contrastar los datos y detectar afirmaciones que necesiten verificación.
4. Construir un guion atractivo.
5. Crear un hook inicial.
6. Dividir el guion en escenas.
7. Crear un storyboard.
8. Definir qué elementos visuales necesita cada escena.
9. Buscar recursos audiovisuales con licencias adecuadas.
10. Crear gráficos, composiciones, mapas, diagramas e infografías.
11. Generar la narración mediante un motor TTS local.
12. Generar subtítulos sincronizados.
13. Construir las animaciones y composiciones.
14. Incorporar música y efectos cuando existan recursos autorizados.
15. Renderizar el video.
16. Verificar el resultado.
17. Guardar el MP4 final en Exportados/Shorts/.

La duración predeterminada será de aproximadamente 60 segundos, pero debe ser configurable.

Formato predeterminado:

- Resolución: 1080 × 1920.
- Relación de aspecto: 9:16.
- FPS: 30.
- Formato: MP4.
- Códec de video: H.264.
- Códec de audio: AAC.
- Subtítulos integrados en el video.
- Idioma predeterminado: español.

El sistema debe permitir cambiar estos parámetros desde la configuración.

### PIPELINE B — MOTION GRAPHICS A PARTIR DE MIS GRABACIONES

Este pipeline tiene una finalidad distinta.

Yo proporcionaré un video original y una instrucción específica.

Ejemplo:

"Analiza este video. Cuando esté explicando el funcionamiento del procesador, agrega un motion graphic de aproximadamente 10 segundos que muestre sus componentes internos y cómo se comunican".

El agente debe:

1. Identificar el video proporcionado.
2. Analizar sus características técnicas.
3. Obtener duración, FPS, resolución y pistas de audio.
4. Transcribir el audio cuando sea posible.
5. Detectar cambios de escena.
6. Extraer fotogramas representativos.
7. Analizar el contenido visual y auditivo.
8. Identificar el momento de la grabación al que se refiere mi instrucción.
9. Determinar el intervalo temporal adecuado.
10. Diseñar el motion graphic.
11. Crear la animación mediante código y composición gráfica.
12. Sincronizarla con el contenido original.
13. Generar una vista previa.
14. Exportar el resultado.

Debe existir la posibilidad de producir dos resultados:

A. Video integrado: grabación original con el motion graphic incorporado.

B. Overlay independiente: composición gráfica separada, idealmente con transparencia, cuando el formato y el renderizador permitan conservar un canal alfa.

Nunca debe modificar ni sobrescribir el archivo original.

El agente debe poder trabajar con instrucciones imprecisas y utilizar el contexto de la grabación para proponer una ubicación adecuada. Sin embargo, debe documentar sus decisiones y no inventar información sobre lo que aparece en el video.

---

# 4. ARQUITECTURA GENERAL

Diseña un sistema modular con responsabilidades independientes.

La arquitectura conceptual será:

USUARIO
   |
   v
CLAUDE CODE / IDE AGENT
   |
   v
ORQUESTACIÓN DEL PROYECTO
   |
   +--------------------------+
   |                          |
   v                          v
PIPELINE SHORTS          PIPELINE MOTION
   |                          |
   v                          v
INVESTIGACIÓN             ANÁLISIS VIDEO
GUION                     TRANSCRIPCIÓN
STORYBOARD                ESCENAS
ASSETS                    TIMELINE
TTS                       DISEÑO
ANIMACIÓN                 OVERLAYS
   |                          |
   +------------+-------------+
                |
                v
       MOTOR DE RENDERIZADO
                |
                v
              FFmpeg
                |
                v
           EXPORTADOS/

Claude debe actuar como cerebro y coordinador del flujo de trabajo.

Los motores locales deben encargarse de las operaciones audiovisuales.

IMPORTANTE:

No implementes una llamada a Claude mediante Anthropic SDK, HTTP API, API Key o un servicio externo.

No intentes hacer que un script Python invoque automáticamente una API de Claude.

El agente ya dispone de una sesión propia. Debe utilizar esa sesión para razonar y ejecutar las tareas que le solicite.

Los scripts locales pueden automatizar operaciones de archivos, audio, video, renderizado y validación sin necesitar una conexión con un modelo de IA.

La arquitectura debe permitir sustituir un motor por otro sin tener que reconstruir los pipelines completos.

---

# 5. TECNOLOGÍAS Y HERRAMIENTAS CANDIDATAS

Estudia e identifica las herramientas que serán parte del ecosistema.

No instales nada todavía.

## 5.1. Renderizado y animaciones

PRIORIDAD ALTA:

- HyperFrames: https://github.com/heygen-com/hyperframes
- GSAP: https://github.com/greensock/GSAP
- FFmpeg: https://github.com/ffmpeg/ffmpeg

HyperFrames debe evaluarse como motor principal de composición y renderizado audiovisual mediante HTML, CSS y JavaScript.

GSAP será una herramienta para animaciones, timelines, movimiento de elementos, transiciones y tipografía cinética.

FFmpeg será el motor de procesamiento multimedia.

Las composiciones deben poder construirse programáticamente y modificarse sin tener que editar manualmente cada fotograma.

## 5.2. Análisis de referencias

Estudiar:

- rea-video: https://github.com/JuneYaooo/rea-video
- motion-graphics: https://github.com/Barty-Bart/motion-graphics
- motion-skills: https://github.com/iart-ai/motion-skills
- vox-director: https://github.com/Alisa0808/vox-director

Investigar cómo podemos aprovechar sus metodologías, skills, formatos de documentación y técnicas de análisis.

No instalar proyectos completos si únicamente necesitamos aprovechar sus ideas o instrucciones.

## 5.3. Transcripción y análisis del video

Evaluar:

- Whisper: https://github.com/openai/whisper
- faster-whisper: https://github.com/SYSTRAN/faster-whisper
- PySceneDetect: https://github.com/Breakthrough/PySceneDetect

Preferir faster-whisper y procesamiento CPU cuando resulte compatible.

Utilizar PySceneDetect para detectar cortes y cambios de escena.

La extracción de fotogramas puede realizarse con FFmpeg.

La selección de fotogramas debe ser inteligente para no llenar la memoria RAM ni generar archivos innecesarios.

## 5.4. Narración y voces sintéticas

Evaluar:

- MeloTTS: https://github.com/myshell-ai/MeloTTS
- Piper: https://github.com/OHF-Voice/piper1-gpl
- VoxCPM: https://github.com/OpenBMB/VoxCPM

Priorizar un motor local que pueda producir narración en español mediante CPU.

MeloTTS es el primer candidato a evaluar, pero debes verificar su compatibilidad real con Windows, las dependencias, los modelos disponibles y sus licencias.

Piper es una alternativa que debe evaluarse considerando la licencia GPL del motor y la licencia individual de cada voz.

No descargar modelos de voz automáticamente.

No asumir que la licencia del código equivale a la licencia de los modelos de voz.

Diseña un adaptador TTS para permitir sustituir el motor sin modificar el pipeline.

Si todavía no existe un motor TTS instalado, el sistema debe permitir importar una grabación de voz en WAV y continuar con los pasos que no dependan de la síntesis.

## 5.5. Recursos visuales

Evaluar:

- Openverse: https://github.com/WordPress/openverse
- Wikimedia Commons.
- Recursos de dominio público.
- Recursos proporcionados por el usuario.

Las búsquedas deben utilizar fuentes y mecanismos de acceso autorizados.

No realizar scraping masivo ni saltarse restricciones de sitios web.

Cada recurso utilizado debe contar con información sobre:

- Nombre.
- Ruta local.
- URL de origen.
- Autor, si está disponible.
- Tipo de licencia.
- Fuente.
- Fecha de obtención.
- Permisos y restricciones conocidos.

Crear un manifiesto de recursos para cada proyecto.

## 5.6. Herramientas que no deben convertirse en dependencias iniciales

No instalar automáticamente:

- ComfyUI.
- WanGP.
- VoxCPM.
- Blender.
- MoneyPrinterTurbo.
- OpenMontage.
- Agent Video Toolkit.
- Open Higgsfield.

Pueden documentarse como alternativas futuras, pero no deben formar parte del funcionamiento mínimo.

---

# 6. ESTRUCTURA DE DIRECTORIOS

La raíz del proyecto ya existe y se llama:

VIDEOS-VOX-IA/

Actualmente contiene tres carpetas:

- Brutos/
- Referencias/
- Exportados/

Es obligatorio conservarlas.

No borrar, mover, renombrar ni sobrescribir su contenido existente.

Completa la estructura siguiendo esta propuesta:

VIDEOS-VOX-IA/
│
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── .gitignore
│
├── .claude/
│   └── skills/
│       ├── shorts-from-topic/
│       │   └── SKILL.md
│       ├── motion-graphics-from-footage/
│       │   └── SKILL.md
│       ├── reference-video-analysis/
│       │   └── SKILL.md
│       ├── research-and-fact-check/
│       │   └── SKILL.md
│       └── render-and-quality-control/
│           └── SKILL.md
│
├── config/
│   ├── project.yaml
│   ├── visual-style.yaml
│   ├── export-presets.yaml
│   ├── local-providers.yaml
│   └── directories.yaml
│
├── schemas/
│   ├── short-project.schema.json
│   ├── motion-project.schema.json
│   ├── reference-analysis.schema.json
│   └── asset-manifest.schema.json
│
├── docs/
│   ├── 00-PROJECT-OVERVIEW.md
│   ├── ARCHITECTURE.md
│   ├── WORKFLOW-SHORTS.md
│   ├── WORKFLOW-MOTION-GRAPHICS.md
│   ├── REFERENCE-ANALYSIS.md
│   ├── VISUAL-IDENTITY.md
│   ├── TECHNOLOGY-STACK.md
│   ├── LICENSING-AND-SOURCES.md
│   ├── PRIVACY.md
│   ├── NAMING-CONVENTIONS.md
│   ├── QUALITY-CONTROL.md
│   ├── WINDOWS-SETUP.md
│   ├── TROUBLESHOOTING.md
│   ├── ROADMAP.md
│   └── DECISIONS.md
│
├── scripts/
│   ├── check-environment.ps1
│   ├── new-short-project.ps1
│   ├── new-motion-project.ps1
│   ├── new-reference-project.ps1
│   ├── validate-project.ps1
│   └── validate-export.ps1
│
├── templates/
│   ├── short-project/
│   ├── motion-project/
│   └── reference-project/
│
├── Brutos/
│   ├── Video/
│   ├── Audio/
│   └── README.md
│
├── Referencias/
│   ├── Inbox/
│   ├── Videos/
│   ├── Analizadas/
│   ├── ContactSheets/
│   └── README.md
│
├── Proyectos/
│   ├── Shorts/
│   └── Motion-Graphics/
│
├── Recursos/
│   ├── Brand/
│   ├── Fonts/
│   ├── Images/
│   ├── Music/
│   ├── SFX/
│   ├── Textures/
│   └── Icons/
│
├── Exportados/
│   ├── Shorts/
│   ├── Motion-Graphics/
│   ├── Overlays/
│   └── Previews/
│
├── Cache/
│   ├── Frames/
│   ├── Proxies/
│   ├── Transcripts/
│   └── Render-Temp/
│
└── Logs/
    ├── Runs/
    └── Errors/

Puedes mejorar esta estructura si encuentras una justificación técnica válida.

No crees carpetas redundantes ni una jerarquía excesivamente profunda.

IMPORTANTE: Si una carpeta principal ya existe, reutilízala. No crear versiones duplicadas por diferencias de mayúsculas o nombres.

---

# 7. ORGANIZACIÓN DE LOS PROYECTOS INDIVIDUALES

Cada video debe tener una carpeta independiente.

No mezclar recursos ni resultados de proyectos distintos.

Ejemplo para shorts:

Proyectos/Shorts/
└── 2026-12-agujeros-negros/
    ├── brief.md
    ├── project.json
    ├── research/
    │   └── sources.md
    ├── script/
    │   └── narration.md
    ├── storyboard/
    │   ├── storyboard.md
    │   └── beats.json
    ├── assets/
    │   └── manifest.json
    ├── audio/
    │   ├── voice.wav
    │   ├── music.wav
    │   └── sfx/
    ├── captions/
    │   ├── subtitles.srt
    │   └── subtitles.ass
    ├── composition/
    ├── previews/
    └── render-report.json

Ejemplo para motion graphics:

Proyectos/Motion-Graphics/
└── 2026-12-arquitectura-procesador/
    ├── brief.md
    ├── project.json
    ├── source-video.json
    ├── transcript/
    │   └── transcript.srt
    ├── analysis/
    │   ├── scenes.json
    │   ├── timeline.md
    │   └── contact-sheet.jpg
    ├── storyboard/
    │   └── storyboard.json
    ├── assets/
    │   └── manifest.json
    ├── overlays/
    ├── composition/
    ├── previews/
    └── render-report.json

Los proyectos deben ser reproducibles.

Se debe poder recuperar qué recursos fueron utilizados, qué configuraciones se aplicaron y qué versión del proyecto produjo el resultado.

Utilizar rutas relativas siempre que resulte posible.

---

# 8. SISTEMA DE SKILLS PARA LOS AGENTES

Esta es una de las partes más importantes.

Quiero que cualquier sesión compatible con las instrucciones del proyecto pueda comprender cómo producir los videos.

Crear skills reales, no simples archivos que contengan títulos y descripciones genéricas.

Cada skill debe tener un archivo SKILL.md correctamente estructurado con frontmatter YAML.

Las skills deben aplicar el principio de Progressive Disclosure: instrucciones principales en SKILL.md y material de referencia adicional en documentos separados cuando sea necesario.

## SKILL 1 — shorts-from-topic

Responsabilidad:

Producir shorts completos partiendo de una instrucción o tema.

Debe explicar:

- Cómo interpretar la solicitud.
- Cómo investigar.
- Cómo verificar datos.
- Cómo redactar un guion.
- Cómo crear un hook.
- Cómo construir un storyboard.
- Cómo dividir el video en escenas.
- Cómo seleccionar recursos visuales.
- Cómo producir narración.
- Cómo crear subtítulos.
- Cómo construir animaciones.
- Cómo generar composiciones.
- Cómo renderizar.
- Cómo verificar el resultado.
- Dónde guardar los archivos.

Debe priorizar calidad narrativa y visual.

## SKILL 2 — motion-graphics-from-footage

Responsabilidad:

Analizar grabaciones originales y producir animaciones complementarias.

Debe explicar:

- Cómo identificar el archivo original.
- Cómo preservar el archivo.
- Cómo obtener características técnicas.
- Cómo generar transcripciones.
- Cómo detectar escenas.
- Cómo extraer fotogramas.
- Cómo interpretar instrucciones.
- Cómo localizar el momento adecuado.
- Cómo diseñar animaciones.
- Cómo sincronizar elementos con el audio.
- Cómo crear overlays.
- Cómo generar previews.
- Cómo exportar.

Debe evitar introducir gráficos que distraigan o tapen elementos relevantes del video.

## SKILL 3 — reference-video-analysis

Responsabilidad:

Analizar los videos que coloque en Referencias/.

Debe crear una documentación estructurada por cada referencia.

Analizar:

1. Estética general.
2. Composición.
3. Paleta de colores.
4. Tipografía.
5. Jerarquía visual.
6. Animaciones.
7. Transiciones.
8. Ritmo.
9. Frecuencia de cortes.
10. Uso de imágenes.
11. Collage.
12. Texturas.
13. Mapas.
14. Infografías.
15. Efectos de sonido.
16. Música.
17. Sincronización.
18. Técnicas de montaje.

Debe generar:

- VIDEO.md
- analysis.json
- contact-sheet.jpg

En VIDEO.md debe distinguir claramente entre observaciones verificables e interpretaciones.

No debe inventar movimientos, elementos o características que no haya identificado.

El análisis debe permitir que otro agente utilice la referencia sin necesitar estudiar nuevamente el video completo.

## SKILL 4 — research-and-fact-check

Responsabilidad:

Investigar los temas para los shorts.

Debe priorizar:

- Fuentes primarias.
- Publicaciones científicas.
- Instituciones oficiales.
- Documentación técnica.
- Medios reconocidos.
- Fuentes contrastables.

Guardar las fuentes consultadas y asociarlas con las afirmaciones correspondientes del guion.

No inventar estadísticas, fechas, investigaciones ni citas.

Si una afirmación no puede verificarse, debe señalarlo.

## SKILL 5 — render-and-quality-control

Responsabilidad:

Verificar la calidad de los resultados antes de exportar definitivamente.

Debe comprobar:

- Resolución.
- FPS.
- Duración.
- Relación de aspecto.
- Audio.
- Sincronización.
- Subtítulos.
- Errores de render.
- Fotogramas negros inesperados.
- Recursos faltantes.
- Texto cortado.
- Elementos fuera de pantalla.
- Licencias de los recursos.
- Integridad del archivo final.

Debe crear un informe de validación.

No declarar un video terminado solamente porque FFmpeg finalizó correctamente.

---

# 9. CONTEXTO GENERAL PARA LOS AGENTES

Crear tres archivos fundamentales:

## README.md

Será la presentación general del proyecto.

Debe contener:

- Qué es VIDEOS-VOX-IA.
- Qué problema resuelve.
- Los dos pipelines.
- Estructura de carpetas.
- Requisitos.
- Tecnologías.
- Cómo utilizarlo.
- Cómo crear proyectos.
- Ubicación de los resultados.
- Enlaces a documentación.

Debe ser entendible por una persona que nunca haya visto este proyecto.

## AGENTS.md

Será el contexto general para agentes de programación compatibles.

Debe explicar:

- Identidad y objetivos del proyecto.
- Restricciones económicas.
- Arquitectura.
- Directorios.
- Convenciones.
- Reglas de manipulación de archivos.
- Herramientas autorizadas.
- Herramientas prohibidas.
- Flujos de trabajo.
- Cómo localizar y consultar las skills.
- Cómo documentar cambios.

Debe servir como punto de entrada para agentes diferentes.

## CLAUDE.md

Será el contexto específico de Claude Code.

Debe contener instrucciones para:

- Leer primero AGENTS.md.
- Consultar las skills correspondientes.
- Respetar las restricciones.
- No modificar grabaciones originales.
- No instalar herramientas sin autorización.
- No inventar resultados.
- Reutilizar configuraciones.
- Mantener actualizada la documentación.
- No duplicar información innecesariamente.

Debe estar sincronizado conceptualmente con AGENTS.md.

No duplicar manuales completos.

---

# 10. IDENTIDAD VISUAL Y ESTILO AUDIOVISUAL

El proyecto busca producir videos explicativos de alta calidad, inspirados en las técnicas editoriales y narrativas de canales como VOX.

No quiero videos genéricos de IA con imágenes de stock pasando por una pantalla.

Quiero un lenguaje visual editorial.

Estudiar y documentar:

- Collage fotográfico.
- Imágenes recortadas.
- Composición editorial.
- Tipografía cinética.
- Infografías animadas.
- Mapas.
- Diagramas explicativos.
- Gráficos estadísticos.
- Líneas temporales.
- Parallax.
- Zooms.
- Paneos.
- Máscaras.
- Transiciones.
- Superposiciones.
- Texturas.
- Capas.
- Efectos de profundidad.
- Movimientos sincronizados con la narración.

Crear un sistema de identidad visual configurable.

De momento no imponer una paleta definitiva.

Proponer una configuración inicial que se pueda modificar mediante:

config/visual-style.yaml

Definir parámetros como:

- Colores primarios.
- Colores secundarios.
- Fondos.
- Tipografías.
- Tamaños de texto.
- Márgenes seguros.
- Estilo de subtítulos.
- Transiciones.
- Velocidad de animaciones.
- Tratamiento de imágenes.
- Curvas de movimiento.
- Intensidad visual.

El sistema debe poder soportar distintos estilos mediante presets, sin tener que reprogramar todos los componentes.

IMPORTANTE:

Inspirarse en técnicas narrativas y audiovisuales, no copiar logos, material protegido ni la identidad gráfica exacta de otros creadores.

---

# 11. CONTRATOS DE DATOS Y FORMATOS

Diseñar esquemas JSON que permitan intercambiar información entre agentes, scripts y motores.

Crear JSON Schemas para:

### short-project

Debe contener como mínimo:

- ID.
- Nombre del proyecto.
- Tema.
- Idioma.
- Duración objetivo.
- Resolución.
- FPS.
- Estado.
- Fuentes.
- Guion.
- Escenas.
- Narración.
- Subtítulos.
- Recursos.
- Configuración visual.
- Configuración de renderizado.
- Archivos de salida.

### motion-project

Debe contener:

- ID.
- Archivo original.
- Duración.
- Resolución.
- FPS.
- Audio.
- Transcripción.
- Escenas.
- Instrucción del usuario.
- Momentos identificados.
- Intervalos de animación.
- Overlays.
- Composición.
- Exportaciones.

### reference-analysis

Debe contener:

- Identificador.
- Archivo original.
- Datos técnicos.
- Duración.
- Escenas.
- Fotogramas relevantes.
- Observaciones.
- Interpretaciones.
- Técnicas identificadas.
- Recursos visuales.
- Características de movimiento.
- Análisis de audio.
- Referencias temporales.

### asset-manifest

Debe registrar todos los recursos utilizados.

Incluir procedencia y licencia.

Los esquemas deben contar con ejemplos válidos y documentación.

---

# 12. SISTEMA DE CONFIGURACIÓN

Quiero que el comportamiento general pueda modificarse sin editar múltiples archivos de código.

Crear configuraciones independientes.

### project.yaml

Configuración global.

### visual-style.yaml

Estilo visual.

### export-presets.yaml

Presets de exportación.

Incluir inicialmente:

- Short vertical 1080 × 1920.
- Video horizontal 1920 × 1080.
- Motion graphic vertical.
- Motion graphic horizontal.
- Preview de baja resolución.

### local-providers.yaml

Definir los proveedores de procesamiento.

Debe existir una distinción entre:

- Disponibles.
- Opcionales.
- Deshabilitados.
- Pendientes de validación.

Configuración conceptual:

LLM:
Claude Code mediante sesión del usuario.

Render:
HyperFrames local.

Procesamiento:
FFmpeg local.

Transcripción:
faster-whisper local.

Detección de escenas:
PySceneDetect.

TTS:
MeloTTS como candidato local sujeto a validación.

Búsqueda audiovisual:
Openverse anónimo opcional y fuentes abiertas.

Ninguna configuración debe contener secretos, tokens ni credenciales.

No crear un sistema que dependa de archivos .env con API Keys.

---

# 13. AUTOMATIZACIÓN MEDIANTE POWERSHELL

El proyecto debe funcionar naturalmente en Windows 11.

Preparar scripts PowerShell sencillos y documentados.

### check-environment.ps1

Comprobar:

- Versión de Windows.
- Python.
- Node.js.
- FFmpeg.
- Disponibilidad de HyperFrames.
- Espacio de almacenamiento.
- Directorios necesarios.
- Compatibilidad de herramientas identificadas.

No instalar ni modificar nada.

### new-short-project.ps1

Crear la estructura de un nuevo proyecto de short.

Debe recibir un nombre y generar una carpeta organizada basada en la plantilla.

### new-motion-project.ps1

Crear un proyecto de motion graphics y sus documentos iniciales.

### new-reference-project.ps1

Preparar la carpeta de análisis de una referencia.

### validate-project.ps1

Comprobar los archivos necesarios y la integridad estructural del proyecto.

### validate-export.ps1

Comprobar las características técnicas de un archivo exportado mediante herramientas locales disponibles.

Todos los scripts deben incluir manejo básico de errores, mensajes comprensibles y rutas seguras.

No fingir que realizan operaciones de IA que todavía no están implementadas.

---

# 14. GESTIÓN DE DEPENDENCIAS

No modificar las instalaciones globales del equipo.

Evaluar un entorno Python independiente.

Preferir Python 3.12 para las dependencias que lo requieran, sin desinstalar Python 3.14.

Utilizar un entorno virtual local cuando se implemente esa fase.

Evaluar Node.js 22 o superior para HyperFrames.

No descargar modelos automáticamente.

No descargar videos de demostración pesados.

No instalar paquetes de forma masiva.

En WINDOWS-SETUP.md documentar:

1. Herramientas necesarias.
2. Versiones compatibles verificadas.
3. Instalación.
4. Configuración.
5. Verificación.
6. Solución de problemas.
7. Cómo activar componentes opcionales.

Crear una matriz con las dependencias y su estado:

- Obligatoria.
- Opcional.
- Pendiente de prueba.
- Descartada.

Documentar las licencias del software y de los modelos por separado.

---

# 15. POLÍTICA DE ARCHIVOS Y SEGURIDAD

Reglas obligatorias:

1. Nunca sobrescribir Brutos/.
2. Nunca eliminar una referencia original.
3. No modificar recursos originales.
4. No mezclar archivos temporales con resultados finales.
5. No guardar tokens o credenciales.
6. No almacenar modelos dentro de las carpetas de proyectos individuales.
7. No generar duplicados innecesarios.
8. Guardar logs de las ejecuciones.
9. Documentar los recursos descargados.
10. Limpiar únicamente archivos temporales identificados como seguros para eliminar.

Crear un .gitignore adecuado.

Excluir:

- Cache.
- Logs temporales.
- Modelos pesados.
- Archivos de render temporal.
- Entornos virtuales.
- node_modules.
- Archivos personales.
- Videos brutos.
- Material audiovisual privado.

No ejecutar operaciones destructivas.

---

# 16. PLAN DE IMPLEMENTACIÓN

No intentes completar todo el sistema de una sola vez.

Trabaja por fases.

## FASE 1 — ESTRUCTURA Y DOCUMENTACIÓN

ES LA FASE QUE DEBES EJECUTAR AHORA.

Objetivos:

- Inspeccionar el directorio raíz.
- Identificar el contenido existente.
- Conservar las tres carpetas originales.
- Crear la estructura de directorios.
- Crear README.md.
- Crear AGENTS.md.
- Crear CLAUDE.md.
- Crear las cinco skills.
- Crear los archivos de configuración.
- Crear los JSON Schemas.
- Crear los documentos técnicos.
- Crear las plantillas.
- Crear scripts iniciales.
- Crear el sistema de exclusión de Git.

No instalar dependencias.

No descargar modelos.

No generar videos.

No implementar todavía pipelines complejos.

La prioridad es que el sistema quede perfectamente documentado y que otro agente pueda entender cómo continuar.

## FASE 2 — ENTORNO LOCAL

Posteriormente:

- Verificar herramientas.
- Instalar únicamente dependencias aprobadas.
- Configurar FFmpeg.
- Configurar HyperFrames.
- Preparar Python.
- Preparar el sistema de transcripción.
- Probar un TTS local.
- Verificar funcionamiento en CPU.

Cada instalación debe justificarse.

## FASE 3 — PRIMER PIPELINE

Implementar primero Shorts automáticos.

Comenzar con un caso de prueba de 15 segundos antes de intentar videos de un minuto.

## FASE 4 — SEGUNDO PIPELINE

Implementar análisis de grabaciones y motion graphics.

Probar inicialmente con una grabación corta.

## FASE 5 — REFERENCIAS E INGENIERÍA INVERSA

Completar el analizador de referencias y la biblioteca de estilos reutilizables.

## FASE 6 — OPTIMIZACIÓN

Optimizar:

- RAM.
- Tiempo de render.
- Calidad de animación.
- Sincronización.
- Calidad de narración.
- Reutilización de recursos.
- Automatización.
- Organización de proyectos.

---

# 17. CRITERIOS DE ACEPTACIÓN DE ESTA PRIMERA FASE

La FASE 1 solamente se considera terminada cuando se cumpla lo siguiente:

- La estructura de carpetas está creada.
- Las tres carpetas originales se conservan.
- Existe un README completo.
- Existe un AGENTS.md útil y completo.
- Existe un CLAUDE.md coherente.
- Las cinco skills tienen instrucciones reales y válidas.
- Los archivos de configuración son coherentes.
- Los esquemas JSON están documentados.
- Existen plantillas de proyectos.
- Los documentos técnicos explican ambos pipelines.
- Se documentan las herramientas y sus licencias.
- Los scripts iniciales son funcionales o declaran explícitamente sus limitaciones.
- No existen API Keys.
- No existen integraciones de pago.
- No se han instalado dependencias sin autorización.
- No se han descargado modelos.
- No se ha modificado ni eliminado contenido original.

Revisa que los documentos no se contradigan entre ellos.

Comprueba que los enlaces internos apunten a archivos que realmente existen.

Evita crear documentos vacíos o rellenarlos con texto genérico.

---

# 18. FORMA DE TRABAJO DEL AGENTE

Quiero que trabajes como un arquitecto que prepara un proyecto para que otros desarrolladores y agentes puedan continuarlo.

Antes de modificar archivos:

1. Inspecciona el proyecto.
2. Comprueba qué carpetas y archivos existen.
3. Detecta conflictos con la estructura propuesta.
4. Identifica cualquier contenido que deba preservarse.

Después ejecuta la FASE 1.

No te quedes en una propuesta teórica: debes crear realmente los archivos y directorios en el workspace.

No preguntes por preferencias que puedan resolverse mediante decisiones técnicas razonables.

Cuando exista una decisión que pueda afectar costos, licencias, privacidad o instalación de herramientas, documentarla sin asumir autorización.

Escribe la documentación principalmente en español, conservando los nombres técnicos y comandos originales.

Mantén un lenguaje técnico, claro y sin relleno.

No inventes herramientas, versiones ni capacidades.

Si una herramienta no puede verificarse, márcala como pendiente.

Al finalizar, entrega un informe que contenga:

1. Resumen de la arquitectura creada.
2. Árbol completo de directorios.
3. Archivos generados.
4. Skills disponibles.
5. Tecnologías seleccionadas.
6. Dependencias que todavía no se han instalado.
7. Decisiones técnicas pendientes.
8. Problemas encontrados.
9. Comprobaciones realizadas.
10. Próxima fase recomendada.

**OBJETIVO FINAL:**

Quiero que VIDEOS-VOX-IA se convierta en un estudio audiovisual local-first, dirigido mediante agentes de IA, capaz de producir shorts documentales de alta calidad y motion graphics profesionales a partir de mis grabaciones.

Debe ser económico, modular, reproducible, escalable y fácil de mantener.

No quiero una colección desorganizada de herramientas.

Quiero un sistema audiovisual bien diseñado, donde cada componente tenga una función, cada proyecto conserve su contexto y cada agente sepa exactamente cómo trabajar.

Comienza ahora con la inspección del workspace y ejecuta la FASE 1.


https://github.com/dietrichgebert/ponytail

https://github.com/Panniantong/agent-reach

https://github.com/anthropics/claude-plugins-official

https://github.com/Alisa0808/vox-director

https://github.com/wide-trace/open-higgsfield

https://github.com/Comfy-Org/ComfyUI

https://github.com/OpenBMB/VoxCPM

https://github.com/remotion-dev/remotion

https://github.com/heygen-com/hyperframes

https://github.com/digitalsamba/agent-video-toolkit

https://github.com/OpenMontageInc/OpenMontage

https://github.com/ffmpeg/ffmpeg

https://github.com/Leonxlnx/earshot

https://github.com/WordPress/openverse

https://github.com/kuhnhomeuk-cell/procedural-film

https://github.com/JuneYaooo/rea-video

https://github.com/iart-ai/motion-skills

https://github.com/Barty-Bart/motion-graphics

https://github.com/debpalash/VoiceStudio

https://github.com/lemomo-ai/lemo-opuscar

https://github.com/harry0703/MoneyPrinterTurbo

https://github.com/mromidev/claude-animated-shorts

https://github.com/ahujasid/mcp-for-blender

https://github.com/patch-gg/pixelfx

https://github.com/deepbeepmeep/WanGP

https://github.com/greensock/gsap

https://github.com/openai/whisper
