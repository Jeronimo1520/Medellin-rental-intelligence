# Medellín Rental Intelligence

## Documento maestro de contexto, arquitectura y estado del proyecto

**Versión:** 1.0\
**Fecha de documentación:** 30 de diciembre de 2026\
**Estado general:** Ingesta Bronze inicial completada para Aptología y
GeoMedellín; perfilamiento geográfico en curso; diseño de Silver en
preparación.

------------------------------------------------------------------------

## 1. Resumen ejecutivo

**Medellín Rental Intelligence (MRI)** es un proyecto de ingeniería de
datos orientado a construir una plataforma analítica sobre el mercado de
vivienda en arriendo de Medellín, Colombia.

El proyecto busca recopilar, conservar, transformar, integrar y analizar
información de ofertas de arriendo junto con información geográfica y
administrativa oficial. El resultado esperado es una base analítica
confiable que permita estudiar precios ofertados, distribución
territorial, características de los inmuebles y diferencias entre
barrios, comunas y corregimientos.

La solución se está construyendo en **Databricks**, utilizando una
arquitectura **Medallion (Bronze, Silver y Gold)**, almacenamiento Delta
Lake y un modelo dimensional para consumo analítico. El dashboard final
se planea implementar con **Databricks AI/BI Dashboards (Lakeview)**.

El proyecto no pretende representar automáticamente el precio de las
transacciones efectivamente cerradas. Los datos de Aptología representan
principalmente **precios de oferta publicados**. Esta distinción debe
mantenerse en los análisis y visualizaciones.

### Estado resumido

  -----------------------------------------------------------------------
  Área                                Estado
  ----------------------------------- -----------------------------------
  Diseño inicial de arquitectura      Definido

  Ingesta de anuncios Aptología       Implementada y validada

  Ingesta de estadísticas por barrio  Implementada y validada
  Aptología                           

  Ingesta de barrios GeoMedellín      Implementada y validada

  Ingesta de comunas y corregimientos Implementada y validada
  GeoMedellín                         

  Perfilamiento y validación          En curso
  geográfica                          

  Transformaciones Silver             Siguiente etapa

  Integración Aptología--GeoMedellín  Pendiente

  Modelo dimensional Gold             Pendiente

  Dashboard Lakeview                  Pendiente

  Enriquecimiento con                 Posible etapa posterior
  Catastro/DANE/OIME                  
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Propósito y objetivos

### 2.1 Propósito

Construir una solución de datos reproducible y trazable que permita
comprender el mercado de arriendos residenciales de Medellín a partir de
fuentes de oferta inmobiliaria y datos geográficos oficiales.

El proyecto también funciona como un caso práctico de ingeniería de
datos: debe demostrar capacidad para diseñar pipelines de ingesta,
administrar datos semiestructurados y estructurados, aplicar controles
de calidad, modelar información y habilitar productos analíticos.

### 2.2 Objetivos funcionales

1.  Recopilar anuncios de inmuebles en arriendo en Medellín.
2.  Capturar estadísticas agregadas de precios por barrio y tipo de
    inmueble.
3.  Incorporar límites y códigos oficiales de barrios, comunas y
    corregimientos.
4.  Estandarizar e integrar las fuentes sin perder su procedencia.
5.  Analizar precios ofertados por barrio, comuna, tipo de inmueble y
    características disponibles.
6.  Permitir análisis temporales mediante snapshots de mercado.
7.  Publicar resultados en un dashboard interactivo.
8.  Dejar una base técnica preparada para incorporar nuevas fuentes y
    capacidades analíticas.

### 2.3 Preguntas que el producto final debería ayudar a responder

-   ¿Cómo se distribuyen los precios ofertados de arriendo en Medellín?
-   ¿Qué diferencias existen entre barrios y comunas?
-   ¿Cómo varía el precio según el tipo de inmueble?
-   ¿Qué relación se observa entre precio, área y características del
    inmueble?
-   ¿Qué barrios presentan mayor cantidad de anuncios disponibles en la
    fuente?
-   ¿Cómo cambian los indicadores de mercado entre snapshots?
-   ¿Dónde se concentran geográficamente las ofertas?
-   ¿Qué zonas muestran precios ofertados relativamente altos o bajos
    frente a otras zonas comparables?

Estas preguntas deben responderse respetando la cobertura, el sesgo y
las limitaciones de las fuentes.

------------------------------------------------------------------------

## 3. Herramientas y tecnologías

### 3.1 Plataforma de datos

-   **Databricks:** entorno principal para desarrollar y ejecutar los
    procesos de ingeniería de datos.
-   **Apache Spark / PySpark:** lectura, estructuración, validación y
    transformación distribuida.
-   **Spark SQL:** consultas y controles de calidad.
-   **Delta Lake:** persistencia transaccional de tablas Bronze y
    futuras tablas Silver/Gold.
-   **Unity Catalog:** organización y gobierno lógico de catálogos,
    esquemas, tablas y volúmenes.
-   **Databricks Volumes:** almacenamiento de archivos JSON originales.
-   **Databricks SQL Editor:** ejecución de consultas de exploración,
    profiling y validación.
-   **Databricks AI/BI Dashboards (Lakeview):** herramienta prevista
    para el dashboard final.

### 3.2 Lenguajes y librerías

-   **Python:** lógica de extracción, consumo de APIs, serialización,
    hashes y orquestación dentro de notebooks.
-   **PySpark:** construcción de DataFrames, esquemas explícitos,
    validación y escritura Delta.
-   **SQL:** profiling, auditorías, joins, controles de integridad y
    consultas analíticas.
-   **Requests:** consumo de endpoints HTTP/REST.
-   **`json`:** serialización y lectura de respuestas JSON.
-   **`hashlib`:** generación de hashes SHA-256 para identificar cambios
    y apoyar la trazabilidad.
-   **`uuid`:** generación de identificadores únicos de ejecución
    (`run_id`).
-   **`datetime` y `timezone`:** tratamiento de marcas de tiempo,
    preferiblemente en UTC.

No todas estas librerías se utilizan en todos los notebooks. La
selección depende de la tarea de cada proceso.

### 3.3 Fuentes de datos

  -----------------------------------------------------------------------
  Fuente                  Tipo                    Uso en el proyecto
  ----------------------- ----------------------- -----------------------
  Aptología               API inmobiliaria        Anuncios y estadísticas
                                                  agregadas de arriendo

  GeoMedellín             ArcGIS REST API oficial Barrios, comunas,
                                                  corregimientos y
                                                  geometrías

  Catastro                Fuente institucional    Posible enriquecimiento
                          prevista                de información predial

  DANE / OIME             Fuentes institucionales Posible contexto
                          previstas               demográfico,
                                                  socioeconómico y
                                                  territorial
  -----------------------------------------------------------------------

