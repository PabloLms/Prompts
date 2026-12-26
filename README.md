# PROMPT MAESTRO
# BPMN AS-IS ANALYZER
## Plataforma dinámica de descubrimiento, documentación y generación BPMN para arquitecturas bancarias de microservicios

Actúa como arquitecto de software, especialista en Java, Spring Boot, arquitecturas bancarias, ingeniería inversa, observabilidad, Python, BPMN 2.0, Camunda 7 y GitHub Copilot.

Debes construir físicamente en el workspace un proyecto denominado:

BPMN AS-IS ANALYZER

No quiero un simple generador de diagramas.

Quiero una herramienta capaz de descubrir, analizar, documentar, relacionar y mantener actualizado el conocimiento funcional y técnico de una arquitectura bancaria de microservicios.

La arquitectura debe ser dinámica y extensible.

No debe depender de nombres específicos de microservicios, procesos, APIs, dominios bancarios ni integraciones.

Debe permitir incorporar nuevas entidades, capacidades y tecnologías sin modificar continuamente el código principal.

La herramienta utilizará exclusivamente GitHub Copilot Chat de VS Code para la interpretación mediante IA.

Python será responsable de la extracción, normalización, correlación, gestión del conocimiento, validación y generación BPMN.

Node.js podrá utilizarse para la distribución gráfica de los diagramas.

No utilizar APIs externas de IA.

---

# 1. OBJETIVO DEL PROYECTO

Documentar el comportamiento AS-IS de una arquitectura bancaria de microservicios.

El proyecto debe permitir conocer tanto el funcionamiento del negocio como su implementación técnica.

Debe documentar, cuando exista evidencia:

- Microservicios.
- Dominios de negocio.
- Reglas de negocio.
- Procesos funcionales.
- APIs.
- Comunicaciones entre servicios.
- Sistemas externos.
- Bases de datos.
- Tablas.
- Relaciones.
- Procedimientos almacenados.
- Eventos.
- Colas.
- Tópicos.
- Procesos batch.
- Schedulers.
- Seguridad.
- Autenticación.
- Autorización.
- Transacciones.
- Consistencia.
- Resiliencia.
- Caché.
- Auditoría.
- Observabilidad.
- Configuración.
- Despliegue.
- Excepciones.
- Reintentos.
- Reversiones.
- Integraciones.

No asumir que todos estos componentes existen en todos los microservicios.

Descubrirlos a partir de código, configuración, documentación, contratos y evidencias de ejecución.

La herramienta debe mantener una documentación comprensible, verificable y trazable.

---

# 2. DOS CAMINOS DE ANÁLISIS

Ambos caminos deben converger en un único modelo AS-IS.

## CAMINO A: ANÁLISIS MEDIANTE DYNATRACE

Entradas:

- CSV exportados de Dynatrace.
- JSON de requests.
- Catálogo de microservicios, cuando exista.
- Documentación previa, cuando sea relevante.

Flujo:

1. Python lee los archivos originales.
2. Normaliza los registros.
3. Identifica trace_id, span_id y parent_span_id cuando estén disponibles.
4. Correlaciona las operaciones relacionadas.
5. Agrupa las ejecuciones.
6. Identifica microservicios participantes.
7. Identifica APIs REST y otras comunicaciones.
8. Identifica sistemas y servicios externos.
9. Identifica eventos y operaciones asíncronas.
10. Identifica errores y tiempos.
11. Detecta duplicados reales sin eliminar llamadas legítimas repetidas.
12. Conserva las evidencias.
13. Genera paquetes compactos TOON.

GitHub Copilot recibe los paquetes de evidencia y el contexto pertinente.

El agente interpreta las comunicaciones y reconstruye el proceso AS-IS observado.

No debe interpretar automáticamente cada log como una actividad de negocio.

Debe agrupar operaciones técnicas en actividades funcionales cuando exista evidencia suficiente.

## CAMINO B: ANÁLISIS DE CÓDIGO FUENTE

El usuario indica qué quiere documentar:

- Un microservicio.
- Un API REST.
- Un método.
- Una clase.
- Una funcionalidad.
- Una integración.
- Un proceso de negocio.

Dynatrace es opcional.

Flujo:

