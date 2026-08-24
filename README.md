# gh-auth

Pantallas de autorización para el conector interno de McVILL. Se publican con GitHub Pages en
`https://ia-mcvill-projects.github.io/gh-auth/`.

## Por qué este repositorio existe, y por qué es público

Estas páginas tienen que estar en un host que sepa servir `text/html`. La plataforma donde vive el
servidor **reescribe cualquier respuesta a `text/plain`** — se comprobó por las tres vías posibles —
así que las pantallas no pueden vivir ahí.

Y es público a propósito. La página publicada es visible para cualquiera de todos modos: se lee su
código fuente desde el navegador. Hacer privado el repositorio escondería el historial, no el
comportamiento. Sería seguridad por oscuridad, y aquí no hay nada que esconder.

## Qué NO hay en este repositorio

Cuatro reglas, y no son sugerencias:

1. **Ninguna credencial secreta.** Solo identificadores y llaves diseñadas para ser públicas.
2. **Ninguna regla de negocio.** Nada de lo que se valide aquí cuenta. Ver abajo.
3. **Ningún nombre de tabla ni de aplicación.** Los nombres de tabla se pueden confirmar adivinando,
   así que no se regala la lista.
4. **Ningún dato de nadie.** Estas páginas no guardan nada.

## La regla que gobierna todo el diseño

**Cualquier comprobación hecha en el navegador se puede saltar.** Alguien con una sesión válida puede
llamar directamente a la API desde la consola del navegador y evitarse estas pantallas por completo.

Por eso aquí no vive ninguna decisión. Estas páginas **recogen** y **muestran**; el servidor
**verifica** y **autoriza**, en cada operación y no una sola vez. Si alguien se salta estas
pantallas, obtiene un permiso que no le sirve para nada.

Tratar este repositorio como si fuera una barrera de seguridad sería el error más fácil de cometer
con él.

## Estructura

| Archivo | Qué es |
|---|---|
| `index.html` | Página de entrada. Existe para que la raíz no sea un 404 |
| `consent.html` | La pantalla de autorización. Es la que abre el servidor de identidad |
| `vendor/supabase.js` | La librería de Supabase, versión fijada. Ver `vendor/README.md` |
| `.nojekyll` | Apaga el procesamiento de Jekyll: los archivos se sirven tal cual |

## Mantenimiento

Ajustes recomendados en la configuración del repositorio: **escaneo de secretos** y **protección de
subida** activados. Son gratuitos en repositorios públicos y atajan el único riesgo real que tiene
un repo así — que alguien pegue una credencial por descuido mientras depura.