Catastro, DANE y OIME son fuentes contempladas para etapas posteriores;
no deben presentarse como integradas actualmente.

------------------------------------------------------------------------

## 4. Arquitectura general

Se adoptó una arquitectura Medallion:

``` text
External Sources
    |
    +---------------------+
    |                     |
 Aptología             GeoMedellín
    |                     |
    +----------+----------+
               |
          BRONZE
     Raw JSON + Delta tables
               |
             SILVER
   Standardization and integration
               |
              GOLD
   Dimensional and analytical model
               |
       Databricks Lakeview
               |
       Analytical dashboard
```

### 4.1 Bronze --- datos originales y trazabilidad

Responsabilidades:

-   Capturar las respuestas de las fuentes.
-   Conservar archivos originales o respuestas completas en formato
    JSON.
-   Estructurar los registros en tablas Delta alineadas con cada fuente
    y entidad.
-   Incorporar metadatos técnicos de procedencia.
-   Registrar cada ejecución en una tabla de auditoría.
-   Evitar que la normalización de negocio modifique la evidencia
    original.

Bronze es una capa de conservación y trazabilidad. No debe confundirse
con una capa de datos limpios.

### 4.2 Silver --- datos estandarizados e integrados

Responsabilidades previstas:

-   Normalizar nombres, códigos, fechas y tipos de datos.
-   Validar unicidad, completitud y consistencia.
-   Clasificar y tratar entidades geográficas especiales.
-   Relacionar barrios con comunas y corregimientos.
-   Estandarizar los anuncios inmobiliarios.
-   Gestionar cambios en anuncios mediante una estrategia histórica
    adecuada.
-   Mantener linaje hacia los registros Bronze.

Silver no debe borrar anomalías sin explicación ni introducir
correcciones manuales sin evidencia.

### 4.3 Gold --- modelo analítico

Se prevé un modelo dimensional con tablas de hechos y dimensiones,
preparado para el dashboard.

Diseño preliminar:

-   `fact_rental_listings`
-   `fact_rental_market_snapshots`
-   `dim_neighborhood`
-   `dim_commune`
-   `dim_property_type`
-   `dim_date`
-   `vw_rental_market_overview`

El esquema definitivo dependerá de las transformaciones y reglas que se
validen en Silver.

------------------------------------------------------------------------

## 5. Organización de Unity Catalog

Catálogo:

``` text
medellin_rental
```

Esquemas previstos:

``` text
medellin_rental/
├── bronze/
├── silver/
└── gold/
```

### 5.1 Tablas Bronze implementadas

  ----------------------------------------------------------------------------------------
  Tabla                                    Contenido               Estado
  ---------------------------------------- ----------------------- -----------------------
  `bronze.ingestion_runs`                  Auditoría de            Existe y se reutiliza
                                           ejecuciones             

  `bronze.aptologia_listings_raw`          Snapshots de anuncios   Implementada y validada

  `bronze.aptologia_neighborhoods_raw`     Estadísticas por barrio Implementada y validada

  `bronze.geomedellin_neighborhoods_raw`   Registros geográficos   Implementada y validada
                                           clasificados por la     
                                           extracción como barrios 

  `bronze.geomedellin_communes_raw`        Comunas y               Implementada y validada
                                           corregimientos,         
                                           incluidos registros     
                                           especiales de la capa   
  ----------------------------------------------------------------------------------------

Tabla contemplada, pero aún no implementada:

-   `bronze.aptologia_market_snapshots_raw`: nombre reservado para una
    futura captura de snapshots de mercado si se desarrolla un proceso
    separado de las estadísticas por barrio existentes.

Fuentes futuras, no implementadas:

-   `bronze.catastro_properties_raw`
-   `bronze.catastro_stratification_raw`

### 5.2 Tablas Silver previstas

``` text
medellin_rental.silver/
├── neighborhoods
├── communes
├── neighborhood_mapping
├── rental_listings
├── rental_listings_history
└── rental_market_daily
```

Estas son propuestas de diseño, no tablas que deban considerarse
creadas.

### 5.3 Tablas Gold previstas

``` text
medellin_rental.gold/
├── fact_rental_listings
├── fact_rental_market_snapshots
├── dim_neighborhood
├── dim_commune
├── dim_property_type
├── dim_date
└── vw_rental_market_overview
```

------------------------------------------------------------------------

## 6. Almacenamiento de archivos originales

Los JSON se conservan en Unity Catalog Volumes.

Ruta base:

``` text
/Volumes/medellin_rental/bronze/raw/
```

Organización implementada:

``` text
raw/
├── aptologia/
│   ├── listings/
│   └── neighborhoods/
└── geomedellin/
    ├── neighborhoods/
    └── communes/
```

Los archivos se organizan por fuente, entidad y ejecución. Los nombres
de directorios y archivos incluyen identificadores de ejecución cuando
corresponde.

Ejemplo de anuncios:

``` text
/Volumes/medellin_rental/bronze/raw/aptologia/listings/
```

Ejemplo de barrios:

``` text
/Volumes/medellin_rental/bronze/raw/geomedellin/neighborhoods/
```

Ejemplo de comunas:

``` text
/Volumes/medellin_rental/bronze/raw/geomedellin/communes/
```

La conservación de JSON permite volver a procesar los datos sin depender
de que la API siga entregando exactamente la misma respuesta.

------------------------------------------------------------------------

## 7. Convenciones de desarrollo

Se estableció una convención de idioma para mantener consistencia en el
repositorio:

-   Nombres de notebooks: inglés.
-   Variables y funciones: inglés.
-   Comentarios: inglés.
-   Markdown dentro de notebooks: inglés.
-   Nombres de tablas y columnas: inglés, salvo nombres de atributos
    originales que se preservan por trazabilidad.
-   Mensajes de logs y salidas del código: inglés.
-   Explicaciones de trabajo y tutoría: español.

No se deben mezclar idiomas dentro de un mismo notebook.

### 7.1 Convenciones técnicas

-   Utilizar UTC para marcas de tiempo de ingesta.
-   Generar un `run_id` único por ejecución.
-   Definir esquemas explícitos en PySpark cuando la estructura sea
    conocida.
-   Conservar el payload original.
-   Preservar metadatos de linaje.
-   Utilizar SHA-256 para hashes de payload.
-   Validar los DataFrames antes de persistirlos.
-   Registrar éxito o fallo en `ingestion_runs`.
-   Utilizar operaciones idempotentes para evitar duplicaciones al
    reejecutar una misma ejecución.
-   No actualizar registros de snapshots Bronze ya insertados.

### 7.2 Metadatos comunes de Bronze

