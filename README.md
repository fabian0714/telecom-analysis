📊 Análisis de Datos — ConnectaTel

Este proyecto revisa y limpia los datos de ConnectaTel para entender cómo usan el servicio los clientes y qué diferencias hay entre quienes tienen el plan Básico y el Premium.

🎯 ¿Cuál es el objetivo?

Detectar datos raros o vacíos en las bases de clientes y consumos, dejarlos limpios y armar una tabla resumen por usuario (user_profile) para analizar edades, llamadas, minutos y mensajes según el plan.

🗂️ Datasets utilizados

Trabajamos con tres tablas principales:
plans (2 × 8): Los detalles de los planes (Básico y Premium).
users (4,000 × 8): Datos de cada cliente (edad, ciudad, fechas de registro/baja y plan).
usage (40,000 × 6): El historial de actividad (si fue llamada o mensaje, fecha, duración y largo).

🧭 ¿Qué hicimos paso a paso?

Exploración inicial (Paso 1): Cargamos los archivos y revisamos tamaños, columnas y tipos de datos.
Caza de errores (Paso 2): Encontramos edades en -999, ciudades con '?', una fecha rara (2026-05-10) y varios valores vacíos.
Limpieza (Paso 3): Trabajamos sobre copias seguras, reemplazamos los -999 por la mediana de edad (48 años), limpiamos los '?' y confirmamos que los vacíos de duración/largo en usage son normales según si es llamada o mensaje.
Resumen por cliente (Paso 4): Sumamos mensajes, llamadas y minutos por usuario y los cruzamos con sus datos personales (user_profile).
Gráficos (Paso 5): Creamos histogramas para comparar edades y cantidad de mensajes entre el plan Básico (~65%) y el Premium (~35%).

🚀 Cómo abrir y correr el notebook

En Google Colab (lo más fácil)
Sube el archivo .ipynb a Google Colab.
Carga los archivos de datos (plans, users, usage) en la carpeta del entorno.
Dale a Entorno de ejecución > Ejecutar todas.
En tu computadora (Jupyter / VS Code)
Instala las librerías básicas si no las tienes:
pip install pandas numpy matplotlib seaborn jupyter
Abre el notebook y ejecuta las celdas en orden.

🔁 Guía rápida para reproducirlo

Clona este repo:
git clone (https://github.com/fabian0714/telecom-analysis/)
Revisa que los datasets estén en la ruta que pide la primera celda del notebook.
Corre el código de arriba hacia abajo sin saltarte pasos, ya que los gráficos del final dependen de la limpieza previa.
