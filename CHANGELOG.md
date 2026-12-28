# Changelog

## 2.4.2 — 2026-12-28

- **Los permisos de la mesa ya no se pueden saltar.** Las acciones del HUD quedan a nombre de quien las hace de verdad y solo se puede actuar sobre lo que el Guardián ha revelado.

## 2.4.1 — 2026-12-19
- **Aritmética de relojes unificada:** aire inicial de P-2 fijado en `0,45 kg` en [02b-sistemas.md](docs/texto/02b-sistemas.md), [08b-herramientas.md](docs/texto/08b-herramientas.md) y `tools/relojes.py` (`0,45 / 0,09 = 5,0 h → 14:36` exactos); separada la fila `17:05` (cartucho en R-3 en referencia) de `17:06` (`H-4 en 4: sumidero` sin intervención).
- **Guía de recorte (1 sesión de 3–4 h):** añadida en `00-presentacion.md` comprimiendo el Acto II y manteniendo C-7, P-2/R-3/V-12 y el orden de salida.
- **Formato y usabilidad:** corregida la doble negrita rota en `05-acto-3.md` (`V-12`) y aclaradas las 8 casillas de `LIMEN-6 (Androide, batería)` en la Hoja de la cuadrilla.
- Reconstruidos ambos PDF editoriales, los compendios de Foundry y `dist/mr-nadir.zip`.

## 2.4.0 — 2026-10-18
- Revisión editorial de los capítulos, las 25 lecturas de escena y el guion.
- PDF de revista: títulos unidos al contenido, nuevo flujo de columnas, figuras únicas y atlas único.
- Reglamento identificado como Mothership 1.2; se conservan las cifras y reglas del escenario.
- Actualización de diarios y biografías originales en partidas existentes, sin reimportar la aventura. Conserva textos personalizados y guarda una copia del texto sustituido en cada documento.
- Publicación de los dos PDF completos junto al módulo. El manifiesto mantiene su dirección de actualización y el ZIP queda vinculado a esta versión.

## 2.3.0 — 2026-10-18
- **Instalación automática:** al activar el módulo en un mundo vacío, el Guardián importa la aventura solo (una vez), activa la escena del Frente B-4 y deja Mothership en su 1.ª edición. En un mundo con contenido no toca nada.
- **Tutorial guiado** con los tours de Foundry: «Cómo dirigir» (17 pasos: guía, escenas, barra, Panel, ojo, consola, visor, alarma, documentos) y «Tu visor y tu traje» (9 pasos para jugadores). Se ofrecen la primera vez y se repiten desde Configuración → MR- Nádir o Configuración → Tours.
- Configuración → **MR- Nádir**: tutoriales, guía de las herramientas e importar la aventura.

## 2.2.1 — 2026-10-18
- La alarma roja es algo más visible (sigue siendo difusa, baja y sin tapar nada).
- README rehecho con capturas: visor de casco y alarma, barra y Panel del Guardián, Consola de la cuadrilla y plano del Sector C-7 con los nombres de sala tachados.
- `tools/maps.py`: el plano admite una versión «redactada» para publicar sin spoilers.

## 2.2.0 — 2026-10-18
- **Barra del Guardián** compacta, siempre arriba en el centro: hora y botones para moverla, relojes de la escena activa en casillas (los que estén en alerta salen siempre, en rojo), acciones rápidas de cada estancia, efectos, alarma, Panel, Consola y ayuda.
- **Visor de casco** para los jugadores: proyección en neón arriba en el centro con la hora, su traje y los relojes que han descubierto; cada jugador lo enciende o apaga con su botón.
- **Alarma**: el Guardián enciende, jugador por jugador, un marco rojo difuso y parpadeante que no tapa nada.
- **PNJ jugables**: 26 fichas (12 nuevas: presos de R-3 y personal de apoyo) con habilidades, habilidades especiales, ataques y una tabla «Si… / Entonces» de reacciones, qué quieren, qué temen, cómo pelean y cuándo se rinden.
- **Pregenerados equipados**: armas con daño, alcance y cargador; traje de faena equipado (PA 3); equipo con descripción; respuesta al trauma en su campo de la ficha.
- **Iconos** para objetos, equipo, armas y habilidades: los del sistema Mothership y 13 nuevos en el mismo estilo.
- **Guía «★ Cómo usar las herramientas»** con todas las funciones del módulo.

## 2.1.0 — 2026-10-18
- **Edición revisada de la aventura:** relojes con cifras reales (R-3 en kg, P-2 con aire y batería, H-4 con la bomba parada, sello de R-3), cronología de referencia comprobada con simulador en la que viven las quince personas, documentos nuevos (D12-A, D12-B por tramos, D14 por variantes, D15) y fichas ajustadas al *Player's Survival Guide* y a la edición española.
- **Modo de dirección rápida:** cada reloj es una fila de casillas; el Guardián solo mueve la hora. En el libro, con hojas imprimibles de casillas y de la cuadrilla.
- **HUD de la cuadrilla** (botón «Cuadrilla» en los controles de token): cada jugador lleva su traje (umbilical, mochila de 12 h, esfuerzo, recambios), la cuadrilla lleva la carga y la batería del rover y anota lo que hace («Cartucho → R-3», «Bomba al rover», «V-12 cerrada»). El Guardián lo recibe en el chat con un botón «Anular».
- **Revelación progresiva:** los jugadores solo ven un reloj cuando sus personajes tienen de dónde sacarlo (documentos D05, D06, D07, D14 o las escenas de Control, refugio y estación); el Guardián puede mostrar u ocultar cada uno.
- **Panel de emergencia** con vista de casillas, «Si nadie hace nada» (próximas consecuencias con hora) y avisos por susurro con la consecuencia ya redactada cada vez que un reloj cruza una marca.
- Guion de dirección y lecturas de escena reescritos con las reglas nuevas; botones de documento por tramo o variante; objetos nuevos para la carga del rover; traje de faena con PA 3.

## 2.0.0 — 2026-10-17
- 25 escenas de imagen (una por estancia, sin personajes), sin cuadrícula ni niebla, con lectura enlazada, música y ambiente que arrancan al activarlas.
- Mapas rehechos como pantalla de fósforo verde con barrido de radar y ecos al mover tokens; muros, puertas, niebla, luces por sala, zonas más oscuras y visión con linterna en los trajes.
- Regiones: aviso al Guardián (con botón para mostrar la escena) al entrar en cada sala; teletransportes entre Superficie, Frente B-4 y Sector C-7.
- Barra del Guardián en cada escena: volver al mapa con todos, leer la descripción y efectos manuales.
- Banda sonora original sintetizada: 10 pistas y 25 efectos.
- Lecturas ricas de cada estancia (2.ª persona del plural, presente) y Guion de dirección con botones para escenas, mapas, efectos, música, documentos, PNJ y objetos.
- PNJ y pregenerados completos (texto íntegro, armas, traje, visión y barras); 14 objetos para arrastrar.
- Marca MR en portada, contraportada y pie del PDF, y discreta en imágenes, tokens y mapas.

## 1.0.0 — 2026-10-17
- Primera versión: aventura completa «Nádir: Sangre bajo el hielo» para Mothership 1e.
- Guía del Guardián en 25 diarios (una página por localización de C-7), 14 documentos para jugadores, PNJ, costreros y 5 pregenerados con tokens de cuerpo entero.
- Escenas del Sector C-7 (muros, puertas y chinchetas), Frente B-4 y rutas de superficie; tablas y macros.
- Panel de emergencia del Guardián con los relojes del escenario.
- PDF de revista científica en A4.
