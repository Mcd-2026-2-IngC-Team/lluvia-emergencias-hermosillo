# Ingeniería de características en la práctica: de la obtención de datos al análisis de lluvia y llamadas al 911 en Hermosillo

*Cómo construimos el pipeline que integra ocho fuentes por fecha y colonia, desde la descarga y la limpieza hasta las características hidrográficas y el análisis.*

**Jorge Gámez López, Enrique Giottonini Herrera, Ana Patricia Hoyos López y Andrea Angélica Manzanares Muciño**  
Maestría en Ciencia de Datos, Universidad de Sonora

El archivo del 911 registra la colonia como texto libre. El Bachómetro, en cambio, trae coordenadas y fecha de atención. Y una publicación de Agua de Hermosillo puede mencionar varias colonias o traer la ubicación escrita dentro de una imagen. Para cruzar esas fuentes con la lluvia y los cauces de la ciudad, tuvimos que reconstruir dos referencias comunes: **el día local y la clave oficial de colonia**.

Con esos datos quisimos responder cuánto cambian los reportes al 911 cuando llueve, qué tipos de incidente aportan al aumento y cómo varía la respuesta según el entorno hidrográfico. La pregunta tiene una aplicación para Protección Civil y el C5, pero primero hubo que resolver cómo convertir archivos de orígenes distintos en unidades de análisis comparables.

## Fuentes y formatos de entrada

El inventario parte del corte del reporte técnico del **16 de noviembre de 2026**. Los periodos corresponden a cada insumo. La ventana común del análisis del 911 con lluvia se limita a enero de 2018–septiembre de 2025. Los archivos crudos sumaban 403,7 MB en el inventario, sin contar el CSV del PDU.

