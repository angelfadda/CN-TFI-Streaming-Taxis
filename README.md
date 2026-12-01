# CN-TFI-Streaming-Taxis 
Materia: Computacion en la nube - 4to año - 2026

Pipeline ETL en streaming con apache beam, dataflow, bigQuery, cloud Workflows y observabilidad integral en GCP.

| *Grupo N°  * | Individual |
| *Integrantes* | Gil Fadda, Angel Ricardo Matteo - 58051|
| *Repositorio* | https://github.com/TU-USUARIO/cn-2026-tfi-streaming-taxis-gcp |
| *Orquestación elegida* | Cloud Workflows + Cloud Scheduler |

# 1. Descripción del Proyecto
Pipeline de procesamiento de datos en tiempo real sobre el tópico público `projects/pubsub-public-data/topics/taxirides-realtime` en Google Cloud Platform (`us-central1`), implementado bajo arquitectura Medallion (Bronce, Plata, Oro) con observabilidad operativa, de calidad de datos y control FinOps.

# 2. Estructura del Repositorio
* `docs/arquitectura/`: Diagramas de arquitectura, flujo de datos y linaje (archivos fuente `.drawio`/`.mmd` y exportaciones `.png`).
* `docs/adr/`: Registros de Decisiones de Arquitectura (ADR-001 a ADR-006).
* `docs/postmortems/`: Informes técnicos de las pruebas de falla controladas (MTTD/MTTR).
* `infra/`: Infraestructura como Código (Terraform) y scripts operativos (`gcloud`).
* `pipeline/`: Código fuente en Python (Apache Beam), transformaciones con estado, tests unitarios (`TestStream`) y `Dockerfile` para Flex Template.
* `sql/`: Scripts DDL de BigQuery, consultas batch de enriquecimiento geoespacial, reglas de Data Quality y vistas FinOps.
* `orchestration/`: Definición declarativa de Cloud Workflows (`workflow_pipeline.yaml`).
* `observability/`: Exportaciones en JSON de tableros de Cloud Monitoring, políticas de alerta y SLOs.
