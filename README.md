# Presentación del Proyecto

## Contexto y Objetivo

Este proyecto tiene como finalidad el **estudio y análisis de comentarios** provenientes de comunidades en redes sociales, con un enfoque inicial en menciones relacionadas a empresas de viajes aéreas.  
La iniciativa se desarrolló sobre la plataforma **Databricks**, integrando un flujo de trabajo estructurado en capas (**RAW, Silver, Embeddings y Gold**) para garantizar calidad, escalabilidad y valor analítico.

La fuente principal de datos utilizada es el dataset de Hugging Face:  
`goldentraversy07/reddit_dataset_2025`, correspondiente a la Red Social Redis, limitado a comunidades con información sobre empresas, servicios y acciones (stocks).  
Aunque el proyecto se orientó inicialmente a aerolíneas, se prevé la ampliación futura hacia otros sectores y temáticas.

---

## Flujo de Procesamiento

### 1. Capa RAW
- **Descripción:** Ingesta directa de los datos desde la fuente Hugging Face.  
- **Almacenamiento:** Data Lake en formato parquet/JSON sin transformaciones.  
- **Objetivo:** Preservar la información original para trazabilidad y auditoría.  

### 2. Capa Silver
- **Descripción:** Limpieza y normalización de los comentarios.  
- **Procesos:**
  - Eliminación de duplicados  
  - Normalización de texto (minúsculas, eliminación de caracteres especiales)  
  - Filtrado de comunidades relevantes (empresas, servicios, stocks)  
- **Almacenamiento:** Tablas optimizadas en Delta Lake.  
- **Objetivo:** Garantizar consistencia y calidad de los datos para análisis posteriores.  

### 3. Capa de Embeddings
- **Descripción:** Transformación de los comentarios en representaciones vectoriales mediante modelos de NLP.  
- **Procesos:**
  - Generación de embeddings semánticos para cada comentario  
  - Uso de modelos pre-entrenados integrados en Databricks  
- **Almacenamiento:** Redis como motor de almacenamiento de vectores para búsquedas rápidas y análisis semántico.  
- **Objetivo:** Facilitar consultas avanzadas, clustering y análisis de similitud.  

### 4. Capa Gold
- **Descripción:** Consolidación de resultados analíticos y métricas derivadas.  
- **Procesos:**
  - Agregación de insights (sentimiento, tópicos, tendencias)  
  - Generación de reportes orientados a negocio  
- **Almacenamiento:** Tablas Delta Lake Gold, con actualización incremental en cada ciclo ETL diario.  
- **Objetivo:** Proveer información lista para consumo en dashboards y toma de decisiones.  

---

## Notebooks del Proyecto

### Sentimiento Comentarios 1: Actualización RAW a Silver
- **Función:** Adquisición de información desde Hugging Face y limpieza inicial.  
- **Procesos:** Normalización de texto, eliminación de duplicados y preparación para la capa Silver.  

### Sentimiento Comentarios 2: Actualización Silver a Embeddings
- **Función:** Procesamiento de datos normalizados hacia representaciones vectoriales.  
- **Procesos:** Generación de embeddings semánticos y consolidación en Delta Lake Gold para análisis avanzado.  

---

## Cambios para Proyectos Similares

Para reutilizar el mismo código en proyectos similares (sin modificar las comunidades en Redis), se deben realizar ajustes:

- En el notebook **Sentimiento Comentarios 1**, sección 6:  
  Cambiar el parámetro `project="airplane"` por el nombre del nuevo proyecto o sector.  

- En el notebook **Sentimiento Comentarios 2**, sección 9:  
  Actualizar las listas `companies = {}` y `caus = {}` con las entidades y causas relevantes.  

Estas listas permiten estudiar las distribuciones y patrones de menciones específicas.  

---

## Características Clave del Proyecto

- **Escalabilidad:** El pipeline está diseñado para incorporar nuevas comunidades y sectores.  
- **Automatización:** Los ciclos ETL diarios mantienen la capa Gold actualizada.  
- **Flexibilidad:** Arquitectura modular adaptable a distintos dominios (tecnología, retail, finanzas).  
- **Trazabilidad:** Cada capa mantiene registro claro de transformaciones, garantizando reproducibilidad.  

---

## Futuras Extensiones

- Ampliación a comunidades de otros sectores  
- Integración de modelos más avanzados de embeddings y clasificación temática  
- Desarrollo de dashboards interactivos para stakeholders  

---

## Conclusión

Este proyecto constituye una **base sólida para el análisis de comentarios en redes sociales**, combinando la potencia de **Databricks, Redis y Delta Lake**.  
La estructura en capas (**RAW, Silver, Embeddings y Gold**) asegura un flujo de datos confiable, escalable y orientado a generar valor estratégico para la toma de decisiones en empresas y servicios.
