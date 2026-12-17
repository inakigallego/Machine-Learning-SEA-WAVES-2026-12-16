Predicción y Análisis de Oleaje con Datos Oceanográficos y Meteorológicos

El estudio del comportamiento del oleaje y las variables atmosférico-oceánicas es clave tanto para la seguridad marítima y la navegación como para la operación de infraestructuras costeras, portuarias y energéticas.

Este estudio aplica Data Science y Machine Learning sobre registros reales de oleaje y meteorología marina con un enfoque práctico y reproducible: se construirá un flujo limpio de preparación, exploración y modelado de datos que permita extraer patrones útiles y anticipar o clasificar estados del mar con rigor.

El objetivo es desarrollar un modelo que prediga el comportamiento del mar para identificar con antelación los riesgos por oleaje extremo.
1. Fuentes de Datos

El estudio contempla como fuente de datos, los registros oceanográficos y meteorológicos de una boya marina. Se descargan los datos de los años 2023, 2024 y 2025, de la estación 41001 de la NOAA: boya localizada en East Hatteras, a unas 150 millas náuticas al este de Cabo Hatteras, en el Atlántico Norte.

Estación 41001: Es una boya oceánica clásica y muy completa de la red NDBC (National Data Buoy Center), situada en una zona del Atlántico muy dinámica (paso de borrascas invernales, frentes activos, huracanes y fuertes gradientes térmicos por la corriente del Golfo), por lo que presenta gran variabilidad de oleaje, viento y presión sin quedarse plana.

image.png

    NOAA NDBC — Boya 41001 (stdmet, 2023–2025): Ficheros históricos (41001h2023.txt.gz, 41001h2024.txt.gz, 41001h2025.txt.gz) con observaciones meteorológicas y de oleaje (viento, altura significante de ola, periodos, dirección media, presión atmosférica y temperaturas de aire/agua).

