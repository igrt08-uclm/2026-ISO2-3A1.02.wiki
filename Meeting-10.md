# Meeting 10 – 29 November 2026

| | |
|---|---|
| **Fecha** | Domingo, 29 de noviembre de 2026 |
| **Hora** | 19:00 |
| **Lugar** | Discord, canal de voz *Meetings* (grabada con Craig) |
| **Preside** | Ignacio Romero Torres (coordinador) |
| **Toma el acta** | David Calzado Olmo |
| **Iteración** | Final de la Milestone 4 (C6, C7) · páginas: [[It6 C6 Patient portal]], [[It7 C7 Execution and reports]] |

*Agenda publicada antes de la reunión. Está en español de forma temporal; se pasará a inglés al terminar. El acta se escribirá en esta página después de la reunión.*

## Agenda
1. **Agentes y asignación de issues (propuesta de Ignacio).**
   - D-041 ya pide que el miembro se asigne la sub-issue y la pase a *In progress* antes de empezar.
   - **Propuesta:** que lo haga el propio agente al empezar con una issue y quite la asignación al terminar, para que dos agentes no trabajen nunca en la misma. Sustituye a la idea de un orquestador de agentes.
   - **A decidir:** quién queda como responsable de la issue al quitar la asignación, o si en su lugar se usa una etiqueta como `agent-working`.

