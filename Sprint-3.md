Documentación asociada al **Sprint 3**. Se incluyen los informes de Sprint Planning, Sprint Review y Sprint Retrospective.

---
# Sprint Planning 
 
* Roles:
  * Team Advocate: Yushan
  * Scrum Master: Carlota
  * Product Owner: Pablo
  * Experto Git: Artem

* Tareas definidas:
  * Especificar el entrenamiento de modelos (hardware, datos y evaluación).
  * Profundizar riesgos.
  * Explicabilidad en capas (diagramas que expliquen cómo funciona vuestro sistema (1) a usuarios finales, (2) a auditoría/reguladores).
  * (OPCIONAL - SI HAY TIEMPO A DEBATIR) Reflexión posturas "marco" (aceleracionistas, safetyistas, escépticos).
* Materiales: documento de Google compartido, wiki de GitHub, mock-up, canal de WhatsApp.
* Entrega prevista: Martes por la tarde antes de la clase.
* Objetivo: especificar el entrenamiento de modelos (hardware, datos y evaluación) y profundizar desafíos éticos.
---
# Sprint Review

- **Memoria 4 y Especificación v3 finalizadas**, incluyendo la integración del feedback del debate y los siguientes anexos detallados:
  - **Anexo 1 (Especificación tras el debate):** Resolución del dilema de licencias, definición del Comité Ético y estrategia de API.
  - **Anexo 2 (Entrenamiento del sistema):** Definición de fuentes de datos, costes de hardware (NVIDIA H100) y huella de carbono.
  - **Anexo 3 (Profundización de riesgos):** Análisis de impacto a escala, dependencia psicológica y homogeneización del movimiento urbano.
  - **Anexo 4 (Personalización):** Definición de límites éticos (qué se personaliza y qué no) y enfoque en accesibilidad.
  - **Explicabilidad:** Desarrollo de diagramas por capas (Usuario vs. Auditoría).

- **Backlog del Sprint 3 completado**, con los siguientes hitos:
  - **Gestión del Repositorio:** Creación de `SECURITY.md` y reescritura de `CONTRIBUTING.md`.
  - **Estrategia de Modelo/Licencia:** Definición híbrida (Código GPL + Modelo propietario vía API) para proteger la propiedad intelectual sin cerrar el sistema.
  - **Justificación de Accuracy:** Defensa del objetivo >95% basada en literatura académica (paper de Sharma et al., 2015) y benchmarks híbridos.
  - **Fuentes de Datos:** Integración de minería de datos de periódicos y noticias para cubrir la falta de granularidad de los datos trimestrales del Ministerio.
  - **Gobernanza:** Especificación de la composición y poderes del Comité Ético (incluyendo capacidad de veto de emergencia).

- **Participación del equipo**:
  - **Pablo (Product Owner):** Lideró la estrategia de negocio (modelo propietario), coordinó la elección de temas de profundización mediante votación y defendió la viabilidad del proyecto y los plazos (2029) durante el debate.
  - **Carlota (Scrum Master):** Definió las métricas de evaluación del modelo (MAE, MSE, F1), organizó las votaciones para priorizar tareas y gestionó la coherencia terminológica sobre explicabilidad y sesgos.
  - **Artem (Git Expert):** Gestionó la documentación de seguridad en GitHub, definió la estrategia técnica de obtención de datos (scraping de noticias) y defendió la cobertura en zonas de bajos recursos.
  - **Yushan (Team Advocate):** Aseguró el enfoque en accesibilidad (rutas para sillas de ruedas), trabajó la narrativa de personalización ética y defendió la mitigación de sesgos en los reportes de usuario.
  - **Mario:** Desarrolló los diagramas de explicabilidad por capas y defendió la ambición de "perfección/élite" del sistema frente a las críticas sobre fallos en escenarios no controlados.

- **Resultado general**:
  Sprint muy intenso marcado por la defensa en el debate. Se ha logrado cerrar la especificación técnica y legal, justificando decisiones polémicas (como el uso de modelo propietario). El equipo mostró unidad al defender los ataques sobre la viabilidad del 100% de acierto.

---
# Sprint Retrospective

### Qué fue bien
- **Defensa en el debate:** El equipo supo repartirse las preguntas difíciles (Artem con datos técnicos, Mario con visión ambiciosa, Pablo con negocio), cubriendo las espaldas unos a otros de forma efectiva.
- **Contraparte:** Se evidenció la parte de "researh" y trabajo como contraparte, enunciando preguntas de alta calidad al grupo de Cegados por la IA.
- **Profundización técnica:** Los Anexos (especialmente Riesgos y Entrenamiento) alcanzaron un nivel de detalle superior, aportando datos reales de costes (AWS) y referencias académicas sólidas.
- **Resolución de bloqueos:** Se solucionó el dilema "Código Abierto vs. Negocio" mediante la solución de la API, satisfaciendo tanto la ética como la necesidad empresarial.
- **Organización democrática:** El uso de votaciones internas (gestionadas por Carlota) para elegir qué puntos profundizar funcionó muy bien para alinear al equipo rápidamente.

### Qué problemas hubo
- **Dudas sobre la granularidad de datos:** Hubo presión externa sobre cómo cubrir el hueco entre los datos trimestrales oficiales y la necesidad de tiempo real, exponiendo una debilidad inicial en la especificación.
- **Parálisis por análisis en los costes:** Perdimos demasiado tiempo intentando calcular al céntimo el coste eléctrico y de servidores AWS, debatiendo entre diferentes proveedores en lugar de elegir uno estándar rápido.

### Cómo se resolvieron
- **Expansión de fuentes:** Para resolver el problema de los datos trimestrales, se especificó el uso de noticias y reportes de usuarios como capas de información inmediata.
- **Simplificación de estimaciones:** Decidimos usar una única fuente de referencia (precios estándar de AWS y consumo oficial de NVIDIA) y asumir un margen de error, aceptando que es una estimación y no una factura real.
