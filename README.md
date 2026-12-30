# Desafío 2 · Programador Junior · Optimus Equipment

Gracias por postular al puesto de **Programador Junior**.

Este desafío es corto y nos sirve de referencia: queremos ver cómo trabaja con los fundamentos, no un sistema grande ni terminado al detalle. Avance en el orden de los tickets; es preferible poco y bien hecho.

**Plazo: desde que reciba el correo hasta el jueves 31 de diciembre de 2026 a las 9:00 a. m. (hora de Lima).** Lo que se suba después no se considera.

## Contexto

El almacén presta herramientas (taladros, amoladoras, llaves de torque) a los trabajadores y lo anota en un cuaderno. Las herramientas se pierden y nadie sabe quién las tiene. Se necesita un sistema mínimo para registrar los préstamos y las devoluciones.

## Lo que se pide

| Ticket | Qué se pide | Cuándo está listo |
|---|---|---|
| **DES-1** | Registrar un préstamo: herramienta (elegida de una lista), trabajador y fecha de devolución prevista. | El préstamo se guarda como `prestado`. Si falta un dato, la fecha prevista ya pasó o la herramienta ya está prestada, se rechaza con un mensaje claro. |
| **DES-2** | Listar los préstamos, con filtro por estado. | Cada préstamo muestra un código legible (por ejemplo `PRE-0001`), la herramienta, el trabajador, las fechas y el estado. |
| **DES-3** | Registrar la devolución de una herramienta. | El préstamo pasa a `devuelto` y se guarda la fecha de devolución. La herramienta se puede volver a prestar. Un préstamo ya devuelto no se puede devolver otra vez. |

Las tres funciones se exponen como una **API REST en JSON** y se usan desde **una pantalla sencilla**. No se evalúa el diseño visual ni se pide inicio de sesión.

## Condiciones técnicas

- **Framework:** Laravel. Si prefiere otro, justifique la elección en el README.
- **Base de datos:** PostgreSQL, con **migraciones** y un **seeder** con tres herramientas.
- **Docker:** `docker compose up` debe levantar la aplicación y la base de datos. Si hace falta un paso previo, indíquelo en el README.
- **README:** cómo levantar el proyecto, qué endpoints tiene y las decisiones que tomó.

Si no llega a terminar todo, entregue lo que funcione y anote en el README qué faltó y cómo lo haría.

## Uso de herramientas de IA

Puede usar herramientas de IA. Indique en el README cuáles usó, para qué partes y qué corrigió o descartó de lo que le propusieron.

## Entrega

1. Pulse **Use this template → Create a new repository** (no haga fork) y cree el repositorio en su cuenta de GitHub como **privado**, con el nombre `desafio-optimus-2-<nombre-apellido>`.
2. En **Settings → Collaborators**, invite al usuario **`devCcori`**.
3. Antes del plazo, responda el correo con el enlace del repositorio.
4. Coordinaremos una entrevista: levantará el proyecto, nos explicará su código y hará un cambio pequeño en vivo.

Ante cualquier duda sobre el enunciado, decida un supuesto razonable y anótelo en el README.

¡Suerte!
