Guía de referencia para cubrir los distintos niveles de pruebas en una aplicación web con alta concurrencia. (Colocando de ejemplo un stack tipico: Angular, .NET y PostgreSQL)

| Tipo de test | Qué valida en la app de postulaciones | Herramientas recomendadas |
| :--- | :--- | :--- |
| **Unitarios (lógica / dominio)** | Reglas de elegibilidad, fechas de cierre, puntaje, transiciones de estado, validaciones | **.NET:** xUnit o NUnit + FluentAssertions / Moq o NSubstitute. **Angular:** Vitest o Jest. |
| **Componentes UI aislados** | Estados visuales de formularios, tablas de postulantes, modales de rechazo, accesibilidad local | **Storybook** (con *interaction tests*) o pruebas de componente en Angular. |
| **Integración backend + BD** | Repositorios, transacciones, restricciones únicas (evitar doble postulación), migraciones EF Core | **`WebApplicationFactory<Program>`** + **Testcontainers** (PostgreSQL real en Docker). |
| **API / Contratos & Auth** | Códigos 401/403 por rol, JWT/OIDC, paginación, idempotencia, esquemas JSON/OpenAPI | **Bruno** (colecciones en Git), **Respawn** (limpieza rápida de BD entre tests) o **Schemathesis** (fuzzing de contratos). |
| **E2E / Flujos multi-rol** | Postularse, revisar CV, cambiar estado, notificaciones, contextos de sesión separados | **Playwright** (múltiples `storageState` por rol y *fixtures* de datos). |
| **Regresión visual** | Desbordes en tablas, estados vacíos, responsive en formularios de postulación | **Playwright (`toHaveScreenshot()`)** o **BackstopJS** (baseline fijado en entorno igual). |
| **Carga, estrés y concurrencia** | Miles de postulantes enviando en el último minuto, *locks* en PostgreSQL, *rate limiting* | **k6** (scripts en JS/TS fáciles de versionar) o **Gatling** / **JMeter**. |
| **Seguridad (SAST / DAST / deps)** | IDOR (ver postulación ajena), inyección, *secrets* filtrados, paquetes vulnerables | **SonarQube** (calidad/SAST), **OWASP ZAP** (DAST en staging), **Trivy** o `dotnet list package --vulnerable`. |
| **Accesibilidad** | Navegación por teclado, etiquetas ARIA, contraste en portales públicos | **axe-core** integrado con Playwright (`@axe-core/playwright`). |