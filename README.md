# Chatea con tu PDF

Tele-taller de Introducción al desarrollo de aplicaciones con LLM · IMFE, Universidad de Las Américas · Dr. Ricardo Monge R. · 19 de diciembre de 2026

La app lee texto seleccionable, separa cada página en fragmentos de hasta 1.000 caracteres con 200 de solapamiento y normaliza los embeddings. NumPy calcula la similitud coseno y el modelo recibe los cuatro fragmentos más cercanos o todos si hay menos. Una cita debe cotejarse con la página original. Una similitud alta por sí sola no demuestra que el texto responda a la pregunta.

## Publicación en Streamlit Community Cloud

1. Crea un repositorio en https://github.com y sube a la raíz app.py, requirements.txt, README.md y .gitignore. Si usas el ZIP de Colab, descomprímelo primero. Los dos primeros archivos son imprescindibles. Mantén las claves fuera del repositorio.
2. Inicia sesión en https://share.streamlit.io y autoriza la conexión con GitHub. Crea una app desde el repositorio existente. Selecciona la rama que contiene los archivos, normalmente main, y escribe app.py en la ruta principal.
3. En Advanced settings selecciona Python 3.12 y pega en Secrets el bloque TOML siguiente, reemplazando los dos valores indicados. Usa una clave de proyecto con acceso a Chat Completions y embeddings, saldo disponible y un límite de gasto efectivo. La contraseña de la app es obligatoria y distinta de la clave de OpenAI.

~~~toml
OPENAI_API_KEY = "REEMPLAZAR_POR_TU_CLAVE"
APP_PASSWORD = "REEMPLAZAR_POR_UNA_CONTRASENA_PRIVADA"
MODELO_CHAT = "gpt-6-luna"
~~~

4. Guarda y despliega. Prueba en una ventana privada la contraseña, la carga de los apuntes y las consultas de abajo. Comparte solo la URL y la contraseña del taller con los asistentes. Nunca muestres la pantalla de Secrets al compartir el escritorio.
5. Para cambiar la configuración abre Settings → Secrets. Tras cambiar la clave, reinicia la app para renovar el cliente. Después del taller, desactiva la app o revoca la clave exclusiva si ya no la necesitas.

## Prueba rápida

Usa Apuntes_LLM_ejemplo.pdf de la carpeta Colab. Deben aparecer 4 páginas y 7 fragmentos. Pregunta qué es el chunking (p. 3) y dónde guardar la clave (p. 4). Abre los fragmentos de ambas respuestas. Al preguntar quién ganó el Mundial de 1962, se espera que el asistente indique que falta información. Si contesta con un país, revisa la evidencia y explica el fallo de fundamentación.

## Privacidad y consumo

El alojamiento gratuito no cubre el consumo de OpenAI. El texto de las primeras 40 páginas se envía para crear embeddings. Se envían también la consulta, los fragmentos recuperados y hasta cuatro mensajes anteriores para responder. Usa solo documentos públicos o autorizados. El índice se conserva en la sesión. Cambiar de documento reinicia la conversación. Borrar el chat conserva el índice y los contadores.

Por sesión se permiten tres indexaciones de hasta 150 fragmentos cada una y 20 intentos de consulta de hasta 800 caracteres. Cada PDF admite hasta 5 MB. Una nueva sesión reinicia estos límites. Configura también un límite efectivo de gasto en OpenAI y revisa el consumo. Una alerta por sí sola no detiene las solicitudes.

## Si algo falla

- 401 o 403. Revisa la clave y los permisos del proyecto.
- 404. Comprueba MODELO_CHAT y el acceso a text-embedding-3-small. El modelo de chat debe admitir Chat Completions. Si lo cambias, unifica el nombre con el paso 2 de Colab y comprueba los precios.
- 429. Comprueba el saldo y los límites. Si se trata de exceso de solicitudes por minuto, espera antes de reintentar.
- PDF sin texto. Usa los apuntes o aplica OCR al documento.
- Error de instalación. Revisa los registros, Python 3.12 y el nombre exacto requirements.txt.
- Si la app está suspendida, ábrela con anticipación y espera a que termine de iniciar.

## Ejecución local

Con Python 3.12, en un entorno virtual y desde la carpeta del repositorio, ejecuta los comandos siguientes. Antes de iniciar Streamlit, crea .streamlit/secrets.toml con el bloque anterior y tus valores privados.

~~~bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
~~~

Documentación y precios · https://docs.streamlit.io/ · https://developers.openai.com/api/docs/ · https://openai.com/api/pricing/