2. **Milestone 3: cerrada.**
   - C4 y C5 tienen tag en `main`: [v0.4.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.4.0) (25/11, [#234](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/234)) y [v0.5.0](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/v0.5.0) (26/11, [#241](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/241)), tres y cuatro días después de la fecha límite (E-21).
   - **Releases:** solo existen los tags. Falta crear en GitHub la página *Releases* (con las notas de cada versión, como en v0.1.0 a v0.3.0) para v0.4.0 y v0.5.0.
   - **Médico de la orden ([#178](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/178), Rodrigo):** en la reunión 9 acordamos que cada orden clínica guarda qué médico la pidió. El código ya lo hace (`ClinicalOrder` tiene `requester`, puesto por el servidor). Solo faltan los documentos: AN-C4 D31 sigue en *To confirm* y el diagrama de análisis de C4 no lo muestra. Al actualizar los dos, se puede cerrar #178.
   - **Informes de test (laboratorio S.04.02):** the professor pidió publicar los resultados: el informe de Surefire (qué tests pasan o fallan) y el de JaCoCo (cobertura), generados con `mvn site` y enlazados desde una página *Test Reports* de la wiki. Hoy el `pom.xml` padre solo usa JaCoCo para comprobar el 80 % (D-033); no tiene sección `<reporting>` y la wiki no tiene esa página.
   - **A decidir:** quién crea las dos Releases y quién añade los informes de test.

3. **Milestone 4 (vence hoy, 29/11).**
   - **Hecho:** requisitos ([#179](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/179)), análisis ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217), [#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218)) y diseño ([#224](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/224), [#225](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/225)) de C6 y C7.
   - **Parches para C6 y C7, todos fusionados hoy:** C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)), C2 1.1.3 ([#254](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/254), cierra [#246](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/246)), C3 1.0.2 ([#250](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/250)), C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)) y C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)).
   - **UC10 (David), con las dos PR abiertas; falta que las apruebe otro miembro:**
     - Servidor: [#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255) (cierra [#196](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/196)), 49 tests del servidor y 3 de `common` de Adam, checks en verde.
     - Cliente: [#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256) (cierra [#195](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/195)), con los tests TC10C-04 a TC10C-40 de Adam, checks en verde. Falta la prueba manual. **Se fusiona después de la #255.**
     - Diseño tiene que confirmar las preguntas que se indican en cada PR.
   - **UC01 (Javier y David), en curso:** servidor ([#189](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/189)) y cliente ([#188](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/188)) en [`feature/UC01-server`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC01-server) y [`feature/UC01-client`](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/tree/feature/UC01-client), con el código de Javier y el diseño y los tests de Adam subidos hoy. **Todavía sin PR**, y las dos ramas tienen conflictos con `develop`.
   - **Sin empezar:** UC09 ([#197](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/197), espera a que se fusione UC10) y UC04 ([#190](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/190), espera a UC01). Las dos son de David y Adam hace el diseño de tests y los tests. Faltan las versiones v0.6.0 y v0.7.0.
   - **A decidir:** quién revisa cada PR, las versiones (ver *Dependencias*) y las nuevas fechas. Como en la Milestone 3, la fecha límite no se cambia, para que se vea el retraso.

4. **Preguntas abiertas del análisis de C6 y C7** (Rodrigo). Al analizar C6 y C7 encontró 8 cosas que necesitan de componentes ya terminados (C1, C3, C5) o que solo puede contestar Requisitos. Cinco ya están resueltas con los parches y quedan tres. La lista completa está más abajo.
   - **Punto 3 – ¿Qué médico tiene cada paciente?** C7 lo necesita (por ejemplo, para que un médico vea la lista de trabajo de sus pacientes), pero `Patient` no tiene médico asignado. **A decidir:** quién lo asigna. Propuesta: el personal de admisiones, al registrar o modificar el paciente en UC12 (un parche de C3).
   - **Punto 6 – Peticiones de cambio de cita.** En UC01 (C6) el paciente puede pedir que se mueva una cita, pero en UC13 (C5) admisiones no puede ver esas peticiones ni marcarlas como atendidas. El parche de C5 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) se fusionó sin ello. **A decidir:** hacerlo en un parche nuevo de C5 o dejarlo fuera.
   - **Punto 8 – Dos preguntas para Requisitos.** Cuántos aspectos tiene la encuesta de satisfacción de UC04 y cómo se puntúan, y si un informe de UC09 necesita un estado *READY* entre *DRAFT* y *VALIDATED*. Los diseños ya eligieron cuatro aspectos de 1 a 5 y solo *DRAFT → VALIDATED*. **A decidir:** confirmarlo.

5. **PlantUML: los caminos de error de los diagramas de secuencia** ([#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)). Al pasar de Visual Paradigm a PlantUML (D-046), los diagramas de secuencia de análisis se quedaron solo con el flujo principal; se perdieron los caminos alternativos (por ejemplo, un usuario sin permiso o datos no válidos). **Propuesta:** dibujarlos dentro de cada diagrama como cajas `alt`/`else`, numerados según el paso donde empiezan (`3a`, `3b`). **A decidir:** si lo hacemos y quién completa los diagramas de C1 a C5.

6. **T2, parte de testing (entrega 15/12)** ([[Testing Part]]). Cada problema pasa por tres pasos (programa → diseño de pruebas → tests JUnit), cada uno hecho por un pair distinto.

   | Problema | Paso 1 – Programa | Paso 2 – Diseño de pruebas | Paso 3 – Tests JUnit | Siguiente paso |
   |---|---|---|---|---|
   | [P1 · Parking](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1) | ✔ Pair 1 | ✔ Pair 2 ([PDF](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/blob/develop/ISO2-2026-Grupo3A102-Testing-P1.pdf), 28/11) | ✔ Pair 3 ([PR #15](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/15), 29/11): 52 tests, 100 % de líneas, [informes](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/wiki/Test-reports) | Terminado: `develop` fusionada en `main` ([PR #16](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/16)); un cambio posterior de documentos ([PR #17](https://github.com/MarcosLorCar/ISO2-2026-Grupo3A102-Testing-P1/pull/17)) está solo en `develop` |
   | [P2 · Scholarships](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2) | ✔ Pair 2 (24/11) | ✔ Pair 3 ([PDF](https://github.com/JavierVilla5/ISO2-2026-Grupo3A102-Testing-P2/blob/develop/ISO2-2026-Grupo3A102-Testing-P2.pdf), 29/11, 115 casos) | ⏳ Pair 1, sin empezar ([#161](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/161)) | **Pair 1** escribe los tests en una rama `hotfix` desde `develop`; después `develop` → `main` |
   | [P3 · Irrigation](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3) | ✔ Pair 3 | ✔ Pair 1 ([PDF](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/blob/develop/ISO2-2026-Grupo3A102-Testing-P3.pdf), completado el 29/11 en [PR #25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25)) | ✔ Pair 2 ([PR #23](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/23) y [PR #26](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/26), 29/11): 200 tests, 98 % de líneas, [informes](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/wiki/Test-reports) | Terminado: CI añadida ([PR #27](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/27)) y `develop` fusionada en `main` ([PR #24](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/24)); la última actualización de documentos también está en `main` ([PR #32](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/32)) |

   - El Pair 3 (Denis, Rodrigo, David) ha terminado sus dos pasos. Solo queda el paso 3 de P2 (Pair 1), que ya puede empezar.
   - En el repositorio principal, [#159](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/159) (paso 1 de P2) está cerrada y el PDF de P2 está enlazado en [[Testing Part]].
   - **Diseño de pruebas de P3 completado (Pair 1):** [PR #25](https://github.com/DavidCOAlmagro/ISO2-2026-Grupo3A102-Testing-P3/pull/25), fusionada el 29/11, tiene los 10 apartados de TW.02.01 y [#163](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/163) está cerrada. El Pair 2 ya añadió los tests de los casos nuevos.
   - **A decidir:** las fechas de lo que queda, para acabar antes del 15/12. Propuesta: paso 3 de P2 para el jueves 10/12; Ignacio sube el ZIP con los tres PDF ([#166](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/166)) para el domingo 13/12.

7. **Ruegos y preguntas, y próxima reunión.** Las Milestones 5 (It8) y 6 (It9) vencen el 06/12.

## Dependencias de la Milestone 4 y cómo corregirlas

**Qué espera a qué:**

| Tarea | Espera a |
|---|---|
| Fusionar el cliente de UC10 ([#256](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/256)) | Que se fusione el servidor de UC10 ([#255](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/255)) |
| UC09 (primero servidor, luego cliente) | Que UC10 esté fusionado |
| Cliente de UC01 (#188) | Que se fusione el servidor de UC01 (#189) |
| UC04 | Que UC01 esté fusionado |

**Qué hacer, en orden:**

1. **UC10 servidor:** otro miembro revisa y aprueba la PR #255, y se fusiona.
2. **UC10 cliente:** hacer la prueba manual, otro miembro aprueba la PR #256 y se fusiona.
3. **UC01 servidor:** avisar a Javier, hacer *merge* de `develop` en `feature/UC01-server` (sin *rebase*), arreglar los conflictos, comprobar con `mvn -B verify` y abrir la PR.
4. **UC01 cliente:** lo mismo en `feature/UC01-client`, después del servidor.
5. Después, **UC09** y **UC04**.

**Cómo arreglar los conflictos:**

- **Ahora, UC01 con `develop`:** solo choca `doc/plans/C6-context.md`. En las líneas de UC01 se deja el texto de la rama (quitando «tests of Adam pending», porque ya están) y en las de UC04 el de `develop`. En la rama del servidor, la línea de #188 se deja como en `develop`.
- **Cuando UC10 esté fusionado:** UC01 chocará además en los `pom.xml`, y en el cliente también en `Main` e `IU_Welcome`. Hay que **conservar las dos partes** (los módulos y botones de UC01 y de UC10).
- **Versiones:** UC01 y UC10 usan las dos `common` 1.14.0-SNAPSHOT y `client-c1-access` 1.2.10-SNAPSHOT.

**Propuesta para las versiones (a decidir):** la primera que se fusione se queda con el número actual y la segunda coge el siguiente. Como UC10 ya tiene las PR abiertas:

| Módulo | UC10 (primera) | UC01 (segunda) |
|---|---|---|
| `common` | 1.14.0-SNAPSHOT | 1.15.0-SNAPSHOT |
| `client-c1-access` | 1.2.10-SNAPSHOT | 1.2.11-SNAPSHOT |

- Los módulos nuevos no cambian: C6 y C7 empiezan en 1.0.0.
- Quien fusione segundo cambia el número en los `pom.xml` (incluido el `pom.xml` padre), actualiza los documentos que lo citen y pasa `mvn -B verify`.
- Si el cliente de UC01 se fusionara antes que el de UC10, en `client-c1-access` se cambian los papeles.

## Registros que faltan por milestone
Estado a 29/11. Enviad o añadid lo que falte ([[Self-assessment and experience]], [[Token usage]] y las horas reales de [[Planification]]).

| Milestone | Autoevaluación | Tokens | Horas reales |
|---|---|---|---|
| 1 (It1) | ✔ Todos | ✔ Todos (Ignacio solo una estimación global) | ✔ Todos |
| 2 (It2, It3) | Ignacio, Rodrigo, Denis, Javier, Adam | ✔ Todos (Ignacio solo una estimación global) | ✔ Todos |
| 3 (It4, It5) | Ignacio, Rodrigo, Denis, Javier, Adam | Incompleto: Rodrigo (hasta 18/11), Marcos (hasta 20/11), Javier (hasta 17/11), Denis (nada después del 12/11) | Ignacio, Rodrigo, Denis, Adam |
| 4 (It6, It7) | Ignacio, Rodrigo, Marcos, Denis, Javier, Adam | Ignacio, Denis, Javier, Adam. Incompleto: Rodrigo (hasta 23/11), Marcos (hasta 26/11) | Ignacio, Denis, Javier, Adam |

## Preguntas abiertas del análisis de C6 y C7 (lista completa)

Escritas por Rodrigo en el análisis de C6 ([#217](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/217), AN-C6) y C7 ([#218](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/218), AN-C7). Cada punto es algo que C6 o C7 necesita de otro componente, o una pregunta para Requisitos.

| # | Qué hace falta, en corto | Dónde | Estado a 29/11 |
|---|---|---|---|
| 1 | Permisos nuevos: el paciente usa el portal (`USE_PATIENT_PORTAL`) y el médico registra ejecuciones y escribe informes (`RECORD_EXECUTIONS`, `WRITE_REPORTS`). | C1 · AN-C6 D46, AN-C7 D57 | ✔ Hecho en el parche de C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)) |
| 2 | Cuando un paciente inicia sesión, el servidor debe saber qué paciente es: la cuenta se enlaza con un paciente. | C1/C3 · AN-C6 D48 | ✔ Hecho en el parche de C1 1.2.5 ([#249](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/249)) |
| 3 | Cada paciente tiene un médico asignado. ¿Quién lo asigna? | C3 · AN-C7 D59 | ❓ A decidir (punto 4 de la agenda) |
| 4 | Lista de trabajo por médico en UC14, no solo por sala (también responde a AN-C5 D44). | C5 · AN-C7 D60 | ✔ Hecho en el parche de C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 5 | Citas: el paciente puede confirmarlas (la confirmación se borra si la cita se mueve) y se pueden marcar como realizadas; C5 ofrece estas operaciones a C6 y C7. | C5 · AN-C6 D49, D51; AN-C7 D62, D63 | ✔ Hecho en el parche de C5 1.2.1 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 6 | Admisiones no puede ver en UC13 las peticiones de cambio de cita de los pacientes ni marcarlas como atendidas. | C5 · AN-C6 D52 | ❓ A decidir (punto 4 de la agenda) |
| 7 | Cuando se cancela una cita, su necesidad vuelve a *pending*, para poder reservarla otra vez. | C4/C5 · AN-C6 D53, AN-C7 D62 | ✔ Hecho en el parche de C4 1.1.1 ([#251](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/251)); las citas realizadas, en el parche de C5 ([#253](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/pull/253)) |
| 8 | Encuesta de UC04: cuántos aspectos y qué escala; informes de UC09: ¿hace falta el estado *READY*? | Requisitos · AN-C6 D54, AN-C7 D65 | ❓ Confirmar lo que eligieron los diseños (punto 4 de la agenda) |

**Escenarios alternativos en los diagramas de secuencia** (nota para Marcos, [#177](https://github.com/igrt08-uclm/2026-ISO2-3A1.02/issues/177)): al migrar los diagramas de comunicación a diagramas de secuencia en PlantUML (D-046), se perdieron los escenarios alternativos: los `.puml` de `doc/analysis/` solo muestran el flujo principal. Para C6 y C7 se propone dibujarlos como fragmentos `alt`/`else`, con los mensajes de una alternativa numerados como el paso donde empieza más una letra (`3a`, `3b`). Si el equipo está de acuerdo, los diagramas de C1–C5 se podrían completar igual en otra pull request.
