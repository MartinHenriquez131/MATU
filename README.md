# MATU · Sistema de continuidad del cuidado

Proyecto de Capstone · Ingeniería en Informática · Duoc UC · segundo semestre 2026

> **Estado: construido y en demostración (noviembre de 2026).** Los siete
> objetivos específicos están cumplidos, y el sistema corre en un entorno de
> demostración con datos sintéticos: **https://matu-api-demo.up.railway.app**.
>
> Este repositorio reúne las evidencias de cada fase del curso y los documentos
> que las respaldan: la arquitectura, el modelo de datos, las decisiones
> técnicas, la validación con cuidadoras, la usabilidad, los documentos legales
> y los informes de revisión de cada cambio.
>
> **El código vive en un repositorio aparte:
> [MATU_PROYECTO](https://github.com/MartinHenriquez131/MATU_PROYECTO).**

## Descripción

MATU es un **sistema de continuidad del cuidado** para personas mayores con
demencia y, por extensión, con cualquier grado de dependencia.

Su núcleo es el **plan de cuidado**: convierte lo que sabe quien cuida —la
rutina del día, los horarios, qué hacer cuando la persona se agita a las tres de
la mañana, qué la calma, qué la altera, qué come— en algo escrito, ordenado y
**transferible**. Hoy ese conocimiento vive en la cabeza de una sola persona, y
esa es exactamente la razón por la que esa persona no puede ausentarse:
explicárselo a un relevo cuesta horas que no tiene. Con el plan, el relevo entra
por un enlace con PIN, que vence y se puede cortar, y el cuidador puede salir.

**La validación con cuidadoras cambió la forma de esa capa.** La versión mínima
obligatoria ya no son ocho secciones sino una **ficha de relevo de tres campos**
—su día, qué hacer si la persona se altera, a quién llamar—, y las demás
secciones quedan como ampliación opcional. La razón está en la sección
«Validación con cuidadoras» de este README y en el ADR-023.

De ese mismo plan se desprende lo segundo: **cuánto se consume de cada insumo**.
Con dos datos por producto —cuánto se usa al día y cuánto queda— el sistema
anticipa la fecha en que cada cosa se acaba, avisa antes y arma la lista de
reposición. Sobre esa lista opera, de forma opcional, el pedido a comercios, con
precio exacto y un solo cobro del total.

**El orden importa, y es lo que define al producto.** La predicción de consumo
existe *porque* existe el plan: nadie que no conozca a la persona cuidada puede
saber que usa cuatro pañales al día. Por eso el activo del sistema es el plan de
cuidado, la predicción es lo que lo vuelve accionable, y el despacho es un
servicio derivado —desacoplado, y reemplazable por «exporta tu lista y compra
donde quieras».

**MATU no es una aplicación de delivery.** Un delivery genérico puede traer
pañales. No puede saber cuándo se acaban ni permitirle a un hijo tomar el turno
del sábado.

## Problema que resuelve

Quien cuida a una persona mayor dependiente enfrenta dos problemas que parecen
distintos y no lo son.

**El primero es de continuidad.** El conocimiento de cómo se cuida a alguien
—la rutina, las señales, lo que funciona y lo que no— no está escrito en ninguna
parte. Vive en una sola cabeza. Traspasarlo a un hermano, a una cuidadora nueva
o a quien cubra un fin de semana cuesta horas de explicación, así que en la
práctica no se traspasa, y el cuidador principal queda sin poder ausentarse. Es
la raíz del agotamiento del cuidador.

**El segundo es de abastecimiento.** Los insumos de cuidado se consumen de forma
recurrente y su demanda cambia con el estado de la persona. El cálculo se lleva
de memoria y se compra cuando alguien nota que se está acabando, en artículos
que no admiten quedarse sin existencias. La salida de urgencia recae siempre en
el mismo familiar, y el gasto se reparte de manera informal entre hermanos, lo
que genera fricción y silencios.

Son el mismo problema visto dos veces: **el cuidado depende de una sola persona
que no puede delegar ni ausentarse.** MATU ataca esa dependencia haciendo
transferible el conocimiento y previsible el abastecimiento.

## Probar MATU

| | |
|---|---|
| **Entorno de demostración** | **https://matu-api-demo.up.railway.app** |
| Qué trae | Dos familias sintéticas (Soto y Riquelme), un catálogo con dos comercios ficticios y la página pública del relevo |
| Cuentas | Las cuentas de la demostración y cómo entrar están en el README de [MATU_PROYECTO](https://github.com/MartinHenriquez131/MATU_PROYECTO). La contraseña la entrega el equipo y no está en ningún repositorio |
| Pagos | Webpay Plus en el ambiente de integración de Transbank, con tarjetas de prueba. No se cobra dinero real |
| Cómo se restablece | [docs/entorno-demo.md](docs/entorno-demo.md), en unos 2 segundos |

**Solo datos sintéticos.** Ninguna persona real: correos de dominios reservados
(`example.com` y `example.org`) y celulares de la serie `+56 9 0000 00xx`. Toda
pantalla lleva el distintivo «Piloto académico con datos de prueba».

## Lo construido en el semestre

| Objetivo específico | Evidencia |
|---|---|
| 1 · Validar las siete hipótesis con criterios fijados antes | [Protocolo](docs/protocolo-entrevistas.md), [resultados](docs/resultados-entrevistas.md) y [ADR-023](docs/adr/ADR-023-cierre.md) |
| 2 · Aislar a cada familia con seguridad por fila forzada | 308 pruebas de aislamiento contra PostgreSQL real, en `backend/tests/test_aislamiento.py` de MATU_PROYECTO |
| 3 · Ficha de relevo con enlace que vence, se corta y registra cada apertura | Recorrido 2 en el teléfono ([TESTER/2026-11-20-MATU-80-recorridos.md](TESTER/2026-11-20-MATU-80-recorridos.md)) |
| 4 · Avisar antes de que se acabe cada insumo | Recorrido 3 en el teléfono (mismo informe) |
| 5 · Lista de insumos que sirve sin convenios comerciales | Recorrido 4 en el teléfono y la capa 3 apagada ([TESTER/2026-11-05-MATU-40-capa3-desacoplable.md](TESTER/2026-11-05-MATU-40-capa3-desacoplable.md)) |
| 6 · Pedido con un solo cobro del total confirmado | Recorrido 5 en el teléfono, y 4 de 4 casos contra Transbank ([TESTER/2026-11-10-MATU-62-transbank-venta-normal.md](TESTER/2026-11-10-MATU-62-transbank-venta-normal.md)) |
| 7 · Desplegado, con los seis recorridos críticos operativos | Despliegue final desde `main` el 20/11/2026, un día después de su fecha, con R1 a R6 en OK ([TESTER/2026-11-20-MATU-80-recorridos.md](TESTER/2026-11-20-MATU-80-recorridos.md)) |

- **Requisitos:** de los 25 obligatorios se cumplen 24, y el CI exige una prueba para cada uno. Falta RF-31, la conciliación con la boleta del comercio, porque con comercios ficticios no hay boletas que conciliar.
- **Carga (RNF-05):** la meta del piloto es 10 usuarios, 0 % de fallos y una mediana bajo 800 ms en cada paso. Se cumple sobre una base recién preparada ([TESTER/2026-11-22-MATU-80-carga-meta.md](TESTER/2026-11-22-MATU-80-carga-meta.md)). El pago se encarece con el volumen: es una limitación conocida, documentada en la arquitectura, que se corrige antes de producción.
- **Revisión:** cada cambio entró por pull request y Martín lo revisó con su informe en [`TESTER/`](TESTER/). Hay 45 informes.
- **El detalle técnico de los sprints 3 a 5** está en [Fase 3/Evidencias Grupales/parte-tecnica-jorge.md](Fase%203/Evidencias%20Grupales/parte-tecnica-jorge.md).

## Validación con cuidadoras

Documento completo: [docs/resultados-entrevistas.md](docs/resultados-entrevistas.md)

Diez entrevistas realizadas entre agosto y septiembre de 2026, cinco por
integrante, sin grabación, con consentimiento verbal anotado y con los criterios
de validación y refutación de cada hipótesis
[fijados por escrito antes de la primera](docs/protocolo-entrevistas.md). La
regla de zona intermedia del protocolo obligó a ampliar la muestra: cuatro
entrevistas más (E11 a E14, el 10 y 11 de noviembre), reclutadas por canal
concentrado.

| Hipótesis | Resultado |
|---|---|
| H1 · cinco minutos para el plan mínimo | **Refutada:** 3 de 10 bajo el umbral, y el criterio exigía 7. Activa el ADR-023 |
| H2 · el relevo es real y frecuente | **Validada:** 7 con relevo, 9 dejaron de salir, y 6 de 9 relevos fallaron por conocimiento tácito |
| H3 · quedarse sin un insumo ocurre y cuesta | **Validada en el límite:** 6 de 10, y el criterio exigía 6 |
| H4 · disposición a pagar $5.990 | **Validada:** 6 de 10 ya pagan por algo del cuidado |
| H5 · el gasto se reparte con fricción | **Validada con la ampliación:** 7 de 14, y el criterio pedía 5 |
| H6 · quien paga no es quien cuida | **Validada con la ampliación:** 6, y los cuatro aportantes dicen que lo pagarían ellos |
| H7 · canal concentrado de captación | **Validada con la ampliación:** 8, y los cuatro aportantes llegaron por los grupos de personas mayores del municipio |

**Las tres mediciones**, con mediana y rango, reemplazan a los supuestos del
equipo en la sección 16 de la arquitectura: canasta mensual de insumos con
mediana de $70.000 y rango de $0 a $300.000, una compra al mes, y seis de diez
familias pagando hoy por algún servicio de cuidado. Con esos valores el punto de
equilibrio del piloto se recalculó en **84 familias** para el modelo con
suscripción, contra 429 para el modelo de solo despacho.

**Qué cambió el producto por esta validación.** La versión mínima del plan de
cuidado pasó de ocho secciones a una ficha de tres campos (ADR-023), se agregó
el llenado asistido por un tercero, y el reparto del gasto entre varios
pagadores salió del alcance comprometido del semestre. Con H5 y H6 validadas en
la ampliación, ese reparto vuelve a la hoja de ruta como prioridad de la etapa
siguiente.

**Usabilidad con la app.** Dos rondas con personas
([ronda 1](docs/usabilidad/ronda-1-informe.md) y [ronda 2](docs/usabilidad/ronda-2-informe.md)).
En la segunda, las tres personas llenaron la ficha en menos de 3 minutos sin
ayuda, armaron el pedido en menos de 6 minutos, y el familiar que aporta pagó un
pedido ajeno sin ayuda.

## Arquitectura de la solución

Documento completo: [docs/arquitectura.md](docs/arquitectura.md), versión 1.2.
Tiene los 42 requisitos funcionales trazados a módulos, los diagramas y las
decisiones de arquitectura (ADR) con sus alternativas descartadas y sus
consecuencias, y dice qué parte quedó construida. GitHub lo renderiza con los
diagramas incluidos. Existe también una [versión navegable](docs/arquitectura.html),
con índice lateral, para leer fuera de GitHub o imprimir. Se genera desde el
`.md` con `docs/herramientas/generar_arquitectura_html.mjs`, así que dice lo
mismo: si cambia el `.md`, se vuelve a generar.

El sistema se diseñó en **tres capas con dependencia estrictamente
descendente**:

* **Capa 1 · Plan de cuidado: es el producto.** Persona cuidada, círculo
  familiar, ficha de relevo de tres campos como versión mínima, secciones
  opcionales, autorizaciones y acceso de relevo con registro de cada apertura y
  corte del enlace. Es el núcleo del dominio y el único lugar donde vive el dato
  sensible, cifrado con una clave propia por persona.
  **Sin esta capa, MATU es un despacho más.**
* **Capa 2 · Consumo y predicción: es el diferenciador computable.** Del perfil
  de consumo declarado deriva cuándo se acaba cada insumo, avisa antes y produce
  la lista de reposición. Es un cálculo que un delivery genérico no puede hacer,
  porque exige conocer a la persona cuidada.
* **Capa 3 · Despacho: es un servicio, no la razón de existir.** Catálogo con
  precios exactos, pedido, un solo cobro del total confirmado y retiro con
  código en el comercio. Desacoplada por diseño (ADR-002): con la capa apagada,
  la familia exporta su lista y compra donde quiera, y el sistema sigue
  entregando su valor central. Una prueba automática lo verifica.

Las dependencias apuntan siempre hacia abajo y nunca hacia arriba: `care_plan`
no sabe que existe `fulfillment`. Eso es lo que permite construir y demostrar el
producto sin haber cerrado un solo convenio.

**Módulos construidos:** `iam`, `care_circle`, `care_plan`, `consumption`,
`catalog`, `ordering`, `payments`, `fulfillment`, `notifications` y
`backoffice`, cada uno con `domain / application / infrastructure / api`.
**Diseñados y fuera del semestre:** `replenishment` (la reposición programada),
`settlement` (la liquidación automática) y `rx` (los medicamentos).

Definiciones de diseño relevantes:

* **Aislamiento entre familias** con Row Level Security forzado en PostgreSQL,
  sobre tres ejes de acceso: familia (`grupo_id`), comercio (`comercio_id`) y
  operación (`app.rol`). Un recurso de otra familia responde 404, nunca 403.
* **Datos sensibles cifrados** con AES-256-GCM y una clave por persona cuidada,
  lo que permite borrado criptográfico. Alineado con la Ley 21.719.
* **Dinero en pesos enteros**, sin punto flotante.
* **Un solo cobro del total confirmado** (ADR-027): precios exactos más un envío
  único, en Webpay Plus en venta normal, con un solo pagador. La única
  devolución es la anulación parcial a la misma tarjeta cuando un producto no
  se puede entregar. El reparto entre varios familiares queda diseñado y fuera
  del semestre.

## Estructura del repositorio

```
MATU/
├── README.md
├── Fase 1/                        evidencias del curso · fase 1
├── Fase 2/                        evidencias del curso · fase 2
├── Fase 3/                        evidencias del curso · fase final
│   ├── Evidencias Grupales/      presentación final, planilla de evaluación y parte técnica
│   └── Evidencias Individuales/  diarios de reflexión (3.1) y autoevaluaciones (3.2)
├── TESTER/                        informes de revisión de Martín, uno por cambio revisado
└── docs/                          documentos que respaldan las evidencias
    ├── arquitectura.md            documento de arquitectura · se lee en GitHub
    ├── arquitectura.html          versión navegable y para imprimir, generada desde el .md
    ├── modelo-datos.md            modelo de datos completo, con diagramas
    ├── estrategia-pruebas.md      niveles, metas, puertas del pipeline y definición de terminado
    ├── lenguaje.md                textos de la interfaz y términos que no se usan
    ├── entorno-demo.md            el entorno de demostración y cómo restablecerlo
    ├── backlog-sprints-1-3.md     historias, criterios y estimación del tramo
    ├── protocolo-entrevistas.md   guion y criterios de falsación
    ├── resultados-entrevistas.md  veredicto por hipótesis, mediciones y ampliación
    ├── ficha-proyecto.docx        ficha de una página, formato del curso
    ├── adr/                       ADR con archivo propio (023, 026 a 031); el resto, en la sección 14 de la arquitectura
    ├── diagramas/modelo-datos/    diagramas del modelo de datos y matriz de acceso
    ├── entrevistas/               fichas anonimizadas, y la ampliación E11 a E14
    ├── legal/                     política de privacidad, registro de tratamientos, consulta legal y revisiones normativas
    ├── usabilidad/                informes de las rondas 1 y 2
    ├── prototipo/                 prototipo de interfaz v1.1 y su generador
    ├── pruebas-concepto/          prueba de concepto de Transbank
    ├── sprints/                   calendario, planificación de los sprints 1 y 5, y reparto del equipo
    └── herramientas/              generador de arquitectura.html
```

El código está en
[MATU_PROYECTO](https://github.com/MartinHenriquez131/MATU_PROYECTO):
`backend/`, `web/` e `infra/`, sin aplicación móvil nativa (ADR-026).

## Tecnologías

| Área | Tecnología |
|---|---|
| Backend | Python 3.12, FastAPI, Pydantic v2 |
| Base de datos | PostgreSQL 16 con Row Level Security forzado, y Redis 7 |
| Acceso a datos | SQLAlchemy 2 con psycopg 3, Alembic |
| Trabajos programados | Tareas de línea de comando por grupo, con *transactional outbox*, que en Railway corren como servicios de cron |
| Aplicación web | Mobile first: React 19 con TypeScript, Vite y Tailwind CSS v4 (ADR-026, reemplaza a Flutter en el semestre). Trae la app de la familia, la página del relevo, la vista del comercio y la consola de operación |
| Pagos | Transbank, Webpay Plus en venta normal: un solo cobro del total confirmado (ADR-027) |
| Despliegue | Docker y Railway: un entorno de staging y uno de demostración |
| Calidad | GitHub Actions, pruebas de aislamiento y de arquitectura, Vitest y carga con k6 |
| Control de versiones | Git, GitHub |
| Gestión de tareas | Trello |

Las decisiones detrás de cada elección, y las alternativas que se descartaron,
están en los ADR del documento de arquitectura.

## Instrucciones para ejecutar

- **Para probar MATU** no hace falta instalar nada: está en línea en
  **https://matu-api-demo.up.railway.app** (ver «Probar MATU»).
- **Para levantarlo en un computador, sin Railway,** las instrucciones están en
  el README de [MATU_PROYECTO](https://github.com/MartinHenriquez131/MATU_PROYECTO),
  sección «Ejecutar MATU sin Railway».
- **Este repositorio no tiene nada que ejecutar.** Los documentos `.md` se leen
  directo en GitHub, y los `.html`, `.docx` y `.pptx` se descargan y se abren en
  el computador. La única herramienta es el generador de `arquitectura.html`, en
  `docs/herramientas/` (ver su README).

## Integrantes del equipo

* **Jorge Espinoza** · Product Owner y desarrollador
* **Martín Henríquez** · Scrum Master, despliegue, pruebas y revisión

## Metodología de trabajo

Scrum adaptado a un equipo de dos personas, con **sprints de una semana que
corren de viernes a jueves**. La definición, la arquitectura y la validación
ocuparon las seis primeras semanas del semestre. El sprint 0 de preparación se
extendió de la semana 7 a la 10, mientras se acordaba con el docente el entorno
de desarrollo. Del **viernes 16 de octubre al jueves 19 de noviembre** corrieron
cinco sprints de desarrollo, y después dos sprints de reserva antes de la
presentación final.

**Roles (ADR-030, desde el 5 de noviembre).** Jorge Espinoza es Product Owner y
desarrolla. Martín Henríquez es Scrum Master: despliega, prueba en el teléfono,
hace la usabilidad y las entrevistas, y revisa y fusiona cada pull request con
su informe en `TESTER/`. Nadie fusiona su propio trabajo.

El desarrollo es **asistido por inteligencia artificial**. Eso permitió agrupar
en cinco sprints el alcance que la arquitectura repartía en ocho, con tres
controles: la definición de terminado no tiene excepciones para el código
generado, los casos de prueba de las reglas críticas los decide el equipo, y
nunca se entregan datos reales ni secretos al asistente. El factor de
aceleración se midió en vez de suponerlo: dio **1,86**, contra el 1,8 que
suponía el calendario.

Capacidad declarada de **15 horas semanales por persona**, contra un alcance
comprometido de **213 horas**. El alcance se recortó dos veces y siempre antes
de construir: 41 horas al cerrar el diseño y 160 al cerrar la Fase 1. La
segunda tanda saca el reparto multi-pagador y la reposición programada, y cada
línea de ese recorte tiene justificación de evidencia además de la de capacidad.

El calendario está en [docs/sprints/calendario-sprints.md](docs/sprints/calendario-sprints.md),
y reemplaza las fechas de la sección 15.4 del documento de arquitectura. Las
tareas se gestionan en Trello.

## Otros documentos

* [Ficha de proyecto](docs/ficha-proyecto.docx): una página, en el formato que
  entregó el profesor.
* [Modelo de datos](docs/modelo-datos.md): tablas, aislamiento por fila,
  cifrado de la ficha y diagramas.
* [Estrategia de pruebas](docs/estrategia-pruebas.md): niveles de prueba,
  metas por capa, puertas del pipeline y definición de terminado.
* [Lenguaje de la interfaz](docs/lenguaje.md): los textos que ve cada persona y
  los términos que MATU no usa.
* [Entorno de demostración](docs/entorno-demo.md): qué hay, las cuentas y cómo
  se restablece.
* [Política de privacidad](docs/legal/politica-privacidad.md) y
  [registro de tratamientos](docs/legal/registro-tratamientos.md), con las
  revisiones normativas de cada historia en `docs/legal/`.
* [Backlog de los sprints 1 a 3](docs/backlog-sprints-1-3.md): historias con
  criterios de aceptación, estimación y orden de sacrificio.
* [Calendario de sprints](docs/sprints/calendario-sprints.md) y
  [planificación del sprint 1](docs/sprints/sprint-1-planificacion.md): fechas,
  supuesto de desarrollo asistido por IA y qué entra en cada sprint.
* [Prueba de concepto de Transbank](docs/pruebas-concepto/transbank.md): mostró
  que el débito no admite captura diferida, y llevó al ADR-027, con un solo
  cobro en venta normal.
* [Prototipo de interfaz](docs/prototipo/prototipo-v1.1.html): 36 pantallas y
  7 recorridos, más una [versión limpia](docs/prototipo/prototipo-pruebas.html)
  para pruebas con usuarios.
* [Protocolo de validación con cuidadores](docs/protocolo-entrevistas.md):
  siete hipótesis con criterios de falsación fijados antes de entrevistar.
* [Resultados de la validación](docs/resultados-entrevistas.md): veredicto por
  hipótesis, las tres mediciones, el recálculo del punto de equilibrio y la
  ampliación E11 a E14.
* [Cierre del ADR-023](docs/adr/ADR-023-cierre.md): H1 refutada con 3 de 10,
  y la capa 1 pasa a ser una ficha de relevo de tres campos.
* [Arquitectura en versión navegable](docs/arquitectura.html): versión 1.2,
  generada desde el `.md` (`docs/herramientas/`).

GitHub no renderiza archivos `.html`, `.docx` ni `.pptx`: hay que descargarlos
y abrirlos. El documento de arquitectura en `.md` sí se lee directo en el
navegador, con sus diagramas.

---

Proyecto académico. Todo el diseño y la documentación son originales del equipo.
