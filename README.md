# INARI: The Seven Daughters — Traducción al español (neutro)

Traducción no oficial al español para **INARI: The Seven Daughters (Playtest)**. Cubre menús, opciones, tutorial, diálogos, objetos, informes y comentarios de los NPC (~1.030 textos).

> ⚠️ **Aviso importante:** la traducción se hizo con **ayuda de IA** (Claude). Se adaptó al contexto del juego en lugar de traducir palabra por palabra, pero **puede haber frases literales, poco naturales o con errores**, sobre todo en los diálogos. Es una versión inicial y **toda mejora es bienvenida**.

## Cómo instalar (la forma fácil)

1. Ve a [**Releases**](../../releases/latest) y descarga `INARI-Espanol-v0.1.0.zip`.
2. Extrae todo su contenido en la carpeta del juego (donde está `Inari.exe`), de modo que `BepInEx` y `winhttp.dll` queden junto al `.exe`.
3. Abre el juego y elige **Español** en el menú de idioma.

El ZIP ya incluye el plugin, BepInEx y esta traducción, así que no hace falta descargar nada más desde otros sitios. Su SHA-256 está en la página del Release, por si quieres verificarlo.

**Steam Deck / Linux (Proton):** agrega en las opciones de lanzamiento de Steam: `WINEDLLOVERRIDES="winhttp=n,b" %command%`

**Desinstalar:** cambia el idioma en el menú del juego, o borra la carpeta `BepInEx` y los archivos `winhttp.dll`, `doorstop_config.ini` y `.doorstop_version` de la carpeta del juego.

### Instalación manual (si ya tienes el pack de CatCosYT)

Si ya instalaste su pack ([guía en Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3851770939), autor: [mmaaiill](https://steamcommunity.com/id/MMAAIILL)), basta con copiar la carpeta **`Data`** de este repositorio dentro de `BepInEx/plugins/LocalizationRU/`, aceptando reemplazar `locales.json`.

### Sobre lo que incluye el ZIP

El ZIP contiene el *Language Pack v0.2.3-Alpha* de **CatCosYT (mmaaiill)** sin modificar (plugin `LocalizationRU.dll`, BepInEx y sus idiomas ru/pt/zh), más los archivos de esta traducción. Lo revisé: el plugin no usa funciones de red ni ejecuta procesos, solo lee los JSON de idiomas y cambia textos y fuentes dentro del juego. Aun así, **no es mío ni tengo licencia del autor para redistribuirlo**: si mmaaiill pide retirarlo, se quitará del Release y quedará solo la instalación manual. Todos los créditos del plugin son suyos.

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
- Traducción al español: realizada con IA (Claude) y revisada por la comunidad.
- Juego: INARI: The Seven Daughters, de sus respectivos creadores. Proyecto de fans, sin relación oficial.

Licencia de la traducción: [CC BY-NC 4.0](LICENSE).
