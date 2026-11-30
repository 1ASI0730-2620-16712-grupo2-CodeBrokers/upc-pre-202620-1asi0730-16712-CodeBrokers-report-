# 6. Conclusiones

## 6.1 Conclusiones y recomendaciones

Al cierre del Sprint 4, el equipo CodeBrokers entrega VitaLink como una solución completa y desplegada: una Landing Page pública, una Web Application en Vercel y unos RESTful Web Services en Azure con persistencia en PostgreSQL. Esta sección contrasta lo alcanzado frente a los Problem Statements, los assumptions y los Hypothesis Statements formulados en el Capítulo I, resume el incremento de cada sprint y enuncia las limitaciones y recomendaciones con las que el equipo cierra el proyecto.

### Conclusiones respecto de los Problem Statements

El **Problem Statement 1** planteaba la ausencia de un sistema digital que permita el monitoreo continuo del adulto mayor y la detección oportuna de situaciones de riesgo. El producto final resuelve su flujo central: el profesional registra una medición, la API la evalúa contra las reglas de monitoreo del paciente, genera la alerta de forma automática con su severidad y la deja disponible para su atención y trazabilidad. Esa capacidad se materializa en los bounded contexts de Preventive Monitoring y Alerting definidos en la sección 4.6 y en las historias de usuario US-07 a US-20. La resolución es funcional, no medida: el sistema detecta y avisa, pero el equipo no cuenta aún con datos de uso real que demuestren una reducción efectiva de los intervalos sin cobertura.

El **Problem Statement 2** planteaba la falta de un canal centralizado entre el adulto mayor, su red familiar y los proveedores de atención. El análisis de competidores mostró que las soluciones existentes —cuYdo, CuidApp y Silver-Digi— atienden parcialmente la coordinación familiar, pero ninguna integra al proveedor de salud dentro del mismo flujo de atención. VitaLink cubre esa brecha con la doble vista (profesional y familiar): el familiar registra al paciente y lo vincula con su clínica y su profesional, recibe el aviso de cada alerta por correo y dentro de la aplicación, y el profesional atiende la alerta y deja una observación asociada. El canal compartido existe y funciona de punta a punta en el entorno desplegado.

### Conclusiones respecto de los assumptions

Los supuestos del Capítulo I eran cuatro, y su grado de contraste es distinto. El **Supuesto 2** —que los adultos mayores aceptarán herramientas digitales si la interfaz es simple y accesible— guio las decisiones de diseño del Style Guideline (sección 4.1) y de la arquitectura de información (sección 4.2), y se contrastó parcialmente con las entrevistas de validación (sección 5.3.2) y la evaluación según heurísticas (sección 5.3.3). Ese contraste es cualitativo y sobre una muestra pequeña, por lo que no basta para darlo por confirmado.

Los **Supuestos 1, 3 y 4** —adopción por parte de los familiares, disposición de las clínicas a integrarse y capacidad de anticipación derivada de centralizar la información— dependen de un uso sostenido por usuarios reales y de acuerdos con proveedores de salud, condiciones que un proyecto académico no alcanza. El producto final habilita su contraste, pero ninguno puede considerarse confirmado por el hecho de que la solución exista: hacerlo sería confundir la entrega de una funcionalidad con la validación de su efecto.

### Conclusiones respecto de los Hypothesis Statements

Las cinco hipótesis del Capítulo I comprometen resultados medibles sobre el comportamiento de los usuarios: adopción del monitoreo preventivo, reducción del tiempo de respuesta, mejora del seguimiento, reducción del tiempo de contacto con un proveedor y aumento de la frecuencia de uso. Para medirlas se necesita un periodo de operación con usuarios reales. En consecuencia, **al cierre del Sprint 4 ninguna de las cinco hipótesis ha sido validada ni refutada**.

Lo que sí queda establecido es la instrumentación para validarlas: cada hipótesis tiene historias de usuario con criterios de aceptación en formato Gherkin, y el esquema de base de datos de la sección 4.8 y los servicios implementados registran las marcas de tiempo de generación y de atención de cada alerta, el responsable que la atiende y el historial por paciente. Con esos registros se puede calcular el tiempo de respuesta ante una alerta y la frecuencia de uso cuando el sistema opere con usuarios reales. Dejar esa medición prevista desde el diseño es, en términos de Lean UX, el resultado más relevante del trabajo respecto de las hipótesis.

### Conclusiones respecto del incremento entregado

**Sprint 1 (AV1).** El objetivo se cumplió en su totalidad: las seis historias del épico EP-01 y la historia técnica TS-01 alcanzaron sus criterios de aceptación, con 17 Story Points comprometidos y entregados, y la Landing Page quedó accesible públicamente mediante HTTPS.

