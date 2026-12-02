# Changelog · Registro de cambios

All notable changes to Dados are documented here, in English and Spanish.
Todos los cambios importantes de Dados están documentados aquí, en inglés y español.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

---

## 3.0.0 — 2026-12-02

### English

#### Added

- Complete visual redesign with a dark burgundy and gold poker-table theme.
- Responsive layouts for phones, tablets, foldables and landscape screens, with a maximum content width and safe-area support.
- New main menu with hero artwork, quick actions, version footer and a “How to play” dialog.
- New Bento-style home with modular cards, direct access to Top 15 and players, and a gear shortcut for themes.
- Four themes (Noche de póker, Sala clara, Mesa verde and Aurora), selectable from the gear and saved on the device.
- Clearer in-app and README explanation of the 3-roll rules: keeping dice, choosing a face before the third roll and doubling on five of a kind.
- Added the Ace wildcard rule: an Ace can count as another face only when at least one pure die of that face is present.
- New game setup with Material dropdowns, numbered seats, inline validation and preserved selections when managing players.
- New in-game screen with one card per player, category icons, multipliers and live totals, plus a fixed finish button.
- New results screen with a winner card, medal ranking and “new personal best” badges.
- New Top 15 screen with a visual podium and a medal list.
- New player manager with avatars, best scores, add/edit/delete dialogs and empty states.
- Adaptive launcher icon and a new vector icon set.
- Unit tests for the scoring engine.
- Bilingual README, freeware license, releases section and download counter.

#### Changed

- Distribution: the source code is now private; the public repository only distributes the APK and documentation under a freeware licence.
- Navigation and state handling: edge-to-edge layout, keyboard insets, safe back behavior and better process-death recovery.
- Replaced the AI-generated splash video with a branded splash: king artwork and an animated loading bar. Removed the 4.4 MB video, making the APK much smaller.
- Version bumped to 3.0.0 (versionCode 30).
- The release APK is signed with a new key. If you have 2.9 or older installed, uninstall it before installing 3.0.0.

#### Fixed

- Personal record detection now compares the score against the player's own best score. Previously it compared against every Top 15 entry and could show false records.
- Scores are saved to the same store used by the Top 15; the unused `top15` preference was removed.
- Empty or duplicated player selections can no longer start a game incorrectly.
- The player list refreshes correctly after adding, editing or deleting a player.
- Entered points are kept when Android recreates the activity (dark mode changes, process death, etc.).

#### Performance

- Enabled R8 code shrinking and resource shrinking for release builds.
- Removed unused Compose/Kotlin dependencies and template files.
- Updated to Java 17, AndroidX and Material 3 libraries.
- The APK is now about 2.3 MB (down from 11.8 MB in 2.9), thanks to removing the video and unused libraries.
- Faster cold start.

### Español

#### Añadido

- Rediseño visual completo con un tema de mesa de póker en burdeos oscuro y oro.
- Diseños adaptables para móviles, tablets, plegables y pantallas apaisadas, con ancho máximo de contenido y soporte de áreas seguras.
- Nuevo menú principal con ilustración principal, accesos rápidos, versión al pie y diálogo «Cómo se juega».
- Nuevo inicio estilo Bento con tarjetas modulares, acceso directo al Top 15 y a los jugadores, y engranaje para los temas.
- Cuatro temas (Noche de póker, Sala clara, Mesa verde y Aurora), seleccionables desde el engranaje y guardados en el dispositivo.
- Explicación más clara en la app y en el README de las reglas de las 3 tiradas: guardar dados, elegir cara antes de la tercera tirada y doblar con cinco iguales.
- Añadida la regla del As comodín: un As puede contar como otra cara solo si hay al menos un dado puro de esa cara.
- Nueva configuración de partida con desplegables Material, asientos numerados, validación en línea y selecciones conservadas al gestionar jugadores.
- Nueva pantalla de juego con una tarjeta por jugador, iconos de cada cara, multiplicadores y totales en vivo, además de un botón fijo para terminar.
- Nueva pantalla de resultados con tarjeta del ganador, ranking con medallas y distintivos de «nuevo récord personal».
- Nuevo Top 15 con podio visual y lista con medallas.
- Nuevo gestor de jugadores con avatares, mejores puntuaciones, diálogos para añadir/editar/eliminar y estados vacíos.
- Icono de lanzador adaptativo y nuevo conjunto de iconos vectoriales.
- Pruebas unitarias para el motor de puntuación.
- README bilingüe, licencia freeware, sección de releases y contador de descargas.

#### Cambiado