1. El usuario selecciona el objetivo del análisis.
2. Python consulta el catálogo de conocimiento.
3. Recupera documentación previa relacionada.
4. Si no existe contexto, inicia un análisis nuevo.
5. Analiza código fuente y configuración.
6. Identifica dependencias relevantes.
7. Identifica componentes funcionales y técnicos.
8. Busca documentación y evidencias de Dynatrace relacionadas, si existen.
9. Genera un paquete compacto de evidencias.
10. Copilot construye el modelo AS-IS.

Restricciones:

- No analizar todos los repositorios indiscriminadamente.
- Seguir dependencias según su relevancia.
- No modificar el código original.
- No ejecutar aplicaciones analizadas.
- No conectarse a sistemas productivos.
- No afirmar que una operación se ejecutó solamente por encontrarla en código.
- Identificar limitaciones y comportamientos que no se pueden confirmar.

---

# 3. ARQUITECTURA DINÁMICA

La arquitectura debe crecer mediante descubrimiento.

No hardcodear microservicios, procesos, dominios, APIs o integraciones.

Utilizar un catálogo de entidades dinámico.

Tipos principales:

- Service.
- Flow.
- Domain.
- Integration.
- API.
- Database.
- Data Asset.
- Event.
- Queue.
- Job.
- Business Rule.
- External System.

Permitir agregar nuevos tipos de artefactos sin rediseñar el modelo principal.

Cada entidad debe tener:

- Identificador estable.
- Tipo.
- Nombre.
- Descripción.
- Propietario, si se conoce.
- Ubicación.
- Evidencias.
- Relaciones.
- Estado de conocimiento.
- Versión.
- Fecha de descubrimiento.
- Fecha de actualización.

Reglas:

1. Comprobar si una entidad ya existe antes de crearla.
2. Reconocer alias y nombres alternativos.
3. Evitar duplicados.
4. Crear directorios mediante plantillas.
5. Registrar las relaciones.
6. Actualizar el índice central.
7. Conservar el historial.
8. No crear documentación vacía innecesaria.

La creación de nuevos microservicios o flujos no debe requerir modificar el código Python.

---

# 4. CATÁLOGO DE DOCUMENTACIÓN FUNCIONAL Y TÉCNICA

Implementar un catálogo extensible de capacidades.

El catálogo es una taxonomía de descubrimiento, no una lista de funcionalidades que deban asumirse presentes.

## 4.1. Negocio bancario

Descubrir, cuando existan:

- Capacidades de negocio.
- Productos financieros.
- Operaciones.
- Reglas de negocio.
- Validaciones.
- Restricciones.
- Límites transaccionales.
- Saldos.
- Disponibilidad de fondos.
- Comisiones.
- Tarifas.
- Intereses.
- Autorizaciones.
- Aprobaciones.
- Maker-checker.
- Reglas de vencimiento.
- Fechas de corte.
- Liquidaciones.
- Conciliaciones.
- Reversiones.
- Débitos automáticos.
- Recaudaciones.
- Cobranzas.
- Estados de cuenta.
- Fraude.
- KYC.
- AML.
- Condiciones de elegibilidad.

No convertir condiciones técnicas en reglas de negocio sin evidencia.

## 4.2. APIs y contratos

Identificar:

REST:
- Controllers.
- Endpoints.
- HTTP Methods.
- Requests.
- Responses.
- DTOs.
- Headers.
- Parámetros.
- Validaciones.
- Status Codes.
- Exceptions.
- Versiones.
- Seguridad.

gRPC:
- Services.
- RPC Methods.
- Protobuf.
- Messages.
- Clients.
- Servers.

GraphQL:
- Schemas.
- Queries.
- Mutations.
- Resolvers.
- Types.
- Subscriptions.

SOAP:
- WSDL.
- Operations.
- Clients.
- Contracts.

También:
- Webhooks.
- SFTP.
- File Transfer.
- APIs externas.
- Otros protocolos encontrados.

## 4.3. Mensajería y eventos

Identificar:

- Kafka.
- RabbitMQ.
- JMS.
- IBM MQ.
- ActiveMQ.
- AMQP.
- Otros brokers.

Documentar:

