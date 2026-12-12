# INARI: The Seven Daughters — Traducción al español (neutro)

Traducción no oficial al español para **INARI: The Seven Daughters (Playtest)**. Cubre menús, opciones, tutorial, diálogos, objetos, informes y comentarios de los NPC (~1.030 textos).

> ⚠️ **Aviso importante:** la traducción se hizo con **ayuda de IA** (Claude). Se adaptó al contexto del juego en lugar de traducir palabra por palabra, pero **puede haber frases literales, poco naturales o con errores**, sobre todo en los diálogos. Es una versión inicial y **toda mejora es bienvenida**.

## Cómo instalar

Esta traducción **no incluye el plugin**: usa el que creó **CatCosYT (mmaaiill)** para su *Language Pack* de INARI (ru / pt / zh), que se basa en [BepInEx](https://github.com/BepInEx/BepInEx). Descarga su pack original desde su [guía en Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3851770939) (el enlace de descarga está ahí; también hay versiones en [ruso](https://steamcommunity.com/sharedfiles/filedetails/?id=3850837463) y [chino](https://steamcommunity.com/sharedfiles/filedetails/?id=3851772639); autor: [mmaaiill](https://steamcommunity.com/id/MMAAIILL)) y:

1. Instálalo extrayendo su contenido en la carpeta del juego (donde está `Inari.exe`), de modo que `BepInEx` y `winhttp.dll` queden junto al `.exe`.
2. Copia la carpeta **`Data`** de este repositorio dentro de `BepInEx/plugins/LocalizationRU/`, aceptando reemplazar `locales.json`.
3. Abre el juego y elige **Español** en el menú de idioma.

**Desinstalar:** borra la carpeta `BepInEx` y los archivos `winhttp.dll`, `doorstop_config.ini` y `.doorstop_version` de la carpeta del juego.

> Antes de instalar cualquier mod descargado de internet, revisa de dónde viene. Este repositorio solo contiene archivos de texto (`.json`).

## Cómo ayudar a mejorarla

- **Detectaste un error o una frase rara:** abre un [issue](../../issues) indicando dónde aparece y cómo debería decir.
- **Quieres corregirlo tú:** haz un **fork**, edita los `.json` de `Data/locales/es/` y abre un **pull request**. Cada archivo es `"id": "texto"`; cambia solo el texto.
- **Reglas básicas:**
  - No toques los IDs ni las etiquetas: `<shake>`, `<waitfor=0.3>`, `{impact ...}`, `{Key:...}`, `{0}`, `<color=...>`, etc. Deben quedar igual que en el original.
  - Revisa el [glosario](GLOSARIO.md) para mantener los términos consistentes.
  - Guarda los archivos en UTF-8.

Archivos: `UITable` (menús), `DialogueTable` (diálogos), `ItemTable` (objetos y documentos), `TutorialTable`, `ReportTable` (informes) y `BarkTable` (comentarios de NPC). `all_tables.json` contiene lo mismo junto; si editas una tabla, edita también ahí (o avisa en el PR).

## Créditos

- Plugin y estructura del pack: **CatCosYT (mmaaiill)**, basado en **BepInEx**.
- Traducción al español: realizada con IA (Claude) y revisada por la comunidad.
- Juego: INARI: The Seven Daughters, de sus respectivos creadores. Proyecto de fans, sin relación oficial.

Licencia de la traducción: [CC BY-NC 4.0](LICENSE).
