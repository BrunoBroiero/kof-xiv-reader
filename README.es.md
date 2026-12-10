# KOF XIV Reader

[English](README.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) ·
[Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) ·
[한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

Un mod de lector de pantalla para **THE KING OF FIGHTERS XIV** (Steam, PC). Lee los menús,
la historia, las listas de comandos, las pruebas y el texto en pantalla con el lector de
pantalla que ya usas (NVDA, JAWS, ...), en el idioma en que está el juego.

Autor: Bruno Broiero, con ayuda de Claude.

## Qué hace

- **Menús y opciones**: la pantalla en la que estás, la entrada seleccionada y su
  descripción, cada ajuste y su valor.
- **Controles**: qué dispositivo usa cada jugador y a qué está asignada cada acción, tanto
  teclas del teclado como botones del mando.
- **Modo historia**: cada línea de diálogo y cada final.
- **Listas de comandos**: cómo se ejecuta cada movimiento, en cinco notaciones (F10 cambia
  entre ellas).
- **Pruebas y tutorial**: el combo que se pide, paso a paso, y el texto de cada lección.
- **Selección de personaje, datos del jugador, galería, menús en línea y repeticiones.**
- **Descripciones**: con el cursor sobre un personaje o un escenario, F2, F3 o el stick derecho dicen cómo se ve.
- **La pelea, a pedido**: vida, barras de poder y el tiempo en Tiempo de ataque (ver las
  teclas).
- **Avisos, confirmaciones y mensajes del sistema**, donde aparezcan.

## Descarga

La última versión está en [Releases](../../releases): un zip con los tres archivos de abajo
y este README en todos los idiomas del juego.

## Instalación

Se necesita la versión de Steam para PC de KOF XIV, Windows x64 y un lector de pantalla en
marcha.

**Solo se admiten copias oficiales.** El mod está hecho para la versión oficial actual del juego. En una copia crackeada, modificada o desactualizada puede funcionar mal, y los problemas que solo ocurran ahí no se van a corregir.

Copia los tres archivos del zip a la carpeta del juego, junto a `kofxiv.exe`:

```
winmm.dll
prism.dll
tolk.dll
```

Inicia el juego. El mod dice "KOF XIV Reader" en cuanto está funcionando. No se modifica ni
se renombra ningún archivo del juego.

Para desinstalar, borra esos tres archivos, y la carpeta `docs` si está.

## Teclas

Fuera de una pelea:

| Tecla | Qué hace |
|-------|----------|
| F1, o stick derecho a la izquierda o a la derecha | Lee todo lo que la pantalla tiene para leer |
| F2, o stick derecho arriba | Elemento anterior |
| F3, o stick derecho abajo | Elemento siguiente |
| Arriba / Abajo | Lo mismo que F2 y F3, en las pantallas donde las flechas no mueven nada: listas de comandos, tablas, créditos |
| F10, o clic del stick derecho | Cambia cómo se dicen los comandos, entre cinco notaciones |

En una pelea, las mismas teclas leen la vida y las barras de poder (POWER) del juego:

| Tecla | Qué hace |
|-------|----------|
| F1, o clic del stick derecho | Los dos jugadores: vida y poder. En Tiempo de ataque, el tiempo transcurrido |
| F2, o stick derecho a la izquierda | Vida del jugador 1 |
| F3, o stick derecho arriba | Poder del jugador 1 |
| F4, o stick derecho a la derecha | Vida del jugador 2 |
| F5, o stick derecho abajo | Poder del jugador 2 |
| F10 | Cambia la notación de los comandos |

En una prueba y en el tutorial las teclas siguen leyendo el combo y la lección, no la vida:
ver la sección siguiente.

Siempre:

| Tecla | Qué hace |
|-------|----------|
| F11, o los dos clics de stick a la vez | Apaga el lector y lo vuelve a encender. Cada partida empieza con el lector encendido |
| F7 | Deja de hablar |
| F8 | Dice qué lector de pantalla encontró el mod |
| F9 | Marca este momento en el log, en silencio: "el problema está aquí" |

## Qué leen F1, F2, F3 y el stick derecho

Muchas pantallas muestran más de lo que hay bajo el cursor: una lista de comandos, la tabla
de un resultado, los créditos, el combo de una prueba. El mod no lee todo eso al llegar,
porque sería larguísimo. Lo guarda y lo entrega con estas teclas: F3 avanza un elemento, F2
vuelve al anterior y F1 lo dice todo de una vez. Al llegar al final, F3 no dice nada: así se
sabe que no hay más. En el mando, el stick derecho hace lo mismo: abajo es F3, arriba es F2,
izquierda o derecha es F1.

Qué es un elemento depende de la pantalla:

- **Lista de comandos** (desde el menú de pausa): cada movimiento con su entrada. También
  sirven Arriba y Abajo. Izquierda y Derecha cambian de página, como en el juego. F10
  cambia la notación y repite el movimiento en la nueva.
- **Prueba**: cada paso del combo. Al empezar, el combo se dice entero. Durante la pelea,
  las teclas y el stick siguen con el combo en vez de la vida: F3 o stick abajo el paso
  siguiente, F2 o stick arriba el anterior, F1 o stick a un lado el combo entero, y el clic
  cambia la notación. Las flechas mueven al luchador, no al lector. Si abres la lista de
  comandos desde la pausa, las teclas leen la lista; al cerrarla vuelven al combo.
- **Tutorial**: cada frase de la lección. Las teclas y el stick funcionan igual que en una
  prueba.
- **Resultado**, al terminar una pelea: la frase del ganador se dice sola, y es también
  la primera fila de lo guardado, así que las teclas la repiten. Después vienen las
  bonificaciones y los puntos, una fila por elemento.
- **Créditos**: demasiado largos para leerlos a la velocidad de la pantalla. F3 y F2 los
  recorren por páginas.
- **Datos jugador**: el registro del personaje y los rangos, una fila por elemento. El
  perfil se lee solo con F1 a F3, porque ahí las flechas mueven el menú.
- **Selección de orden**: F1 repite contra quién es la pelea.
- **Avisos**: F1 dice el mensaje, su detalle si lo tiene y la opción seleccionada. F2, el
  mensaje y la opción. F3, solo el detalle.

## Las cinco formas de decir un comando

En el juego un comando es una fila de dibujos: flechas, botones, un más. El mod convierte
esa fila en palabras, y como cada jugador llega desde un lugar distinto (el salón de
arcade, los foros, o ninguno), ofrece cinco formas de escuchar lo mismo. Se cambia con F10
o con un clic del stick derecho, y la que elijas queda guardada para la próxima.

Un mismo comando, un cuarto de círculo adelante y golpe fuerte, en las cinco:

| Notación | Cómo suena |
|---|---|
| Normal | abajo, diagonal abajo adelante, adelante más Golpe fuerte |
| Arcade | cuarto de círculo adelante, Golpe fuerte |
| Arcade simplificado | QCF, C |
| FGC | 2 3 6, Golpe fuerte |
| FGC simplificado | 2 3 6, C |

- **Normal** nombra cada flecha y no da nada por sabido. Es la más larga de escuchar y la
  primera que conviene usar: a una diagonal la llama diagonal, así que nunca se confunde
  una entrada con dos.
- **Arcade** nombra la figura que dibuja la mano en lugar de las flechas por las que pasa:
  cuarto de círculo, medio círculo, dragon punch y sus inversos. Es como los jugadores se
  dicen un comando en voz alta.
- **FGC** usa los números del teclado numérico, los que escribe la comunidad: 2 es abajo,
  6 es adelante y 3 la diagonal entre los dos. Adelante es hacia donde mira tu luchador,
  así que los números no cambian al cambiar de lado.
- **Simplificado** no agrega nada propio, acorta las dos anteriores: la figura pasa a ser
  lo que un jugador escribe (QCF, HCB, DP) y los botones pasan a ser las letras del
  gabinete, A golpe suave, B patada suave, C golpe fuerte, D patada fuerte. Es la más
  rápida de escuchar, una vez que la abreviatura ya es tuya.

Dos botones dibujados pegados se pulsan juntos, y van unidos por un más en todas las
notaciones. Una serie de flechas que no corresponde a ninguna figura se lee flecha por
flecha: más larga, pero nunca equivocada.

## Informar un problema

Pulsa **F9** en el momento en que algo se lea mal, cierra el juego normalmente y envía
`KofXIVReader.log` desde la carpeta del juego (la sesión anterior se guarda como
`KofXIVReader.prev.log`). No hace falta anotar lo que escuchaste: el log tiene las palabras
exactas.

## Código fuente

El código todavía no es público; lo será cuando el mod esté asentado en el uso. Lo que se
publica aquí es libre de descargar y usar.

El mod lleva dos archivos que no son suyos, `prism.dll` y `tolk.dll`, de
[PRISM](https://github.com/ethindp/prism), con licencia Mozilla Public License 2.0: ver
[THIRD-PARTY.md](THIRD-PARTY.md).

## Traducciones

Este README se publica en todos los idiomas que admite el juego. Solo el inglés y el español
fueron revisados por un hablante; se agradecen correcciones a los demás.