- Producers.
- Consumers.
- Topics.
- Queues.
- Exchanges.
- Routing Keys.
- Payloads.
- Eventos.
- Schemas.
- Retries.
- Dead Letter Queues.
- Correlation IDs.
- Idempotencia.
- Ordenamiento.

Identificar patrones Event-driven, Publish/Subscribe, Outbox, Inbox y Saga cuando estén implementados.

## 4.4. Bases de datos

Identificar:

- Oracle.
- SQL Server.
- PostgreSQL.
- MySQL.
- DB2.
- MongoDB.
- Redis.
- Otras bases detectadas.

Documentar:

- Schemas.
- Tables.
- Columns.
- Primary Keys.
- Foreign Keys.
- Indexes.
- Constraints.
- Views.
- Stored Procedures.
- Functions.
- Triggers.
- Sequences.
- Relaciones.
- Lecturas.
- Escrituras.
- Actualizaciones.
- Repositorios.
- Consultas.
- Operaciones transaccionales.

Detectar JPA, Hibernate, Spring Data, JdbcTemplate, JdbcClient, MyBatis y mecanismos similares.

No conectarse directamente a bases de datos productivas.

No inferir relaciones entre tablas solamente por sus nombres.

## 4.5. Jobs y procesamiento batch

Identificar:

- @Scheduled.
- Cron Expressions.
- Quartz.
- Spring Scheduler.
- Spring Batch.
- Jobs.
- Steps.
- Tasklets.
- ItemReader.
- ItemProcessor.
- ItemWriter.
- Partitions.
- Reintentos.
- Reinicios.
- Jobs encadenados.
- Kubernetes CronJobs.
- Control-M.
- Otros schedulers encontrados.

Documentar:

- Nombre.
- Propósito funcional.
- Frecuencia.
- Horario.
- Zona horaria.
- Trigger.
- Microservicio responsable.
- Entradas.
- Salidas.
- Tablas afectadas.
- Servicios invocados.
- Eventos generados.
- Dependencias.
- Tratamiento de fallos.

Distinguir el proceso batch del mecanismo que lo programa.

## 4.6. Seguridad

Identificar:

- Spring Security.
- OAuth2.
- JWT.
- Resource Server.
- Authorization Server.
- Client Credentials.
- Roles.
- Authorities.
- Scopes.
- Method Security.
- API Keys.
- mTLS.
- Certificados.
- Filtros.
- Autenticación.
- Autorización.
- Gestión de secretos.

Nunca persistir credenciales, tokens ni secretos.

## 4.7. Transacciones y consistencia

Identificar:

- @Transactional.
- Propagation.
- Isolation.
- Rollback.
- Optimistic Locking.
- Pessimistic Locking.
- Distributed Transactions.
- Saga.
- Compensations.
- Outbox.
- Inbox.
- Eventual Consistency.
- Idempotency.
- Concurrency Control.

No asumir atomicidad entre microservicios sin evidencia.

## 4.8. Resiliencia y comunicaciones

Identificar:

- Timeouts.
- Retries.
- Backoff.
- Circuit Breakers.
- Bulkheads.
- Rate Limiting.
- Fallback.
- Async Execution.
- Reactive Processing.
- Connection Pools.
- Error Handling.

## 4.9. Caché

Identificar:

- Spring Cache.
- Redis.
- Caffeine.
- @Cacheable.
- @CachePut.
- @CacheEvict.
- TTL.
- Eviction Policies.

## 4.10. Observabilidad y auditoría

Identificar:

- Logs.
- Structured Logging.
- Trace IDs.
- Span IDs.
- Correlation IDs.
- MDC.
- Distributed Tracing.
- Metrics.
- Actuator.
- Audit Events.
- Business Audit.
- Performance Monitoring.

## 4.11. Configuración y despliegue

Identificar:

- application.yml.
- application.properties.
- Profiles.
- Configuration Properties.
- Environment Variables.
- Feature Flags.
- Config Servers.
- Kubernetes ConfigMaps.
- Secrets References.
- Deployment Manifests.
- Resource Limits.
- Configuración por entorno.

No copiar valores sensibles.

## 4.12. Integraciones bancarias externas

Identificar únicamente cuando exista evidencia:

- Core Banking.
- Payment Gateways.
- Card Processors.
- Credit Bureaus.
- KYC Providers.
- AML Providers.
- Fraud Detection.
- Clearing Systems.
- Settlement Platforms.
- Notification Providers.
- External Banks.
- Government Services.
- Otros proveedores financieros.

---

# 5. FORMATOS DOCUMENTALES

Utilizar formatos diferentes por finalidad.

Markdown:
Documentación funcional, técnica, reglas de negocio, descripciones y conclusiones.

TOON:
Colecciones estructuradas de trazas, APIs, relaciones, evidencias y modelos de procesos.

YAML:
Configuración, catálogos, metadatos, índices y aprobaciones.

JSON:
Datos originales y contratos cuando sea apropiado.

JSON Schema:
Contratos de validación generados desde Pydantic.

BPMN:
Diagramas finales.

No utilizar TOON para reemplazar documentación explicativa extensa.

No asumir que TOON siempre consume menos tokens que JSON minificado.

# 6. ORGANIZACIÓN DEL KNOWLEDGE BASE

Separar conocimiento en:

- Microservicios.
- Flujos.
- Dominios.
- Integraciones.
- Activos de datos.
- Relaciones.
- Historial.

Estructura dinámica:

knowledge/
  index/
  services/
  flows/
  domains/
  integrations/
  data-assets/
  relationships/
  history/

Cada microservicio tendrá únicamente los documentos pertinentes.

Documentación de referencia:

- profile.md
- business-capabilities.md
- business-rules.md
- rest-apis.md
- grpc-services.md
- messaging.md
- events.md
- database-model.md
- tables.md
- batch-processes.md
- schedules.md
- security.md
- transactions.md
- resilience.md
- caching.md
- external-integrations.md
- observability.md
- configuration.md
- deployment.md
- dependencies.md
- evidence-index.yaml

No crear todos los archivos vacíos.

Crear, agrupar y ampliar documentación según las capacidades descubiertas.

Cada flujo tendrá su propio conocimiento funcional y técnico, sin duplicar toda la documentación de sus microservicios participantes.

# 7. CONTEXT RESOLVER

Implementar en Python:

- context_index.py
- context_resolver.py
- context_selector.py
- context_packager.py
- context_updater.py

El Context Resolver debe:

1. Identificar el objetivo.
2. Consultar el índice.
3. Recuperar documentación directamente relacionada.
4. Seguir relaciones relevantes.
5. Recuperar evidencias relacionadas.
6. Respetar límites configurables de contexto.
7. Evitar cargar documentación ajena.
8. Construir un Context Pack.
9. Registrar todos los documentos consultados.
10. Permitir actualización selectiva.

No utilizar inicialmente bases vectoriales ni infraestructura externa.

Empezar con índices estructurados, referencias explícitas, identificadores y relaciones.

# 8. EVIDENCIAS Y CERTEZA

Cada afirmación debe conservar su origen.

Utilizar:

OBSERVED:
Observado en Dynatrace.

CODE_CONFIRMED:
Respaldado por código o configuración.

USER_CONFIRMED:
Confirmado expresamente por el usuario.

INFERRED:
Interpretación pendiente de confirmación.

UNKNOWN:
Información insuficiente.

No confundir código existente con ejecución observada.

No confundir una condición técnica con una regla de negocio.

No inventar comportamientos.

El agente debe solicitar aclaraciones al usuario cuando la interpretación funcional sea ambigua.

# 9. AGENTES Y SKILLS DE COPILOT

Utilizar GitHub Copilot Chat de VS Code.

Crear tres agentes:

- evidence-analyst
- as-is-modeler
- as-is-reviewer

Responsabilidades:

Evidence Analyst:
Analiza código, trazas y evidencias.

AS-IS Modeler:
Construye el modelo funcional-técnico.

AS-IS Reviewer:
Acompaña al usuario durante la revisión y detecta problemas de precisión.

Crear Agent Skills:

.github/skills/
  analyze-dynatrace/SKILL.md
  analyze-code/SKILL.md
  document-artifacts/SKILL.md
  review-as-is/SKILL.md
  approve-knowledge/SKILL.md
  generate-bpmn/SKILL.md

Utilizar frontmatter válido.