Las tablas de entidades incluyen, según el proceso:

  -----------------------------------------------------------------------
  Columna                             Propósito
  ----------------------------------- -----------------------------------
  `_source_system`                    Fuente de origen

  `_source_endpoint`                  Endpoint o recurso consultado

  `_ingestion_timestamp`              Momento de ingesta

  `_run_id`                           Identificador de ejecución

  `_source_record_id`                 Identificador del registro en la
                                      fuente

  `_raw_file_path`                    Ruta del JSON original

  `_payload_hash`                     Hash SHA-256 del payload

  `_source_schema_version`            Versión del esquema utilizado para
                                      estructurar la respuesta
  -----------------------------------------------------------------------

Algunas tablas pueden tener atributos adicionales de la fuente o
metadatos específicos.

### 7.3 Auditoría de ingestas

El notebook `00_Bronze_Setup` crea esta tabla junto con el catálogo, el
esquema y el Volume. Debe ejecutarse una vez por entorno, antes de
cualquier ingesta.

Tabla:

``` text
medellin_rental.bronze.ingestion_runs
```

Esquema utilizado:

  Columna              Descripción
  -------------------- ---------------------------------------------
  `run_id`             Identificador de ejecución
  `source_system`      Fuente
  `source_endpoint`    Endpoint
  `city`               Ciudad
  `operation`          Operación consultada
  `property_type`      Tipo de inmueble o categoría, cuando aplica
  `started_at`         Inicio
  `finished_at`        Finalización
  `status`             Estado de ejecución
  `pages_requested`    Páginas solicitadas, cuando aplica
  `records_received`   Registros recibidos
  `records_written`    Registros persistidos
  `raw_path`           Ruta de datos originales
  `error_message`      Mensaje de error, si existe

Los campos que no aplican a una fuente o proceso pueden quedar en
`NULL`. Por ejemplo, una extracción ArcGIS sin paginación de anuncios no
necesita informar `pages_requested`.

La auditoría no almacena los payloads; registra la ejecución y sus
resultados.

------------------------------------------------------------------------

## 8. Principios de ingeniería de datos aplicados

### 8.1 Medallion Architecture

Separación de responsabilidades entre datos originales (Bronze), datos
estandarizados (Silver) y datos orientados al consumo (Gold).

### 8.2 Source-aligned ingestion

Las tablas Bronze se organizan por fuente y entidad. No se mezclan
payloads heterogéneos en una tabla genérica.

### 8.3 Raw data preservation

Se conservan las respuestas originales para reproducibilidad, auditoría
y reprocesamiento.

### 8.4 Data lineage

Cada registro estructurado puede rastrearse hasta su fuente, endpoint,
archivo y ejecución.

### 8.5 Idempotency

La persistencia utiliza claves de ejecución y de registro para que
reejecutar el mismo proceso no duplique filas.

En los procesos Bronze implementados, el `MERGE` se realiza por:

``` text
(_run_id, _source_record_id)
```

### 8.6 Immutable Bronze snapshots

Los registros de una ejecución ya persistida no se actualizan. Las tablas
Bronze solo reciben inserciones, con una de estas estrategias:

-   **Snapshot completo (anuncios de Aptología):** cada ejecución guarda
    todo lo observado. Una fila repetida es evidencia de que la oferta
    seguía publicada.
-   **Snapshot completo solo si hay cambios (GeoMedellín):** se compara el
    conjunto recibido con el último snapshot guardado. Si algún registro
    es nuevo, cambió o desapareció, se guarda el conjunto completo; si no,
    no se inserta nada. Cada `_run_id` guardado es un mapa completo y
    Silver debe usar el más reciente.
-   **Incremental (estadísticas por barrio de Aptología):** cada registro
    ya trae su fecha de snapshot, así que solo se insertan los nuevos o
    los que difieren de su última versión guardada. Una ejecución sin
    novedades es exitosa y escribe cero registros.

### 8.7 Explicit schemas

Se utilizan esquemas explícitos para controlar tipos, nulabilidad y
estructura, evitando depender únicamente de inferencia automática.

### 8.8 Data quality

Se ejecutan controles de:

-   Completitud.
-   Unicidad.
-   Integridad referencial.
-   Validez de tipos y formatos.
-   Consistencia de metadatos.
-   Estructura de geometrías.
-   Distribución y clasificación de registros.

### 8.9 Incremental and historical processing

Los snapshots permiten comparar datos entre ejecuciones. En anuncios se
prevé mantener historial en Silver, porque las ofertas pueden cambiar.

### 8.10 Separation of concerns

Se separan adquisición, auditoría, almacenamiento raw, profiling,
transformación y consumo analítico.

### 8.11 Schema evolution

El diseño debe tolerar cambios en las fuentes sin perder la evidencia
original. Los cambios de esquema deben identificarse y gestionarse
explícitamente.

### 8.12 Reproducibility

La combinación de JSON raw, `run_id`, hashes, esquemas y auditoría
permite repetir transformaciones y explicar de dónde provienen los
resultados.

------------------------------------------------------------------------

## 9. Fuente Aptología

### 9.1 Papel dentro del proyecto

Aptología proporciona información relacionada con el mercado
inmobiliario de arriendo. Se utiliza para obtener:

1.  Anuncios individuales de inmuebles.
2.  Estadísticas agregadas por barrio y tipo de inmueble.

Los datos describen ofertas publicadas en la fuente, no necesariamente
contratos celebrados ni precios finales de transacción.

### 9.2 Ingesta de anuncios

**Actualización del 30 de diciembre de 2026:** el notebook se rediseñó con
paginación controlada y se ejecutó con 50 páginas por tipo de inmueble,
con 3.547 anuncios. Los resultados detallados de esta sección
corresponden a la prueba inicial de 112 registros.

Comportamiento observado en la API:

-   Entrega hasta 24 anuncios por página, aunque se solicite un `limit`
    de 50.
-   Solo son válidas las páginas 0 a 200. Desde la 201 devuelve de nuevo
    la página 0, sin error.
-   `hay_mas` puede ser `true` aunque no haya más resultados, y pueden
    aparecer páginas vacías intermedias.
-   Los anuncios se ordenan del más nuevo al más antiguo. El total
    reportado fue de unos 84.300 apartamentos, 11.800 casas y 4.100
    apartaestudios.

Por tanto, cada ejecución es una muestra de anuncios recientes. El valor
predeterminado es de 50 páginas por tipo de inmueble.

Notebook:

``` text
01_Aptologia_Listings_Ingestion
```

Tabla:

``` text
medellin_rental.bronze.aptologia_listings_raw
```

Ruta raw:

``` text
/Volumes/medellin_rental/bronze/raw/aptologia/listings/
```

Parámetros utilizados en la ejecución inicial:

``` python
PROPERTY_TYPES = [
    "apartamento",
    "casa",
    "apartaestudio"
]

MAX_PAGES = 2
PAGE_SIZE = 50
```

La extracción se realizó para:

-   Ciudad: Medellín.
-   Operación: arriendo.
-   Tipos: apartamento, casa y apartaestudio.
-   Dos páginas por tipo como prueba inicial.

