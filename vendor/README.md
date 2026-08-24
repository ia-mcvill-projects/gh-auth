# vendor

Librerías guardadas dentro del repositorio, a propósito.

## `supabase.js`

| | |
|---|---|
| Paquete | `@supabase/supabase-js` |
| Versión | **2.112.4** |
| Archivo original | `dist/umd/supabase.js` |
| Tamaño | 212 426 bytes |
| SHA-256 | `f8ce7fab799af1916019cbd0b485b39bb80dbdbc6dc062909a751c9e5198e04c` |

Para comprobar que este archivo no fue alterado:

```
sha256sum supabase.js
```

Para volver a descargarlo tal cual:

```
curl -sL -o supabase.js https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.112.4/dist/umd/supabase.js
```

## Por qué guardada y no traída de un CDN

Estas páginas manejan autenticación. Traer el código desde un tercero significa
confiar en que ese tercero sirva el archivo correcto **cada vez que alguien abre la
página**, no solo el día que se escribió. Guardarlo aquí cambia esa confianza por
algo comprobable: un archivo con un hash conocido, versionado, que cambia solo
cuando alguien lo cambia a propósito y queda en el historial.

De paso, la página sigue funcionando si el CDN falla, cambia de ruta o queda
bloqueado por la red de la planta.

⚠️ El alias `@2` **no** sirve para esto: al fijar la versión exacta se obtuvo un
archivo distinto del que devolvía el alias. Un alias que se mueve es justo lo que
no queremos debajo de una pantalla de login.

## Al actualizar

1. Descargar la versión nueva con la URL de arriba, cambiando el número.
2. Confirmar que la API que usan las páginas sigue existiendo en el archivo:
   `grep -c approveAuthorization supabase.js` — comprobar en el archivo, no en el
   número de versión.
3. Actualizar versión, tamaño y hash en esta tabla.