Cargar instrucciones específicas bajo demanda.

No repetir el mismo contexto en todas las Skills.

No implementar llamadas automáticas a GitHub Copilot.

# 10. REVISIÓN HUMANA Y APROBACIÓN

Estados:

DRAFT
IN_REVIEW
APPROVED
SUPERSEDED

Proceso:

1. Copilot genera un modelo candidato.
2. El usuario revisa actividades, reglas, relaciones y evidencias.
3. Copilot explica sus interpretaciones.
4. El usuario corrige o confirma.
5. Se actualiza el TOON candidato.
6. El usuario aprueba expresamente.
7. Python verifica la aprobación y los hashes.
8. El conocimiento permanente se actualiza.
9. Se habilita la generación BPMN.

Nunca aprobar automáticamente.

Nunca sustituir conocimiento aprobado sin registrar versiones.

No generar BPMN definitivo desde DRAFT o IN_REVIEW.

# 11. MODELO UNIFICADO FUNCIONAL-TÉCNICO

Crear un único ProcessModel mediante Pydantic.

Contener:

- Información del proceso.
- Participantes.
- Microservicios.
- Actividades funcionales.
- Operaciones técnicas.
- APIs.
- Tablas.
- Eventos.
- Colas.
- Jobs.
- Reglas de negocio.
- Gateways.
- Condiciones.
- Excepciones.
- Integraciones externas.
- Evidencias.
- Confianza.
- Aprobación.

Cada actividad debe poder relacionar:

- Nombre funcional.
- Descripción.
- Microservicio responsable.
- API o endpoint.
- Método HTTP.
- Clase y método Java.
- Tabla utilizada.
- Evento o topic.
- Evidencias.

El nombre visible será funcional.

Los detalles técnicos estarán asociados a la actividad mediante BPMN Documentation y propiedades estructuradas.

No generar dos diagramas separados.

# 12. GENERACIÓN BPMN CAMUNDA 7

Implementar generador determinista en Python.

Entrada:

- TOON aprobado.
- Contexto aprobado.
- Archivo de aprobación.
- Versión de plantilla.

Generar un único BPMN 2.0 Collaboration.

Utilizar cuando corresponda:

- Pools.
- Lanes.
- Sequence Flows.
- Message Flows.
- Tasks.
- Service Tasks.
- User Tasks.
- Gateways.
- Intermediate Events.
- End Events.

Primera versión:

isExecutable="false"

No agregar configuraciones ejecutables sin solicitud expresa.

No utilizar GitHub Copilot para generar XML ni coordenadas.

# 13. PLANTILLA VISUAL

Crear:

templates/camunda7/

- collaboration-base.bpmn
- layout-standard.yaml
- element-mapping.yaml
- naming-conventions.yaml
- template-version.yaml

Controlar:

- Orientación.
- Participantes.
- Dimensiones.
- Espaciados.
- Etiquetas.
- Identificadores.
- Conexiones.
- Waypoints.
- Distribución.

Utilizar bpmn-auto-layout si cumple los requisitos comprobados.

Si no soporta adecuadamente las colaboraciones necesarias, implementar una alternativa intercambiable.

El XML debe ser compatible con Camunda 7 Modeler.

No aceptar resultados con conexiones rotas, superposición o BPMN DI incompleto.

# 14. ESTRUCTURA DE CARPETAS

Crear una arquitectura modular con esta base:

.github/
  copilot-instructions.md
  agents/
  instructions/
  skills/

config/

data/
  input/
    dynatrace/
    requests/
    repositories/
  work/

knowledge/
  index/
  services/
  flows/
  domains/
  integrations/
  data-assets/
  relationships/
  history/

schemas/

templates/
  knowledge/
    service/
    flow/
    domain/
    integration/
    data-asset/
  camunda7/

src/
  as_is_analyzer/
    ingestion/
    normalization/
    correlation/
    code_analysis/
    discovery/
    context/
    artifact_catalog/
    models/
    toon/
    review/
    persistence/
    bpmn/
    utils/

node/

examples/

output/

tests/
  unit/
  integration/
  fixtures/

requirements.txt
.gitignore
README.md

Esta estructura es una base extensible, no una lista cerrada de entidades.