- **911.** Archivo `213.xlsx`, publicado por Marcelinux en Hugging Face bajo CC BY 4.0. Ocho hojas con 2.297.081 llamadas de 2018 a septiembre de 2025 y cuatro campos de origen: colonia, incidente, fecha y hora. [Dataset del 911](https://huggingface.co/datasets/Marcelinux/llamadas911_colonias_hermosillo_2018_2025)
- **Precipitación.** JSON de la API histórica de Open-Meteo, también bajo CC BY 4.0. Contiene precipitación acumulada y horas con precipitación para 3.195 días, de enero de 2018 a septiembre de 2026, en un punto de una malla de reanálisis. [API histórica](https://open-meteo.com/en/docs/historical-weather-api)
- **Bachómetro.** JSON anuales del Ayuntamiento de Hermosillo, de 2021 a 2026. Cada registro trae un punto, una descripción y una fecha de atención. El archivo del año en curso puede cambiar entre descargas. [Bachómetro](https://bachometro.hermosillo.gob.mx)
- **Colonias.** El DCAH 2025 del INEGI aporta 2.699 polígonos de asentamientos de Sonora y sus claves en un ZIP con shapefile y archivos auxiliares. [DCAH](https://www.inegi.org.mx/programas/dcah/)
- **Calles.** La capa de ejes viales `26e` del Marco Geoestadístico 2025 aporta 229.303 tramos de calle de Sonora en shapefile. [Marco Geoestadístico](https://www.inegi.org.mx/temas/mg/)
- **Red hidrográfica.** Shapefiles del INEGI a escala 1:50.000 de cuatro subcuencas: La Poza, Río Sonora–Hermosillo, La Manga y Río San Miguel. Los paquetes traen cinco capas de líneas, puntos y polígonos, con segmentos fechados entre 1998 y 2010. [Red Hidrográfica](https://www.inegi.org.mx/temas/hidrografia/)
- **Agua de Hermosillo.** Los avisos de Facebook se extrajeron con Apify. El snapshot contiene 5.200 publicaciones de diciembre de 2020 a septiembre de 2026 en CSV, junto con las imágenes y sus transcripciones generadas con PaddleOCR-VL.
- **PDU.** Transcribimos la tabla III.1 del PDU de Hermosillo 2025+ de IMPLAN a un CSV. Los nueve sectores y 74 distritos sirvieron para la primera sectorización, anterior a los contextos hidrográficos. [Documentación de los insumos externos](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/data/SNAPSHOT.md)

## Pipeline de ingesta y procesamiento

**`make download` reúne los archivos crudos.** El `Makefile` llama a `download_job`, que lee las fuentes, rutas y políticas de descarga de `params.yml`. Ejecuta seis ingestas en paralelo mediante `ThreadPoolExecutor`: 911, Open-Meteo, Bachómetro, colonias, calles y subcuencas. Cada ingesta escribe en su carpeta de `data/raw/` y deja un `FUENTE.txt` con la procedencia y el SHA-256 de los archivos. El Bachómetro vuelve a descargar el año en curso. Si alguna ingesta falla, el orquestador propaga el error al comando que lo llamó. [Código de ingesta](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/project_name/jobs/download_job.py)

**Los insumos congelados se restauran en `data/external/`.** Ahí entran las exportaciones de Facebook, las imágenes, su OCR y el CSV de equivalencias del 911 revisado a mano. Congelamos esos archivos porque el contenido de Facebook puede cambiar, los enlaces a imágenes expiran y el OCR depende del entorno de ejecución. `make verify-data` compara los archivos con los checksums versionados. El CSV del PDU se obtiene por separado y se usa solo para recuperar la sectorización exploratoria.

**`make data` construye los productos analíticos.** Primero ejecuta `download` como dependencia. Luego corre doce transformaciones en orden, de modo que estén disponibles los archivos que necesita cada job.

1. Procesa las publicaciones y construye el catálogo de colonias. Geocodifica los avisos con las publicaciones procesadas, la capa de asentamientos extraída en `data/interim/` y los ejes viales.
2. Consolida los JSON del Bachómetro, ejecuta el cruce histórico por nombre y genera la asignación espacial de baches a colonias. El análisis lee esta última.
3. Consolida las subcuencas, genera el recorte urbano y construye las características hidrográficas de cada colonia.
4. Limpia y agrupa las llamadas, asigna la clave de colonia y convierte el JSON de lluvia a una tabla diaria.

El último paso ejecuta `validate_data_job` sobre los archivos procesados. En el código actual, Pandera comprueba reglas como la unicidad de la fecha de precipitación, la correspondencia entre tipo y grupo del 911 y el orden de las tres distancias a cauces. Los checksums verifican la identidad de los insumos. Los esquemas comprueban estructura y coherencia del contenido. [Makefile](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/Makefile) · [Esquemas de validación](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/project_name/schemas.py)

## Qué limpiamos y qué obtuvimos de cada fuente

### Del Excel del 911 a una tabla de llamadas

Concatenamos las ocho hojas con Calamine y eliminamos siete filas incompletas. Seleccionamos manualmente 34 de las 475 etiquetas originales, según su relación con agua y terreno. Después unificamos variantes como «INUNDACIÓN» e «INUNDACIONES». El resultado fue `llamadas_911_hermosillo.csv`, con **4.176 filas, siete columnas y 28 tipos** distribuidos en cinco grupos.

Para asignar colonia normalizamos los nombres del 911 y del catálogo a mayúsculas, quitamos diacríticos y colapsamos espacios. Buscamos primero un nombre único del DCAH. Para variantes sin coincidencia consultamos una tabla revisada por el equipo, con 144 equivalencias aceptadas de 294 nombres revisados. Se asignaron 2.800 llamadas por catálogo y 562 por equivalencia. El campo `colonia_source` conserva ese origen. Cuatro asignaciones pertenecían a otras localidades del municipio, por lo que el análisis espacial pudo usar **3.358 de las 4.176 llamadas**. Los nombres ambiguos quedaron sin asignación.

### De las capas del INEGI a colonias y contextos hidrográficos

Del DCAH obtuvimos `colonias_hermosillo.csv` y su GeoPackage. El CSV guarda diez campos, entre ellos la clave geoestadística, el nombre normalizado, el área y el centroide. El GeoPackage conserva los polígonos en EPSG:4326 para visualización. De los **783 asentamientos del municipio**, 762 pertenecen a la localidad urbana `0001`. Del Marco Geoestadístico seleccionamos los **41.538 tramos de calle de esa localidad** para geocodificar los cruces mencionados en avisos.

Convertimos cada subcuenca a GeoPackage y consolidamos las cinco capas en `subc_hermosillo.gpkg`, conservando su procedencia. La capa de cauces `hl` contiene **46.518 tramos**. El recorte urbano deja 437 para describir la red dentro de la ciudad. Para calcular cercanía usamos el consolidado en EPSG:6372, en metros, con un margen de 5 km alrededor de los polígonos urbanos. Así entran también los cauces que pasan justo por fuera del límite.

Para cada centroide buscamos sus tres tramos más cercanos. Las tres distancias se agruparon en cuatro niveles de cercanía. Excluimos los tramos deshabilitados del resumen de atributos y construimos cinco variables por colonia: cercanía ordinal, mediana y máximo del orden de Strahler, y mediana y mínimo del nivel de corriente. Estandarizamos esas variables y aplicamos K-Means con cuatro grupos, elegidos por el método del codo en la exploración. `colonias_contexto_hidrografico.csv` conserva **762 filas y 15 columnas**, incluidos los identificadores y las distancias de los tramos, las variables derivadas y la etiqueta de contexto. Las llamadas entran después, al evaluar cada grupo. [Código de construcción de contextos](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/project_name/hydro_context.py)

### De avisos, puntos y lluvia a tablas con granularidad definida

**Agua de Hermosillo.** Unimos publicaciones y OCR por `postId`, convertimos las fechas a `America/Hermosillo` y clasificamos el texto con reglas de palabras clave para emergencias, cortes programados, restablecimientos y pipas, además de una categoría residual. `publicaciones_aguah.csv` contiene una fila por publicación y 32 columnas. En otro job buscamos nombres de colonias y expresiones de cruces de calle en el texto y el OCR. Para los cruces usamos nombres de vialidades con tolerancia a errores de OCR y una separación máxima de 50 m entre tramos para aceptar el cruce. `ubicaciones_aviso.csv` contiene **16.261 menciones en ocho columnas**, con colonia asignada en el 97,6 %. Las menciones describen lo que el organismo publicó.

**Bachómetro.** Concatenamos los JSON y convertimos fecha y coordenadas. `baches_hermosillo.csv` conserva **39.018 registros** en el corte procesado, incluidas observaciones repetidas y puntos fuera del recuadro urbano detectados en el exploratorio. Para `baches_hermosillo_filled.csv` probamos primero si el punto cae dentro de un polígono y, después, asignamos el asentamiento más cercano si está a 500 m o menos. Quedaron 599 registros sin colonia. Usamos la fecha de atención para describir el trabajo registrado y la ubicación para comparar territorios. El momento de aparición del bache queda fuera de la fuente.

**Precipitación.** Pasamos los arreglos del JSON a `precipitacion_hermosillo.csv`, con una fila por día local y seis campos: fecha, milímetros, horas de precipitación, año, mes e indicador de al menos 1 mm. La serie descargada contiene 3.195 días consecutivos y completos. El indicador diario y la definición de ventana húmeda para el análisis son variables distintas.

## Esquema de los datos procesados

Los productos viven en CSV y GeoPackage bajo `data/processed/`. El esquema describe cómo se unen sus entidades en los jobs y notebooks.

- **Por colonia.** `colonias_hermosillo.colonia_id` identifica un asentamiento y se repite en las llamadas, los baches y las menciones de avisos asociados con él. Se conserva la posibilidad de que un registro quede sin asignación. El contexto hidrográfico tiene una fila por colonia urbana y apunta a tres valores de `hl.ID` en la red consolidada.
- **Por publicación.** `publicaciones_aguah.post_id` identifica una publicación y se repite en `ubicaciones_aviso.post_id` cuando un aviso menciona varios lugares. Esta distinción evita confundir el número de publicaciones con el número de ubicaciones mencionadas.
- **Por fecha.** `precipitacion_hermosillo.date` identifica un día y se cruza con uno o varios registros del 911, del Bachómetro o de los avisos una vez alineadas las fechas locales. La serie de lluvia aporta el mismo valor a todas las colonias. El 911 aporta llamadas individuales sin un identificador para deduplicar incidentes.

Antes de contar por colonia, importa revisar las asignaciones disponibles. Antes de rellenar días sin llamadas con cero, importa limitar el calendario al periodo cubierto. Estas dos decisiones conservan la diferencia entre un dato faltante y un conteo observado de cero. [Esquema completo y diccionarios de datos](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/references/esquema_datos.md)

## Análisis: de las tablas integradas a tres resultados

Para los resultados conjuntos usamos **4.092 llamadas** de inundación, terreno, drenaje y fenómenos hidrometeorológicos, tras excluir los ahogamientos. Medimos la carga por intensidad de lluvia del mismo día y, aparte, la respuesta en una ventana móvil del día en curso y los siete anteriores. La ventana es húmeda si contiene al menos un día con 10 mm o más y seca si todos quedan debajo de 1 mm. Las ventanas intermedias quedan fuera de esa comparación. Comparamos los promedios de ambas clases en junio–octubre y también dentro de los meses calendario que tenían las dos clases.

### 1. Más lluvia en el día, más llamadas en promedio

![Promedio de llamadas del mismo día por categoría de lluvia.](img/historia/2_intensidad.png)

*Figura 1. Promedios por intensidad de lluvia en junio–octubre. Fuente: notebook 09.*

El promedio pasó de **1,7 llamadas** en días con menos de 1 mm a **16,8** con 20 a menos de 40 mm. La segunda categoría contiene diez días. Con 40 mm o más el promedio fue de **18,7**, calculado sobre seis días. Esa diferencia dimensiona la carga observada y el tamaño de muestra limita la precisión en el extremo de la gráfica.

### 2. Inundaciones y árboles caídos explican buena parte del aumento

![Diferencia de llamadas diarias entre ventanas húmedas y secas por tipo de incidente.](img/historia/4_tipos.png)

*Figura 2. Llamadas adicionales por día, desagregadas por tipo. Fuente: notebook 09.*

La comparación de ventanas en temporada reunió 167 días húmedos y 586 secos. El promedio diario de llamadas del **grupo de inundación directa** fue **21,7 veces** el de los días secos, frente a **3,66** para terreno y **2,47** para drenaje. Esta razón es sensible al nivel de referencia: el grupo de inundación promedió apenas 0,06 llamadas en los días secos. En números absolutos, la etiqueta específica de inundación y la de árbol caído aportaron alrededor de **1,2 llamadas adicionales por día cada una**.

### 3. La respuesta varía según el contexto hidrográfico

![Razón de llamadas en ventanas húmedas y secas por contexto, con intervalos bootstrap del 90 %.](img/contexto/respuesta_contexto.png)

*Figura 3. Comparación dentro del mismo mes por contexto hidrográfico. Fuente: notebook 10.*

Para cada contexto dividimos la suma de los promedios húmedos de los meses comparables entre la suma de sus promedios secos. Remuestreamos meses completos 2.000 veces para calcular los intervalos del 90 %. La razón fue **3,49 junto a colectores** (1,72–7,18) y **1,45 lejos de la red** (0,98–2,18). Los intervalos se solapan. La lluvia proviene de un único punto de la malla, la red representa cauces naturales y cerca de una quinta parte de los registros seleccionados quedó sin ubicación urbana. Estas restricciones limitan lo que podemos atribuir al entorno hidrográfico.

## Reproducibilidad y cierre

Desde la raíz del repositorio, `uv sync` instala el entorno versionado. Tras restaurar el snapshot privado según `data/SNAPSHOT.md`, `make verify-data` revisa los insumos y `make data` construye y valida las salidas. Los notebooks **08**, **09** y **10** documentan la selección de fuentes, el análisis temporal y el cruce por contexto. Las cifras de tamaño y cobertura corresponden al corte del reporte. Una nueva descarga del Bachómetro puede producir un total distinto.

La contribución de ingeniería está en poder rastrear cada comparación hasta su unidad de observación, su regla de limpieza y su llave de integración. Ese rastro permitiría incorporar lluvia por zona o infraestructura pluvial en una etapa posterior y evaluar cuánto cambian los resultados con datos más detallados. [Repositorio](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas) · [Reporte técnico](https://github.com/Mcd-2026-2-IngC-Team/proyecto-ingenieria-de-caracteristicas/blob/main/docs/reporte_tecnico/reporte_tecnico.pdf) · [Historia web interactiva](https://mcd-2026-2-ingc-team.github.io/proyecto-ingenieria-de-caracteristicas/)