La ejecución registrada fue:

``` text
run_id:
cce06b4d-06cf-41b7-b507-4b3dff2db99c

status: SUCCESS
pages_requested: 6
records_received: 112
records_written: 112
```

Distribución obtenida:

  Tipo de inmueble     Registros
  ------------------ -----------
  Apartamento                 48
  Casa                        32
  Apartaestudio               32
  **Total**              **112**

Validaciones realizadas:

-   112 registros recibidos y escritos.
-   112 identificadores únicos.
-   Sin duplicados en la ejecución.
-   Sin precios nulos.
-   Un registro con área faltante.
-   Cuatro registros con barrio faltante.
-   Cinco registros con al menos una de esas deficiencias.
-   Completitud aproximada de los campos evaluados: 98,2 %.

La muestra está limitada a dos páginas por tipo. Por tanto, no
representa la totalidad del mercado de Medellín.

Estadísticas observadas en la muestra inicial:

  Tipo              Promedio mensual   Mediana mensual   Área promedio
  --------------- ------------------ ----------------- ---------------
  Apartamento            \$3.829.167       \$3.250.000       101,79 m²
  Apartaestudio          \$2.585.769       \$1.775.000        39,52 m²
  Casa                   \$5.284.375       \$3.500.000       146,56 m²

Estas cifras describen exclusivamente la muestra extraída y no deben
presentarse como estimaciones representativas de todo Medellín.

### 9.3 Estructura y persistencia de anuncios

La tabla raw conserva atributos del anuncio, entre ellos:

-   `listing_id`
-   `title`
-   `property_type`
-   `monthly_price`
-   `area_m2`
-   `neighborhood`
-   `city`
-   `portal`
-   `listing_url`
-   `_payload_hash`

También incorpora los metadatos comunes de Bronze.

El identificador de origen se deriva de `listing_id`. El hash se calcula
sobre el payload JSON. El JSON original se conserva en Volumes.

La persistencia es idempotente por ejecución y registro, mediante
`MERGE` sobre:

``` text
target._run_id = source._run_id
AND target._source_record_id = source._source_record_id
```

El `MERGE` solo inserta. Un cambio en un anuncio aparece como una fila
nueva en una ejecución posterior, con el mismo `listing_id`. Dentro de una
ejecución se conserva una sola fila por anuncio.

### 9.4 Ingesta de estadísticas por barrio

**Estado al 30 de diciembre de 2026:** ejecutada en Databricks por el
usuario. La tabla contiene 568 filas y 246 barrios distintos. Cada fila
representa un barrio, un tipo de inmueble y una fecha de snapshot; por eso
un barrio puede aparecer hasta tres veces por fecha.

**Carga incremental:** implementada el mismo día y validada en Databricks:
una nueva ejecución no duplicó los barrios. Cada registro se compara con su última versión guardada
mediante `_source_record_id` y `_payload_hash`, y solo se insertan los
nuevos o modificados. Si Aptología corrige una fecha ya guardada, se
conservan ambas versiones y Silver debe usar la más reciente.

Notebook:

``` text
02_Aptologia_Neighborhoods_Ingestion
```

Tabla:

``` text
medellin_rental.bronze.aptologia_neighborhoods_raw
```

Ruta raw:

``` text
/Volumes/medellin_rental/bronze/raw/aptologia/neighborhoods/
```

Endpoint utilizado:

``` text
/api/abierta/barrios
```

Parámetros conceptuales:

-   `ciudad=medellin`
-   `operacion=arriendo`
-   `tipo=apartamento`, `casa` o `apartaestudio`

La respuesta contiene información de ciudad, operación, tipo, fecha,
barrios, licencia y atribución.

Atributos de barrio observados:

-   `barrio`
-   `fecha`
-   `avisos`
-   `p25`
-   `mediana`
-   `p75`
-   `minimo`
-   `maximo`
-   `con_parqueadero`
-   `con_telefono`
-   `fuentes`
-   `habitaciones`
-   `mediana_por_tamano`

Los atributos `habitaciones` y `mediana_por_tamano` contienen
estructuras tipo mapa. Se definieron esquemas explícitos con `MapType`.

Snapshot observado:

``` text
fecha: 2026-11-07
```

Cantidad de registros:

  Tipo              Barrios reportados
  --------------- --------------------
  Apartamento                      245
  Casa                             246
  Apartaestudio                     77
  **Total**                    **568**

El identificador de origen se construye con tipo de inmueble, barrio y
fecha del snapshot:

``` text
property_type | barrio | snapshot_date
```

Los valores nulos en estadísticas opcionales no se reemplazan
arbitrariamente por cero. Un valor ausente no equivale a un valor
numérico igual a cero.

### 9.5 Licencia y atribución de Aptología

**Discrepancia pendiente (30 de diciembre de 2026):** la página de datos
abiertos de Aptología declara CC BY 4.0, pero la API devuelve
`© Aptologia` en el campo `licencia`. Bronze conserva el valor recibido y
se mantiene la atribución visible. Debe confirmarse con Aptología antes de
publicar el dashboard.

Los términos compartidos por el usuario indican que los datos, CSV, API,
índice y gráficas están disponibles bajo **Creative Commons Attribution
4.0 International (CC BY 4.0)**.

La reutilización requiere atribución adecuada. Para el proyecto se
acordó:

1.  Mostrar una atribución visible junto a cada cifra, tabla o gráfica
    derivada de Aptología.
2.  Utilizar el enlace específico de ciudad, barrio o índice que
    corresponda al dato.
3.  Cuando se transformen o combinen datos, utilizar una formulación
    equivalente a: **«Cálculos propios con datos de Aptología»**.
4.  No sugerir que Aptología respalda o avala el proyecto.
5.  Conservar en Bronze los metadatos de licencia y atribución recibidos
    por la API.
6.  Propagar la procedencia a Silver y Gold para que el dashboard pueda
    mostrar la atribución correcta.

La atribución metodológica general no reemplaza la atribución visible
junto a los resultados.

La atribución de Aptología no debe aplicarse a resultados derivados
exclusivamente de GeoMedellín.

------------------------------------------------------------------------

## 10. Fuente GeoMedellín

### 10.1 Papel dentro del proyecto

GeoMedellín proporciona información geográfica y administrativa oficial
de Medellín mediante un servicio ArcGIS REST.

Servicio:

``` text
https://www.medellin.gov.co/servidormapas/rest/services/
mapas_nacionales/VC_Limite_Politico_Admtivo/MapServer
```

Sistema de referencia espacial:

``` text
EPSG:9377
```

El servicio expone, entre otras, dos capas relevantes:

  -----------------------------------------------------------------------------------
                      Layer ID Capa                  Clasificación
  ---------------------------- --------------------- --------------------------------
                             0 Barrios y Veredas     `subtipo_barriovereda`: 1
                                                     barrio, 2 vereda

                             1 Comunas y             `subtipo_comunacorregimiento`: 1
                               Corregimientos        comuna, 2 corregimiento
  -----------------------------------------------------------------------------------