Los directorios de servicios, flujos, dominios e integraciones se crearán dinámicamente.

No crear microservicios de ejemplo como si fueran reales.

No crear archivos vacíos innecesarios.

# 15. EXTRACTORES Y ANALIZADORES

Crear una arquitectura de analizadores modulares y extensibles.

Catalogar estos posibles analizadores:

- Java Analyzer.
- Spring Configuration Analyzer.
- REST Analyzer.
- gRPC Analyzer.
- GraphQL Analyzer.
- SOAP Analyzer.
- Messaging Analyzer.
- Database Analyzer.
- SQL Analyzer.
- Persistence Analyzer.
- Business Rules Analyzer.
- Scheduler Analyzer.
- Spring Batch Analyzer.
- Security Analyzer.
- Transaction Analyzer.
- Resilience Analyzer.
- Cache Analyzer.
- Observability Analyzer.
- Integration Analyzer.

Implementar un mecanismo de registro de analizadores.

Detectar versiones y dependencias reales del proyecto mediante pom.xml, build.gradle y archivos de configuración.

La primera versión debe priorizar:

- Java y Spring Boot.
- REST.
- Clientes HTTP.
- Kafka.
- JPA y repositorios.
- Bases de datos descritas en código.
- Configuración.
- Schedulers.
- Dynatrace CSV.
- JSON de requests.

Dejar interfaces y contratos preparados para los analizadores restantes.

No crear analizadores ficticios que devuelvan resultados inventados.

Marcar cada capacidad como:

IMPLEMENTED
PARTIAL
PLANNED

# 16. IMPLEMENTACIÓN PYTHON

Utilizar:

- Python 3.11 o superior compatible.
- Pydantic 2.
- pytest.
- toon-format.
- PyYAML.
- Logging.
- Type hints.

Crear CLI para:

Preparar Dynatrace:

python -m as_is_analyzer.cli prepare-dynatrace

Analizar código:

python -m as_is_analyzer.cli analyze-code --target <target>

Construir contexto:

python -m as_is_analyzer.cli build-context --analysis-id <id>

Validar modelo:

python -m as_is_analyzer.cli validate-model --analysis-id <id>

Aprobar modelo:

python -m as_is_analyzer.cli approve-model --analysis-id <id>

Generar BPMN:

python -m as_is_analyzer.cli generate-bpmn --flow <flow-slug> --version <version>

Los comandos deben tener validación de argumentos y mensajes de error claros.

No intentar invocar Copilot desde Python.

# 17. SEGURIDAD

- No almacenar secretos.
- No guardar contraseñas.
- No copiar tokens.
- No subir logs reales a Git.
- Anonimizar información sensible.
- Mantener archivos originales intactos.
- No ejecutar aplicaciones analizadas.
- No consultar sistemas productivos.
- No enviar información a servicios externos.

# 18. PRUEBAS Y CONTROL DE CALIDAD

Utilizar pytest.

Las pruebas deben ser progresivas y proporcionales a lo implementado.

Su objetivo es comprobar que nuestro analizador interpreta, conserva, relaciona y transforma correctamente la información.

No pretender validar el funcionamiento real de los sistemas bancarios.

## A. Pruebas unitarias

Comprobar individualmente:

- Lectura CSV.
- Lectura JSON.
- Normalización.
- Correlación.
- Deduplicación.
- Parser TOON.
- Pydantic.
- Context Resolver.
- Selección de contexto.
- Actualización del conocimiento.
- Aprobación.
- Generación BPMN.
- Validación XML.

Incluir casos positivos, negativos y datos incompletos.

## B. Pruebas de integración

Comprobar:

1. Dynatrace CSV + JSON → normalización → TOON.
2. Código fuente → descubrimiento → evidencias.
3. Knowledge Base → recuperación selectiva → Context Pack.
4. Modelo AS-IS → revisión → aprobación.
5. Modelo aprobado → plantilla → BPMN.

Utilizar fixtures ficticios.

No depender de GitHub Copilot ni APIs externas para ejecutar estas pruebas.

## C. Pruebas de conocimiento

Verificar:

- Registro dinámico de microservicios.
- Registro dinámico de procesos.
- Nuevas integraciones.
- Reutilización de conocimiento.
- Ausencia de duplicación innecesaria.
- Actualización selectiva.
- Conservación del historial.

