# Desafío 2 · Programador Junior · Optimus Equipment

Gracias por postular al puesto de **Programador Junior**.

El objetivo es conocer cómo trabaja con los fundamentos: base de datos, API, validación, Git y documentación. Desarrolle los tickets en el orden indicado.

**Plazo: desde que reciba el correo hasta el lunes 11 de enero de 2027 a las 9:00 a. m. (hora de Lima).** Lo que se suba después no se considera.

## Contexto

El almacén presta herramientas (taladros, amoladoras, llaves de torque) a los trabajadores y lo anota en un cuaderno. Las herramientas se pierden y nadie sabe quién las tiene. Se necesita un sistema mínimo para registrar los préstamos y las devoluciones.

## Lo que se pide

| Ticket | Qué se pide | Cuándo está listo |
|---|---|---|
| **DES-1** | Registrar un préstamo: trabajador, fecha de devolución prevista y **una o más herramientas** (elegidas de una lista). | El préstamo se guarda como `prestado`. Si falta un dato, la fecha prevista ya pasó o alguna herramienta no está disponible, se rechaza completo con un mensaje claro que indica cuál es el problema. |
| **DES-2** | Listar los préstamos, con filtro por estado, y ver el detalle de uno. | Cada préstamo muestra un código legible (por ejemplo `PRE-0001`), el trabajador, las fechas y el estado, y se distingue cuáles están vencidos. El detalle muestra sus herramientas y cuáles faltan devolver. |
| **DES-3** | Registrar la devolución, **de todas las herramientas o solo de algunas**. | De cada herramienta se guardan la fecha de devolución y la condición (`buena` o `dañada`); si está dañada, se exige una observación y no se puede volver a prestar. El préstamo pasa a `devuelto` cuando ya no falta ninguna. Una herramienta ya devuelta no se puede devolver otra vez. |
| **DES-4** | Ver el historial de una herramienta. | Muestra quién la tuvo, desde cuándo, cuándo la devolvió y en qué condición, del más reciente al más antiguo. |

Las cuatro funciones se exponen como una **API REST en JSON** y se usan desde **una pantalla sencilla**. No se evalúa el diseño visual ni se pide inicio de sesión.

## Condiciones técnicas

- **Framework:** Laravel. Si prefiere otro, justifique la elección en el README.
- **Base de datos:** PostgreSQL, con **migraciones** y un **seeder** con al menos cinco herramientas.
- **Docker:** `docker compose up` debe levantar la aplicación y la base de datos. Si hace falta un paso previo, indíquelo en el README.
- **README:** cómo levantar el proyecto, qué endpoints tiene y las decisiones que tomó.

Si algún ticket queda incompleto, indique en el README qué falta y cómo lo resolvería.

## Uso de herramientas de IA

Puede usar herramientas de IA. Indique en el README cuáles usó, para qué partes y qué corrigió o descartó de lo que le propusieron.

## Entrega

1. Pulse **Use this template → Create a new repository** (no haga fork) y cree el repositorio en su cuenta de GitHub como **privado**, con el nombre `desafio-optimus-2-<nombre-apellido>`.
2. En **Settings → Collaborators**, invite al usuario **`devCcori`**.
3. Antes del plazo, responda el correo con el enlace del repositorio.
4. Coordinaremos una entrevista: levantará el proyecto, nos explicará su código y hará un cambio pequeño en vivo.

Ante cualquier duda sobre el enunciado, decida un supuesto razonable y anótelo en el README.