Las capas contienen geometrías poligonales de ArcGIS
(`esriGeometryPolygon`) con anillos (`rings`).

### 10.2 Ingesta de barrios

**Actualización del 30 de diciembre de 2026:** los notebooks de barrios y
de comunas se rediseñaron con controles que detienen la carga, auditoría
de fallos y persistencia solo cuando el mapa cambia. Las tablas y sus
esquemas no cambian. El usuario validó ambos en Databricks. La
exploración inicial de la fuente se retiró de los notebooks: sus hallazgos
se resumen en esta sección y el código queda en el historial de Git.

Notebook:

``` text
01_GeoMedellin_Neighborhoods_Ingestion
```

Tabla:

``` text
medellin_rental.bronze.geomedellin_neighborhoods_raw
```

Ruta raw:

``` text
/Volumes/medellin_rental/bronze/raw/geomedellin/neighborhoods/
```

Configuración relevante:

``` python
LAYER_ID = 0
ENDPOINT = f"/{LAYER_ID}/query"

SOURCE_SYSTEM = "geomedellin"
CITY = "medellin"
ENTITY_TYPE = "neighborhood"

WHERE_CLAUSE = "subtipo_barriovereda = 1"

OUT_FIELDS = "*"
RETURN_GEOMETRY = True
OUTPUT_FORMAT = "json"
RUN_ID = str(uuid.uuid4())
```

La condición filtra exclusivamente registros clasificados como barrio.
Aunque la capa se denomina "Barrios y Veredas", la extracción
implementada no incluye veredas.

Resultado:

``` text
records_received: 271
```

Validaciones realizadas:

-   271 registros.
-   271 `objectid` únicos.
-   271 códigos únicos.
-   271 identificaciones únicas en la validación inicial.
-   Sin nombres, códigos o geometrías faltantes en la extracción
    inicial.
-   Sin duplicados detectados.
-   Geometrías con estructura JSON y `rings`.

Campos de origen estructurados:

-   `objectid`
-   `codigo`
-   `nombre`
-   `identificacion`
-   `limitecomunacorregimientoid`
-   `limitemunicipioid`
-   `subtipo_barriovereda`
-   `fecha_actualizacion`
-   `st_area(shape)`
-   `st_perimeter(shape)`
-   `shape`

En la tabla Bronze:

-   `st_area(shape)` se almacena como `area_shape`.
-   `st_perimeter(shape)` se almacena como `perimeter_shape`.
-   La geometría original se conserva como JSON en `geometry`.
-   `fecha_actualizacion`, expresada por ArcGIS en milisegundos Unix, se
    convierte a timestamp.
-   El hash se calcula sobre atributos y geometría.

Esquema estructurado de 19 columnas:

``` text
objectid                  Long
codigo                    String
nombre                    String
identificacion            String
limitecomunacorregimientoid String
limitemunicipioid         String
subtipo_barriovereda      Integer
fecha_actualizacion       Timestamp
area_shape                Double
perimeter_shape           Double
geometry                  String
_source_system            String
_source_endpoint          String
_ingestion_timestamp      Timestamp
_run_id                   String
_source_record_id         String
_raw_file_path            String
_payload_hash             String
_source_schema_version    String
```

La tabla se persiste en Delta mediante `MERGE` por
`(_run_id, _source_record_id)`, insertando registros nuevos y sin
actualizar snapshots ya existentes.

### 10.3 Ingesta de comunas y corregimientos

Notebook:

``` text
02_Communes_Ingestion
```

Tabla:

``` text
medellin_rental.bronze.geomedellin_communes_raw
```

Ruta raw:

``` text
/Volumes/medellin_rental/bronze/raw/geomedellin/communes/
```

Configuración relevante:

``` python
LAYER_ID = 1
ENDPOINT = f"/{LAYER_ID}/query"

SOURCE_SYSTEM = "geomedellin"
CITY = "medellin"
ENTITY_TYPE = "commune_and_corregimiento"

WHERE_CLAUSE = "subtipo_comunacorregimiento IN (1, 2)"

OUT_FIELDS = "*"
RETURN_GEOMETRY = True
OUTPUT_FORMAT = "json"
RUN_ID = str(uuid.uuid4())
```

Resultado:

``` text
records_received: 23
records_written: 23
```

Esquema estructurado de 18 columnas:

``` text
objectid                    Long
codigo                      String
nombre                      String
identificacion              String
limitemunicipioid           String
subtipo_comunacorregimiento Integer
fecha_actualizacion         Timestamp
area_shape                  Double
perimeter_shape             Double
geometry                    String
_source_system              String
_source_endpoint            String
_ingestion_timestamp        Timestamp
_run_id                     String
_source_record_id           String
_raw_file_path              String
_payload_hash               String
_source_schema_version      String
```

La tabla contiene 23 registros: 16 comunas, 5 corregimientos y 2
registros especiales. Los dos registros especiales no deben confundirse
con unidades administrativas ordinarias.

Detalle:

-   17 registros tienen `subtipo_comunacorregimiento = 1`: 16 comunas y
    el registro especial `SN01`.
-   6 registros tienen `subtipo_comunacorregimiento = 2`: 5
    corregimientos y el registro especial `SN02`.

Los registros especiales identificados:

  ------------------------------------------------------------------------------
  Código               ObjectID          Subtipo Nombre         Observación
  ------------ ---------------- ---------------- -------------- ----------------
  `SN01`                    365                1 NULL en la     Registro
                                                 respuesta      especial sin
                                                 estructurada   identificación
                                                 inicial        ni nombre en la
                                                                fuente
                                                                consultada

  `SN02`                    363                2 NULL en la     Registro
                                                 respuesta      especial sin
                                                 estructurada   identificación
                                                 inicial        ni nombre en la
                                                                fuente
                                                                consultada
  ------------------------------------------------------------------------------

El usuario observó posteriormente el registro `SN01` en la capa de
barrios con nombre `Sin Nombre`. Debe distinguirse el registro `SN01` de
barrios del registro `SN01` de la capa administrativa: comparten código,
pero pertenecen a entidades y filas diferentes.

Validaciones realizadas:

-   23 registros.
-   23 `objectid` únicos.
-   23 códigos únicos.
-   23 identificadores de registro de origen únicos.
-   Sin nulos en identificador técnico, código, subtipo y geometría.
-   Dos nombres nulos en los registros administrativos especiales.
-   JSON de geometría válido y con `rings`.
-   Hash SHA-256 de longitud esperada.
-   Consistencia de metadatos de ejecución.

### 10.4 Integridad referencial entre barrios y unidades administrativas

La relación observada es:

``` text
neighborhoods.limitecomunacorregimientoid
    =
communes.codigo
```

No debe realizarse el join con `communes.objectid`. `objectid` es el
identificador técnico de ArcGIS, mientras que `codigo` es el código
administrativo utilizado por la relación de la fuente.

Resultado de validación:

  Indicador                                   Resultado
  ----------------------------------------- -----------
  Barrios                                           271
  Barrios con coincidencia administrativa           271
  Barrios sin coincidencia                            0
  Porcentaje de coincidencia                      100 %

También se comprobó que cada barrio obtiene exactamente una coincidencia
por el código administrativo.

`codigo` no presentó duplicados en la tabla administrativa analizada,
por lo que funciona como clave candidata de esa fuente.

### 10.5 Hallazgos geográficos especiales

Durante el profiling se identificaron registros que requieren
interpretación semántica:

**Registros institucionales (`Inst_...`)**

En la capa de barrios aparecen códigos con prefijo `Inst_`, asociados a
instalaciones o lugares institucionales. El perfilamiento identificó 20
registros de esta categoría. No se deben eliminar automáticamente: se
deben conservar y clasificar de forma explícita.

**Área de Expansión El Noral (`AE4`)**

Se identificó un registro con:

-   Código: `AE4`.
-   Nombre: `Área de Expansión El Noral`.
-   Identificación: `7098`.
-   Código administrativo asociado en la fuente: `70`.

El usuario señaló que se trata de un polígono de suelo de expansión
urbana en el suroccidente de Medellín, en el borde entre las comunas 16
(Belén), 11 (Laureles-Estadio) y 13 (San Javier). Sin embargo, la fuente
lo asocia por atributo con Altavista (`70`).

Decisión: conservar la asociación original de GeoMedellín en Bronze y no
corregirla manualmente. La discrepancia debe investigarse mediante
validación espacial posterior.

**Registro `SN01`**

En la capa de barrios se encontró:

-   Código: `SN01`.
-   Nombre: `Sin Nombre`.
-   Identificación: `SN01`.
-   Código administrativo asociado: `SN01`.

Debe conservarse como registro especial, no eliminarse por no
representar un barrio convencional.

**Registro `SN02`**

Existe en la capa administrativa, pero no se encontró referenciado por
registros de la capa de barrios durante las consultas realizadas.

### 10.6 Profiling de códigos de barrios

La consulta de clasificación de códigos produjo:

  Categoría de perfil            Registros
  ---------------------------- -----------
  Other                                249
  Institutional (`Inst_%`)              20
  Special / unnamed (`SN01`)             1
  Urban expansion (`AE4`)                1
  **Total**                        **271**

`Other` significa únicamente que el código no coincidió con los patrones
explícitos utilizados en esa consulta. No demuestra por sí solo que los
249 registros sean barrios residenciales convencionales.

El usuario ejecutó además una validación de espacios y cadenas vacías.
Resultado: no se encontraron espacios externos ni valores vacíos en los
campos examinados.

------------------------------------------------------------------------

## 11. Exploración y Data Quality

La exploración se está realizando en Databricks SQL Editor y las
consultas relevantes se conservarán en el repositorio.

Se recomienda separar:

-   **Data Profiling:** distribución, cardinalidad, patrones y
    características de los datos.
-   **Data Quality Assessment:** completitud, unicidad, validez y
    consistencia.
-   **Referential Integrity Validation:** relaciones entre entidades.
-   **Source Validation:** comparación con la estructura y clasificación
    de la fuente.

Estructura propuesta para conservar estas consultas:

``` text
Medellin_Rental_Intelligence/
├── 01_Bronze_Ingestion/
├── 02_Data_Exploration/
│   ├── 01_GeoMedellin/
│   │   ├── 01_Neighborhoods_Data_Profiling.sql
│   │   ├── 02_Commune_Data_Profiling.sql
│   │   └── 03_Geographic_Referential_Integrity.sql
│   └── 02_Aptologia/
└── 03_Silver_Transformation/
```

Esta es una estructura propuesta para el repositorio; no implica que
todas las carpetas y archivos ya estén creados.

El SQL Editor es apropiado para exploración iterativa. Las consultas que
aportan validaciones permanentes o evidencia reproducible deben
guardarse como archivos `.sql`. Los notebooks deben concentrarse en
pipelines de procesamiento y transformaciones, no convertirse en
repositorios indiscriminados de consultas ad hoc.

------------------------------------------------------------------------

## 12. Estado actual de Silver

La siguiente etapa acordada es comenzar por GeoMedellín, porque la
estructura geográfica permitirá enriquecer posteriormente los anuncios
de Aptología.

El primer proceso será la normalización de barrios:

``` text
03_Silver_Transformation/
└── 01_GeoMedellin/
    └── 01_GeoMedellin_Neighborhoods_Silver
```

Este notebook todavía está en fase de diseño; no se debe considerar
implementado.

### 12.1 Transformaciones previstas

1.  Seleccionar un snapshot Bronze válido y evitar mezclar múltiples
    ejecuciones sin una regla explícita.
2.  Normalizar nombres y códigos mediante `TRIM` y reglas controladas.
3.  Verificar identificadores y unicidad.
4.  Validar la existencia de código administrativo asociado.
5.  Validar la relación con `bronze.geomedellin_communes_raw` usando el
    código administrativo.
6.  Conservar los registros especiales.
7.  Clasificar las entidades geográficas sin borrar sus atributos
    originales.
8.  Validar la estructura JSON de las geometrías.
9.  Mantener metadatos de procedencia.
10. Persistir una entidad Silver estandarizada.

### 12.2 Clasificación semántica propuesta

Se ha propuesto añadir un atributo derivado `geographic_feature_type`:

  -----------------------------------------------------------------------
  Valor propuesto                     Regla inicial
  ----------------------------------- -----------------------------------
  `neighborhood`                      Registro restante clasificado por
                                      la fuente como barrio

  `institutional_feature`             Código con patrón `Inst_`

  `urban_expansion_area`              Código `AE4`

  `unnamed_feature`                   Código `SN01`
  -----------------------------------------------------------------------

También se propone `is_standard_neighborhood` para distinguir barrios
convencionales de registros especiales.

Estas reglas deben documentarse como lógica de negocio derivada, no como
atributos oficiales de GeoMedellín.

### 12.3 Geometría

Bronze conserva la geometría original en JSON. Silver debe mantener una
representación utilizable y trazable.

Se debe investigar qué capacidades geoespaciales están disponibles en el
entorno Databricks antes de elegir una representación espacial nativa.
No se debe asumir que Spark SQL básico interpreta automáticamente los
polígonos de ArcGIS.

Mientras se define el tratamiento espacial, se pueden conservar:

-   `geometry_json`
-   `geometry_srid = 9377`
-   `area_m2`
-   `perimeter_m`