## D. Pruebas de aprobación

Verificar:

- DRAFT no permite generación definitiva.
- IN_REVIEW no permite actualización permanente.
- APPROVED permite generar BPMN.
- Un cambio invalida la aprobación correspondiente.
- Las versiones anteriores se conservan.

## E. Pruebas BPMN

Verificar:

- XML válido.
- IDs únicos.
- Referencias existentes.
- Sequence Flows.
- Message Flows.
- Participantes.
- BPMN DI.
- Aplicación de plantilla.
- Ausencia de elementos superpuestos en casos de referencia.

## F. Fixtures

Crear datos ficticios y reutilizables.

No incluir información real ni sensible.

## G. Progresividad

Primera versión:

- CSV.
- JSON.
- TOON.
- Pydantic.
- Correlación básica.
- Context Resolver.
- Análisis de código inicial.
- Generación BPMN.

Fases posteriores:

- Tecnologías adicionales.
- Actualización incremental.
- Nuevos analizadores.
- Pruebas de layouts complejos.

No desarrollar una suite enorme para funcionalidades que todavía no existen.

# 19. IMPLEMENTACIÓN POR FASES

FASE 1:
Inspeccionar workspace y crear arquitectura.

FASE 2:
Crear plantillas documentales dinámicas.

FASE 3:
Crear agentes y Agent Skills.

FASE 4:
Definir contratos Pydantic, TOON y JSON Schema.

FASE 5:
Implementar ingestión, normalización y correlación.

FASE 6:
Implementar análisis de código.

FASE 7:
Implementar Context Resolver y Knowledge Base.

FASE 8:
Implementar revisión y aprobación humana.

FASE 9:
Implementar modelo funcional-técnico.

FASE 10:
Implementar generador BPMN y plantilla Camunda 7.

FASE 11:
Crear ejemplos y ejecutar pruebas.

FASE 12:
Completar README y documentación.

No te limites a crear carpetas vacías.

Construye una primera versión funcional y extensible.

Antes de instalar dependencias o realizar operaciones externas solicita autorización.

Si una funcionalidad está fuera del alcance del piloto, deja documentada su interfaz, estado y plan de implementación. No simules que está terminada.

# 20. CRITERIOS DE ACEPTACIÓN DEL PILOTO

El piloto será satisfactorio cuando pueda demostrar:

1. Ingestión de CSV de Dynatrace.
2. Ingestión de JSON.
3. Normalización y correlación de datos.
4. Análisis inicial de código Java/Spring Boot.
5. Detección de APIs REST.
6. Detección de algunas dependencias y comunicaciones.
7. Construcción de paquetes TOON.
8. Documentación Markdown comprensible.
9. Recuperación selectiva del contexto.
10. Incorporación dinámica de un microservicio.
11. Incorporación dinámica de un flujo.
12. Modelo funcional-técnico unificado.
13. Revisión humana.
14. Aprobación explícita.
15. Generación de un BPMN con plantilla Camunda 7.
16. Apertura del archivo resultante en Camunda 7 Modeler.

Los demás analizadores deben estar identificados en el catálogo de capacidades con su estado real.

# 21. ENTREGA FINAL

Al finalizar informa:

1. Estructura creada.
2. Responsabilidad de cada módulo.
3. Agentes y Skills.
4. Analizadores implementados.
5. Analizadores pendientes.
6. Contratos y modelos.
7. Comandos disponibles.
8. Dependencias.
9. Pruebas realmente ejecutadas.
10. Limitaciones pendientes.
11. Procedimiento para realizar el primer análisis.

No inventes resultados.

Prioriza precisión, trazabilidad, documentación comprensible, expansión dinámica, reutilización de contexto y bajo consumo de créditos de GitHub Copilot.

NO HARDCODEAR MICROservicios, PROCESOS, DOMINIOS NI INTEGRACIONES.

NO INVENTAR COMPORTAMIENTOS.

NO DUPLICAR DOCUMENTACIÓN.

NO APROBAR AUTOMÁTICAMENTE.

NO GENERAR BPMN DEFINITIVO SIN APROBACIÓN HUMANA.