- Distribución: el código fuente ahora es privado; el repositorio público solo distribuye el APK y la documentación bajo una licencia freeware.
- Navegación y estado: diseño edge-to-edge, insets del teclado, comportamiento seguro del botón Atrás y mejor recuperación tras la muerte del proceso.
- Sustituido el vídeo de inicio generado con IA por un splash de marca: el rey y una barra de carga animada. Eliminado el vídeo de 4,4 MB, lo que reduce mucho el tamaño del APK.
- Versión actualizada a 3.0.0 (versionCode 30).
- El APK de release se firma con una clave nueva. Si tienes instalada la 2.9 o anterior, desinstálala antes de instalar la 3.0.0.

#### Corregido

- La detección de récords personales ahora compara la puntuación con la mejor marca del propio jugador. Antes se comparaba con cualquier entrada del Top 15 y podían aparecer récords falsos.
- Las puntuaciones se guardan en el mismo almacén que usa el Top 15; se eliminó la preferencia `top15` que no se utilizaba.
- Las selecciones vacías o duplicadas de jugadores ya no pueden iniciar una partida incorrectamente.
- La lista de jugadores se actualiza correctamente al añadir, editar o eliminar un jugador.
- Los puntos introducidos se conservan cuando Android recrea la actividad (cambios de modo oscuro, muerte del proceso, etc.).

#### Rendimiento

- Activados el minificado de código R8 y la reducción de recursos en las builds de release.
- Eliminadas dependencias y archivos de plantilla de Compose/Kotlin que no se usaban.
- Actualizado a Java 17 y a las librerías AndroidX y Material 3.
- El APK ahora ocupa unos 2,3 MB (frente a los 11,8 MB de la 2.9), gracias a eliminar el vídeo y las librerías que no se usaban.
- Arranque en frío más rápido.

---

## 2.9 — 2025-01-06

### English

#### Fixed

- Fixed a bug where editing, adding or deleting a player reset the scores shown in the Top 15 and in the player list.

### Español

#### Corregido

- Bug corregido: al editar, agregar o borrar a un usuario se reiniciaban las puntuaciones del Top 15 y de la lista de jugadores.

---

## 2.8 — 2025-01

### English

#### Added

- The back button is blocked during a game; the game must be finished to exit.

#### Fixed

- Fixed the player list not refreshing in the selection spinner after creating a new player and going back.

### Español

#### Añadido

- No se puede ir hacia atrás por error durante el juego; para salir hay que terminar la partida primero.

#### Corregido

- Bug corregido: al crear un nuevo jugador y volver atrás, no se actualizaba la lista de jugadores en el spinner de selección.

---

## 2.7 — 2025-01

### English

#### Added

- AI-generated splash video at startup.
- Player list to register unique players and keep their best scores.
- Ability to edit a player's name or remove them from the list.
- Self-updating Top 15 with the 15 best scores.
- Counter-clockwise turn order: the first game sets the roll order; when replaying with the same players, the winner of the previous round starts the next one.
- Updated buttons for a better appearance.

#### Fixed

- Fixed points entered during a game being lost when toggling dark mode.
- Fixed the player selection list not refreshing after adding or removing a player and going back.
- Fixed a game starting with fewer players than selected; all player slots must now be filled.
- Fixed the same player being selectable twice in one game.
- Fixed starting an empty game with no players.

#### Performance

- The app responds faster.

### Español

#### Añadido

- Vídeo de inicio generado con IA.
- Lista de jugadores para agregarlos de forma única y registrar récords de puntos.
- Se puede editar el nombre de un jugador o borrarlo de la lista.
- Top 15 autoactualizable con las 15 mejores puntuaciones.
- Orden de juego en sentido contrario a las agujas del reloj: en la primera partida se establece un orden de tiradas. Cuando un jugador resulta ganador y se pulsa «Volver a jugar» para seguir con los mismos jugadores, se respeta el turno de todos pero esta vez empieza el jugador que ganó la ronda anterior.
- Botones actualizados para darles una mejor apariencia.

#### Corregido

- Bug corregido: se borraban los puntos introducidos durante la partida si se activaba o desactivaba el modo noche en el móvil.
- Bug corregido: si volvías atrás después de agregar o eliminar un jugador, la lista para elegir jugadores no se actualizaba.
- Bug corregido: si elegías, por ejemplo, 3 jugadores y solo asignabas 2, la partida empezaba con 2 jugadores. Ahora sale un error indicando que deben llenarse todos los cupos de jugadores.
- Bug corregido: se podía elegir dos veces al mismo jugador en la misma partida.
- Bug corregido: te permitía empezar una partida «en blanco» si no se elegían jugadores.

#### Rendimiento

- Ahora la app responde más rápido.

---

[Back to README](README.md) · [Volver al README](README.md)