La validación JSON ya realizada no equivale a una validación topológica
o espacial completa.

### 12.4 Historial de geografías

No se ha decidido aplicar SCD Type 2 automáticamente a barrios. Las
fronteras geográficas pueden cambiar, pero la estrategia debe responder
a un requisito histórico concreto.

Bronze ya conserva snapshots. En Silver se deberá decidir si se mantiene
una tabla de estado actual, una tabla histórica o ambas, según la
frecuencia de actualización y las necesidades analíticas.

------------------------------------------------------------------------

## 13. Estrategia prevista para anuncios en Silver

Los anuncios de Aptología pueden cambiar entre snapshots. Por eso se ha
planteado separar:

-   `rental_listings`: estado actual estandarizado.
-   `rental_listings_history`: historial de versiones cuando cambien
    atributos relevantes.

Se contempla una estrategia SCD Type 2 para preservar cambios de
negocio.

Principios acordados:

1.  El hash completo de Bronze (`_payload_hash`) no debe utilizarse sin
    más como detector de cambios de negocio, porque incluye elementos
    que pueden variar sin que cambie el contenido relevante.
2.  Se debe construir un hash de atributos de negocio.
3.  Cuando cambien atributos relevantes, se cierra la versión anterior
    (`valid_to`, `is_current = false`) y se inserta una nueva.
4.  La API no ofrece necesariamente CDC; los cambios se infieren
    comparando snapshots.
5.  La desaparición de un anuncio no debe interpretarse automáticamente
    como inactividad si la extracción no fue completa y exitosa.
6.  Se debe preservar la procedencia de cada versión.

Esta estrategia está diseñada, pero aún no implementada.

------------------------------------------------------------------------

## 14. Insights y conclusiones obtenidos hasta ahora

### 14.1 Aptología

-   La muestra inicial de anuncios contiene 112 registros.
-   La muestra tiene 48 apartamentos, 32 casas y 32 apartaestudios.
-   Los precios y áreas difieren entre tipos de inmueble en la muestra.
-   Hay pocos campos faltantes, pero no deben imputarse sin criterio.
-   Dos páginas por tipo constituyen una prueba inicial, no un censo del
    mercado.
-   La API de estadísticas por barrio devolvió 568 registros en el
    snapshot analizado.
-   Las estadísticas agregadas y los anuncios individuales son entidades
    distintas y no deben mezclarse como si tuvieran la misma
    granularidad.
-   Los datos son precios ofertados, no necesariamente precios de
    cierre.

### 14.2 GeoMedellín

-   Se extrajeron 271 registros de barrios de la capa 0.
-   Se extrajeron 23 registros de la capa 1: 16 comunas, 5
    corregimientos y 2 registros especiales.
-   La relación de barrios con unidades administrativas tiene 100 % de
    coincidencia por código.
-   `codigo` es la clave candidata para la relación; `objectid` es
    identificador técnico de ArcGIS.
-   Se identificaron 20 códigos institucionales, un registro `SN01` y el
    área de expansión `AE4`.
-   Se identificó una posible discrepancia entre la ubicación de AE4 y
    su asociación administrativa por atributo.
-   Las geometrías están disponibles en formato poligonal y EPSG:9377.
-   La validación de estructura JSON no sustituye una validación
    topológica ni una comprobación espacial de las asociaciones.

### 14.3 Implicaciones analíticas

-   La geografía oficial es la base para contextualizar y agrupar
    anuncios.
-   La integración por nombre de barrio puede ser frágil; conviene
    construir un mapeo controlado entre los nombres de Aptología y los
    códigos de GeoMedellín.
-   No todos los registros de la capa geográfica deben interpretarse
    como barrios residenciales.
-   Los datos agregados por barrio de Aptología pueden no tener
    cobertura idéntica a la capa de GeoMedellín.
-   Deben documentarse las diferencias de cobertura y las reglas de
    correspondencia.
-   La información temporal requiere snapshots comparables y fechas de
    observación explícitas.

------------------------------------------------------------------------

## 15. Riesgos, limitaciones y decisiones pendientes

  -----------------------------------------------------------------------
  Tema                    Riesgo o limitación     Tratamiento
  ----------------------- ----------------------- -----------------------
  Cobertura de anuncios   La primera extracción   Aumentar cobertura en
                          fue limitada a dos      ejecuciones posteriores
                          páginas por tipo        y documentar límites

  Representatividad       Las ofertas publicadas  Evitar generalizaciones
                          no son necesariamente   estadísticas no
                          representativas de todo sustentadas
                          el mercado              

  Precios                 Son precios ofertados,  Etiquetar indicadores
                          no precios transados    como precios de oferta

  Anuncios faltantes      Algunos registros       Preservar en Bronze y
                          carecen de barrio o     tratar en Silver con
                          área                    reglas justificadas

  Matching de barrios     Aptología y GeoMedellín Construir tabla de
                          pueden utilizar nombres correspondencias y
                          distintos               registrar
                                                  confianza/procedencia

  Registros especiales    Instalaciones y áreas   Clasificar sin eliminar
                          de expansión no son     
                          barrios convencionales  

  AE4                     Asociación              Validación espacial
                          administrativa          pendiente
                          potencialmente          
                          discrepante             

  Geometría               JSON válido no          Validación geoespacial
                          garantiza topología     posterior
                          válida                  

  Veredas                 La extracción actual    Extracción específica
                          sólo incluye barrios    futura si se necesitan
                                                  veredas

  Historia geográfica     No está definida una    Definir según necesidad
                          política SCD para       analítica
                          límites                 

  Licencia Aptología      Atribución obligatoria  Propagar y mostrar
                                                  atribución en cada
                                                  resultado aplicable

  Fuentes adicionales     Catastro/DANE/OIME no   Evaluar disponibilidad,
                          están integradas        licencia, granularidad
                                                  y calidad antes de
                                                  incorporar
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 16. Hoja de ruta

### Fase 1 --- Bronze: adquisición

**Estado: completada para las extracciones iniciales descritas.**

-   [x] Ingesta de anuncios Aptología.
-   [x] Ingesta de estadísticas por barrio Aptología.
-   [x] Ingesta de barrios GeoMedellín.
-   [x] Ingesta de comunas y corregimientos GeoMedellín.
-   [x] Persistencia Delta.
-   [x] Conservación de JSON.
-   [x] Auditoría de ejecuciones.
-   [x] Validaciones iniciales.

### Fase 2 --- Exploración y profiling

**Estado: parcialmente completada; GeoMedellín en curso.**

-   [x] Perfilamiento inicial de anuncios.
-   [x] Perfilamiento inicial de estadísticas Aptología.
-   [x] Validación de unicidad y completitud de barrios.
-   [x] Validación de unicidad y completitud de unidades
    administrativas.
-   [x] Validación de integridad referencial entre barrios y unidades
    administrativas.
