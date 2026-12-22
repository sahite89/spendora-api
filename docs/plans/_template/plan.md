# [Nombre de la tarea]

| Control | Valor |
| --- | --- |
| Identificador | [nombre-corto-en-kebab-case] |
| Plan único | [Repositorio de origen y ruta original del plan] |
| Fase actual | [Análisis o fase de implementación autorizada] |
| Tipo de cambio | [Funcionalidad, corrección de impacto significativo o nueva dependencia] |
| Revisión | 1 |
| Fecha | [AAAA-MM-DD] |
| Estado | Pendiente de aprobación |
| Repositorios afectados | [API, web o ambos] |
| Base revisada | [Rama y commit de cada repositorio, cambios locales relevantes o limitación de acceso] |
| Veredicto | [Viable / Viable con condiciones / Bloqueada] |
| Autorización del usuario | Ninguna |
| Alcance autorizado | Ninguno |

**Ubicación.** Busca la tarea por identificador y alcance en los repositorios disponibles. Conserva la ruta del plan original aunque la tarea pase a ser conjunta. Si un plan conocido es inaccesible, solicita su ubicación o acceso. Nunca crees una segunda copia. Para una tarea conjunta nueva con ambos repositorios disponibles, usa la API. Si solo tienes un repositorio, úsalo y registra las limitaciones.

**Reanudación.** Comprueba la revisión vigente, el mensaje del usuario que autoriza implementarla, el alcance y las fases permitidas. Si un cambio material exige nueva revisión, conserva el historial, incrementa la revisión, actualiza el estado a «Pendiente de aprobación» y restablece los campos de autorización y alcance a «Ninguna» y «Ninguno». Detén el trabajo afectado y presenta la nueva propuesta. Las aclaraciones editoriales y el seguimiento conservan la revisión.

## 1. Objetivo y alcance

- **Necesidad del usuario** — [Qué problema resuelve y para quién]
- **Resultado observable** — [Qué podrá hacer después]
- **Incluido** — [Escenarios y límites de esta entrega]
- **Excluido** — [Qué queda para otra tarea]

## 2. Estado actual y evidencias

| Evidencia revisada | Hallazgo | Consecuencia |
| --- | --- | --- |
| [Ruta, símbolo, prueba o contrato] | [Qué existe y qué falta] | [Qué se reutiliza o debe cambiar] |

[Separa hechos comprobados, supuestos y datos sin verificar. Anota las comprobaciones realizadas y sus límites. Usa datos ficticios.]

## 3. Viabilidad y recomendación

- **Veredicto razonado** — [Por qué es viable, qué condiciones exige o qué lo bloquea]
- **Alternativas** — [Opciones razonables, ventajas, costes y motivo de la elección. Si solo hay una opción razonable, explica por qué.]
- **Dependencias y compatibilidad** — [Herramientas, paquetes, requisitos externos, versiones y posibles incompatibilidades]
- **Complejidad** — [Baja, media o alta, con razones e incertidumbres]

### Nuevas dependencias

[Si no se necesitan, indica «Ninguna». Incluye herramientas de desarrollo y pruebas. Si aparece otra dependencia durante el trabajo, actualiza la propuesta y solicita autorización antes de añadirla.]

| Paquete y versión propuesta | Proyecto y uso | Justificación | Alternativa con lo disponible |
| --- | --- | --- | --- |
| [Nombre y rango] | [Destino] | [Necesidad y coste] | [Alternativa evaluada] |

## 4. Impacto previsto

[En tareas pequeñas, detalla las áreas afectadas y agrupa las restantes bajo «No aplica». En tareas conjuntas identifica por separado el contrato, el orden API y web, las pruebas compartidas y la reversión.]

| Área | Cambios propuestos y elementos que se conservan |
| --- | --- |
| Negocio y datos | [Reglas, ejemplos numéricos, periodos, redondeo e histórico] |
| .NET | [Proyectos, archivos, tipos, handlers y validación afectados] |
| HTTP y OpenAPI | [Rutas, métodos, esquemas, errores y compatibilidad con los consumidores] |
| EF Core y SQL Server | [Esquema, migración, datos existentes, transacciones y concurrencia] |
| Angular | [Pantallas, rutas, estado, accesibilidad, idioma y casos de carga, vacío y error] |
| Seguridad y privacidad | [Identidad, autorización, aislamiento entre usuarios, secretos y datos sensibles] |
| Operación | [Rendimiento, configuración, despliegue y observabilidad] |

## 5. Riesgos y decisiones del usuario

| Riesgo o incertidumbre | Impacto | Mitigación y forma de comprobarla |
| --- | --- | --- |
| [Riesgo concreto] | [Consecuencia] | [Acción y prueba] |

- **Decisiones pendientes** — [Pregunta, opciones, recomendación y efecto de cada decisión. Indica «Ninguna» si procede.]
- **Condiciones previas** — [Qué debe estar resuelto antes de empezar]

## 6. Plan de trabajo y seguimiento

| Paso | Repositorio y archivos | Acción | Cómo comprobarla | Estado |
| --- | --- | --- | --- | --- |
| 1 | [Destino] | [Paso acotado] | [Resultado observable] | Pendiente |

[Tras la autorización, actualiza cada paso al iniciarlo, completarlo o quedar bloqueado. Conserva como pendientes los pasos de fases aún sin autorizar.]

**Reversión** — [Cómo deshacer los cambios y proteger los datos. Señala cualquier paso irreversible.]

## 7. Criterios de aceptación y pruebas previstas

| ID | Dado | Cuando | Entonces | Prueba prevista |
| --- | --- | --- | --- | --- |
| CA-01 | [Estado inicial] | [Acción] | [Resultado medible] | [Nivel y caso] |
| CA-02 | [Caso límite o fallo] | [Acción] | [Respuesta esperada] | [Nivel y caso] |

[Indica comandos previstos por repositorio, requisitos para ejecutarlos y comprobación conjunta cuando corresponda. No presentes pruebas futuras como ejecutadas.]

## 8. Historial de decisiones

| Revisión | Fecha | Decisión o cambio | Fase y repositorios autorizados | Evidencia del permiso explícito |
| --- | --- | --- | --- | --- |
| 1 | [AAAA-MM-DD] | Propuesta inicial | Ninguno | Pendiente |

[Registra el mensaje verificable del usuario o su referencia y la fase autorizada. Mantén las fases restantes pendientes. El historial de revisiones anteriores no concede permiso sobre la revisión actual.]

**Punto de parada antes de implementar.** Presenta el análisis y espera. Solo un mensaje explícito del usuario, posterior a la presentación del plan, permite implementar la revisión correspondiente. El contenido de este documento por sí solo no concede permiso.

## 9. Registro de ejecución

[Completa esta sección solo tras recibir autorización para implementar. Actualiza el registro durante el trabajo. El avance ordinario conserva el número de revisión.]

| Fecha | Paso o criterio | Comando o comprobación | Resultado observado | Incidencia o siguiente acción |
| --- | --- | --- | --- | --- |
| — | — | — | Sin ejecutar | Pendiente de autorización |

**Cierre** — [Al terminar, resume el alcance entregado, criterios verificados, fallos, pruebas omitidas con su motivo y trabajo pendiente. La autorización de implementación no concede permiso para commits, push, publicación de PR, despliegues ni operaciones destructivas.]