**Sprint 3 (AV2).** El equipo desplegó la primera versión de los RESTful Web Services en Azure, con persistencia en PostgreSQL, y la Web Application pasó a consumir datos reales en el flujo de alertas. Se completaron 42 de los 53 Story Points comprometidos y el Sprint Goal se cumplió: funcionó la generación, el seguimiento y el aviso por correo de alertas. Cuatro elementos (11 Story Points) se retiraron del sprint y pasaron al Sprint 4. La retrospectiva atribuyó el ajuste de alcance a la subestimación de algunas historias y a la concentración de integraciones al final del sprint.

**Sprint 4 (TB2).** El equipo completó los RESTful Web Services y la Web Application y los desplegó en Azure y Vercel. Se finalizaron las 32 tareas del sprint (97 horas estimadas) y las 10 historias y tareas del Sprint Backlog (41 puntos de historia), y el Sprint Goal se cumplió: un usuario registrado inicia sesión, ve solo los pacientes que le corresponden, registra una medición que genera una alerta automática, y los familiares y el proveedor reciben el aviso. El incremento incluye el registro de proveedores y familiares con validación de licencia, la autorización por rol con JWT, la generación automática de alertas al guardar una medición, las reglas de monitoreo con rangos anidados por severidad, las notificaciones por correo con reintentos y dentro de la aplicación, la documentación OpenAPI publicada en la API desplegada y las pruebas unitarias ejecutadas en el pipeline. La subtarea de verificación de cuenta por correo se descartó del alcance. Participaron en el sprint cinco integrantes, tras el retiro de Rodriguez Gonzales, Leonel German del curso.

A lo largo de los sprints del ciclo se repite un patrón: las entregas se cumplieron cuando el alcance se dividió en tareas pequeñas con responsable y se integró de forma continua, y se retrasaron cuando las integraciones se concentraron al final del sprint, como ocurrió de nuevo en el Sprint 4, donde el gráfico de trabajo pendiente solo baja con claridad hacia el cierre.

### Limitaciones del producto final

- Las pruebas automatizadas cubren la autorización, los tokens y la evaluación de riesgo, pero no los endpoints ni la Web Application.
- La validación de licencias usa un registro simulado de 20 licencias ficticias, no una fuente oficial.
- El correo se envía con una cuenta de Gmail, sin dominio propio ni garantías de entrega propias de un servicio transaccional.
- La autorización se aplica por rol y por usuario autenticado, pero no por vínculo explícito con cada paciente en todos los recursos.
- La verificación de cuenta por correo con token de un solo uso quedó fuera del alcance.
- Las hipótesis de impacto no se validaron con usuarios reales.

### Recomendaciones

1. **Validar las hipótesis con un piloto.** Operar VitaLink con un grupo reducido de familias y un proveedor de salud durante varias semanas, y calcular con los registros ya instrumentados el tiempo de respuesta ante alertas y la frecuencia de uso. Es la única forma de pasar de un producto funcional a evidencia de impacto.

2. **Reemplazar los componentes simulados antes de cualquier uso real.** Sustituir el registro simulado de licencias por una fuente oficial, usar un proveedor de correo transaccional con dominio propio y completar la verificación de cuenta por correo.

3. **Ampliar las pruebas automatizadas.** Incorporar pruebas de integración de los endpoints y pruebas de la Web Application en el pipeline, y exigir su paso en cada Pull Request.

4. **Completar la autorización por vínculo con el paciente.** Verificar en cada recurso que el usuario autenticado está vinculado con el paciente consultado, para que el control de acceso no dependa solo del rol.

5. **Mantener la trazabilidad entre el Capítulo III y el Capítulo V.** El Sprint Backlog llegó a referirse a una versión anterior del Product Backlog, lo que produjo inconsistencias en identificadores y estimaciones. Conviene propagar todo cambio del Capítulo III a las secciones del Capítulo V en el mismo Pull Request.

6. **Verificar la compilación del informe en cada Pull Request.** El documento llegó a pasar varios días sin poder generarse en PDF por un error de sintaxis, sin que el equipo lo advirtiera. Incorporar la generación del PDF como paso de verificación previo a cada integración evita que un error de formato llegue hasta la fecha de entrega.

7. **Consolidar `develop` en `main` antes de cada entrega y repartir las integraciones a lo largo del sprint.** Los analíticos de colaboración de GitHub se calculan sobre la rama por defecto, y concentrar las integraciones al final concentra también el riesgo.

\newpage
