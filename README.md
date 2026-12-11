# Interno Rayado

Web del campeonato interno: tablas, partidos de grupo, fase final y panel admin con PIN.

Web publicada: https://leanicola.github.io/interno-rayado/

## Archivos

- `index.html`: la web.
- `config.js`: la configuración del proyecto de Firebase.

## Base de datos

Los resultados se guardan en Firebase, en el proyecto **interno-rayado** (Firestore, plan gratuito Spark, ubicación São Paulo). Cualquiera puede leer los resultados y solo se puede escribir el documento del torneo.

## Uso

- El botón **Admin** pide el PIN para cargar resultados.
- Las tablas y los cruces de la fase final se actualizan solos, para todos los que tengan la web abierta.
- Antes del torneo, cargá los nombres de los equipos desde el panel admin.

## Seguridad

El PIN solo abre el panel. Como es una web estática, alguien que sepa programación podría escribir en la base de datos sin el PIN. Para un torneo interno alcanza; si hace falta más seguridad, se puede agregar inicio de sesión con Firebase Authentication.