-   [x] Identificación de registros geográficos especiales.
-   [ ] Completar profiling documentado de todas las entidades.
-   [ ] Consolidar consultas SQL reproducibles en el repositorio.
-   [ ] Investigar la discrepancia espacial de AE4.

### Fase 3 --- Silver: estandarización e integración

**Estado: siguiente etapa.**

-   [ ] Construir `silver.neighborhoods`.
-   [ ] Construir `silver.communes`.
-   [ ] Definir tratamiento de entidades geográficas especiales.
-   [ ] Construir relación barrio--unidad administrativa.
-   [ ] Construir `silver.rental_listings`.
-   [ ] Diseñar y construir historial de anuncios.
-   [ ] Integrar anuncios Aptología con geografía GeoMedellín.
-   [ ] Construir estadísticas de mercado comparables en el tiempo.

### Fase 4 --- Gold: modelado analítico

**Estado: pendiente.**

-   [ ] Definir granularidad de tablas de hechos.
-   [ ] Construir dimensiones geográficas y de tipo de inmueble.
-   [ ] Construir dimensión de fecha.
-   [ ] Construir hechos de anuncios y snapshots.
-   [ ] Crear vistas de consumo y métricas documentadas.

### Fase 5 --- Dashboard

**Estado: pendiente.**

-   [ ] Construir dashboard con Databricks AI/BI Dashboards (Lakeview).
-   [ ] Incorporar filtros por fecha, comuna, barrio y tipo de inmueble.
-   [ ] Mostrar indicadores de precios ofertados, áreas y volumen de
    anuncios.
-   [ ] Incorporar visualizaciones geográficas cuando la geometría esté
    preparada.
-   [ ] Mostrar atribución de Aptología junto a cada resultado derivado
    de esa fuente.
-   [ ] Documentar cobertura, metodología y limitaciones.

### Fase 6 --- Extensiones

**Estado: ideas futuras.**

-   Integrar datos catastrales si la disponibilidad, licencia y
    granularidad lo permiten.
-   Incorporar datos demográficos o socioeconómicos de DANE/OIME.
-   Explorar indicadores espaciales y temporales.
-   Evaluar modelos de analítica avanzada o aprendizaje automático
    cuando exista suficiente calidad, volumen y contexto.

------------------------------------------------------------------------

## 17. Criterios de calidad para considerar el proyecto confiable

El proyecto no debe considerarse listo para análisis sólo porque las
tablas se hayan escrito correctamente.

Como mínimo, las etapas posteriores deben demostrar:

1.  **Trazabilidad:** cada resultado puede relacionarse con sus fuentes
    y ejecuciones.
2.  **Reproducibilidad:** el procesamiento puede volver a ejecutarse con
    resultados controlados.
3.  **Integridad:** las claves y relaciones están validadas.
4.  **Completitud:** los campos obligatorios tienen reglas claras.
5.  **Consistencia:** las unidades, fechas, categorías y códigos siguen
    convenciones estables.
6.  **Transparencia:** las limitaciones y los datos faltantes se
    documentan.
7.  **Gobierno de datos:** licencias y atribuciones se respetan.
8.  **Separación de granularidades:** anuncios individuales,
    estadísticas agregadas y geometrías no se mezclan sin modelado
    explícito.
9.  **Calidad espacial:** las geometrías y relaciones territoriales se
    validan más allá de su estructura JSON.
10. **Utilidad analítica:** Gold responde preguntas concretas y no es
    sólo una copia de Silver.

------------------------------------------------------------------------

## 18. Glosario

  -----------------------------------------------------------------------
  Concepto                            Significado en este proyecto
  ----------------------------------- -----------------------------------
  API                                 Interfaz utilizada para solicitar
                                      datos a una fuente

  ArcGIS REST                         Servicio REST utilizado por
                                      GeoMedellín

  Bronze                              Capa de datos originales y
                                      trazabilidad

  Silver                              Capa de datos estandarizados y
                                      validados

  Gold                                Capa orientada a análisis y consumo

  Delta Lake                          Formato y capa de almacenamiento
                                      transaccional

  Unity Catalog                       Gobierno y organización de activos
                                      de datos en Databricks

  Volume                              Almacenamiento de archivos dentro
                                      de Unity Catalog

  Snapshot                            Captura de los datos de una fuente
                                      en un momento determinado

  `run_id`                            Identificador único de una
                                      ejecución de ingesta

  Payload                             Contenido recibido de la fuente

  Payload hash                        Hash que identifica el contenido
                                      del payload

  Idempotencia                        Propiedad por la cual repetir una
                                      operación no genera duplicaciones
                                      no deseadas

  SCD Type 2                          Técnica para mantener versiones
                                      históricas de registros

  Data profiling                      Exploración sistemática de
                                      estructura, distribución y
                                      características

  Data quality                        Evaluación de completitud, validez,
                                      unicidad y consistencia

  Integridad referencial              Validez de las relaciones entre
                                      claves de entidades

  EPSG:9377                           Sistema de referencia espacial
                                      utilizado por las capas geográficas
                                      consultadas

  Star schema                         Modelo dimensional con tablas de
                                      hechos y dimensiones

  Lineage                             Información que permite rastrear el
                                      origen y transformación de los
                                      datos
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 19. Principio de trabajo para las siguientes etapas

El desarrollo debe continuar de forma incremental:

1.  Definir el objetivo y el esquema de cada notebook antes de escribir
    código.
2.  Justificar cada transformación con un hallazgo o una necesidad
    concreta.
3.  Ejecutar una celda o bloque lógico a la vez cuando sea necesario
    validar resultados.
4.  Revisar los resultados del usuario antes de avanzar.
5.  No modificar Bronze para resolver problemas que pertenecen a Silver.
6.  No inventar reglas de negocio ni corregir datos de fuente sin
    evidencia.
7.  Documentar las decisiones, resultados y limitaciones.
8.  Mantener consistencia de idioma en cada notebook y en el
    repositorio.

**Siguiente paso acordado:** cerrar el perfilamiento de GeoMedellín y
diseñar `01_GeoMedellin_Neighborhoods_Silver`, definiendo sus columnas,
reglas de normalización, clasificación de registros especiales,
controles de calidad y estrategia de selección del snapshot Bronze.

------------------------------------------------------------------------

## 20. Nota sobre el alcance de este documento

Este documento consolida las decisiones, implementaciones y resultados
compartidos hasta el 30 de diciembre de 2026. Distingue entre
componentes implementados, propuestas de arquitectura y actividades
pendientes.

Los nombres de tablas y notebooks futuros son convenciones de diseño
propuestas. No deben interpretarse como objetos ya creados. Los
resultados cuantitativos corresponden a las ejecuciones y consultas
descritas; no representan necesariamente el estado actual de las fuentes
externas ni la totalidad del mercado inmobiliario de Medellín.
