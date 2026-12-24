# INARI: The Seven Daughters — Traducción al español (neutro)

Traducción no oficial al español para **INARI: The Seven Daughters (Playtest)**. Cubre menús, opciones, tutorial, diálogos, objetos, informes y comentarios de los NPC (~1.030 textos).

Guía en Steam: [Traducción al Español (neutro) — INARI Playtest](https://steamcommunity.com/sharedfiles/filedetails/?id=3854690553)

> ⚠️ **Aviso importante:** la traducción se hizo con **ayuda de IA** (Claude). Se adaptó al contexto del juego en lugar de traducir palabra por palabra, pero **puede haber frases literales, poco naturales o con errores**, sobre todo en los diálogos. Es una versión inicial y **toda mejora es bienvenida**.

## Cómo instalar (3 pasos)

1. Descarga `INARI-Espanol-v0.1.2.zip` desde [**Releases**](../../releases/latest). Ya trae todo lo necesario.
2. Extrae el contenido en la carpeta del juego (donde está `Inari.exe`).
3. Abre el juego y elige **Español** en el menú de idioma.

**Steam Deck / Linux (Proton):** agrega en las opciones de lanzamiento: `WINEDLLOVERRIDES="winhttp=n,b" %command%`

**Desinstalar:** cambia el idioma en el menú del juego, o borra la carpeta `BepInEx` y los archivos `winhttp.dll`, `doorstop_config.ini` y `.doorstop_version` de la carpeta del juego.

### Nota sobre el ZIP

Incluye el *Language Pack v0.2.6-Alpha* de **CatCosYT (mmaaiill)** (plugin, BepInEx y sus idiomas ru/pt/zh), con esta traducción en su última versión. El plugin tiene licencia **MIT** (va incluida como `LICENSE-LanguagePack.txt`) y el autor está de acuerdo con que se incluya aquí. Todo el crédito técnico es suyo.

Se revisó antes de incluirlo (sin descompilarlo por completo): lee los JSON de idiomas y cambia textos y fuentes dentro del juego. Desde la v0.2.4 además **busca actualizaciones**: al abrir el juego consulta un archivo del autor en GitHub y, si hay versión nueva, muestra un aviso con un botón que abre la página de descarga. No descarga ni instala nada por sí solo. Si no lo quieres, pon `CheckForUpdates = false` en `BepInEx/config/com.localization.ru.cfg`.

El pack oficial de mmaaiill también trae este español: puedes bajarlo directo de su [GitHub](https://github.com/CatCosYT/Language-Pack-RU-PT-ZH-CN---INARI-The-Seven-Daughters/releases/latest) o de su [guía en Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3851770939). Si aquí hay correcciones más nuevas que aún no están en su pack, copia la carpeta **`Data`** de este repositorio dentro de `BepInEx/plugins/LocalizationRU/`, aceptando reemplazar los archivos.

## Cómo ayudar a mejorarla

- **Detectaste un error o una frase rara:** abre un [issue](../../issues) indicando dónde aparece y cómo debería decir.
- **Quieres corregirlo tú:** haz un **fork**, edita los `.json` de `Data/locales/es/` y abre un **pull request**. Cada archivo es `"id": "texto"`; cambia solo el texto.
- **Reglas básicas:**
  - No toques los IDs ni las etiquetas: `<shake>`, `<waitfor=0.3>`, `{impact ...}`, `{Key:...}`, `{0}`, `<color=...>`, etc. Deben quedar igual que en el original.
  - Revisa el [glosario](GLOSARIO.md) para mantener los términos consistentes.
  - Guarda los archivos en UTF-8.

Archivos: `UITable` (menús), `DialogueTable` (diálogos), `ItemTable` (objetos y documentos), `TutorialTable`, `ReportTable` (informes) y `BarkTable` (comentarios de NPC). `all_tables.json` contiene lo mismo junto; si editas una tabla, edita también ahí (o avisa en el PR).

## Créditos

- Plugin y estructura del pack: **CatCosYT (mmaaiill)**, basado en **BepInEx** (LGPL-2.1), con Harmony, MonoMod y Mono.Cecil (MIT) y Unity Doorstop, cada uno con su propia licencia.
- Traducción al español: **Senm1t**, hecha con ayuda de IA (Claude). Abierta a correcciones de la comunidad.
- Juego: INARI: The Seven Daughters, de sus respectivos creadores. Proyecto de fans, sin relación oficial.

Licencia de la traducción: [CC BY-NC 4.0](LICENSE).
