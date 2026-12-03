---
title: "Trucos"
BookIcon: varita
weight: 40
versions: ["Pico Launcher 1.3.0", "Pico Loader 1.7.1"]
reviewed: 2026-12-02
---

Con el DSpico puedes usar trucos (cheats) en los juegos de DS. Son códigos de Action Replay, un aparato de
trucos que Datel vendía para la DS, y los eliges en Pico Launcher antes de abrir el juego. Esta página
explica de dónde sale el archivo de trucos, cómo se usan, cómo añadir un código tuyo y qué hacer si un
truco no funciona. Todo es para Pico Launcher 1.3.0 y Pico Loader 1.7.1, las últimas versiones en
diciembre de 2026.

## Qué necesitas

- Pico Launcher 1.2.0 y Pico Loader 1.6.0, o más nuevos. Si tienes versiones anteriores, o no sabes
  cuáles tienes, actualiza los dos como en [Actualizar](primeros-pasos.md#actualizar): ninguno de los dos
  muestra su versión. No hace falta tocar el firmware del cartucho, y da igual su variante, Hybrid o
  WRFUxxed.
- El archivo de trucos, `usrcheat.dat`, que no viene con Pico Launcher. El siguiente apartado explica de
  dónde sale.

## El archivo de trucos

Pico Launcher lee todos los trucos de un solo archivo, `usrcheat.dat`, en la carpeta `_pico` de la
microSD. Es el formato de trucos de las [R4](../glosario.md#r4), y sirve cualquier `usrcheat.dat`. El que
recomienda la [guía del DSpico de Sanrax](https://sanrax.github.io/flashcart-guides/cart-guides/dspico/)
(en inglés) es el de DeadSkullzJr, un usuario del foro GBAtemp que lo mantiene desde 2017. La última
versión es del 31 de octubre de 2026 y trae juegos de muchas regiones, también los europeos y los
españoles, como Pokémon Platino de España. Los nombres y las descripciones de los trucos están en inglés.

1. Abre [el hilo de DeadSkullzJr en GBAtemp](https://gbatemp.net/threads/deadskullzjrs-nds-i-cheat-databases.488711/)
   (en inglés). El primer mensaje es muy largo, y el enlace de descarga es una dirección que empieza por
   `https://mega.nz/folder/`. Búscala con Ctrl+F (Comando + F en Mac) escribiendo `mega.nz`, y ábrela.
   MEGA es una web para guardar y descargar archivos, y no hace falta tener cuenta.
2. En MEGA salen dos carpetas, «Cheat Databases» y «Documents». No pulses el botón «Descargar» que sale
   al abrir el enlace: baja las dos carpetas enteras, unos 400 MB. Entra en «Cheat Databases» con doble
   clic y haz doble clic en `usrcheat.dat`, y se descarga solo ese archivo. Los demás son para otros
   cartuchos, aunque `cheat.dat` y `ezarcode.dat` ocupen lo mismo.
3. Copia `usrcheat.dat` dentro de la carpeta `_pico` de la microSD, junto a `aplist.bin`, y no en la raíz.
   Si ocultaste `_pico` y no la ves, activa antes la opción de ver los elementos ocultos, como explica el
   final de [Ocultar carpetas y archivos del menú](primeros-pasos.md#ocultar-carpetas-y-archivos-del-menú).
   Si ya había un `usrcheat.dat`, reemplázalo; lo que eso borra lo explica
   [Actualizar el archivo de trucos](#actualizar-el-archivo-de-trucos).
4. Mira que en la microSD ocupe lo mismo que el que descargaste. El tamaño se ve en Windows con clic
   derecho y «Propiedades», y en Mac con «Archivo» > «Obtener información». Compara los bytes, porque
   Windows y el Mac cuentan los MB de forma distinta: el del 31 de octubre de 2026 tiene 44,533,108
   bytes, que Windows muestra como 42.4 MB y el Mac como 44.5 MB. Si ocupa 0 bytes o mucho menos, cópialo
   otra vez.
5. En Mac, borra los archivos `._` con el comando de
   [Pantalla negra en una DSi o una 3DS, con un Mac](problemas.md#pantalla-negra-en-una-dsi-o-una-3ds-con-un-mac).
   Después, en Windows o en Mac, expulsa la microSD antes de sacarla de la computadora, como en
   [El primer arranque](primeros-pasos.md#el-primer-arranque).

Si ya usabas trucos con otro cartucho, como una R4, o con TWiLight Menu++, el `usrcheat.dat` que tienes
sirve tal cual: cópialo en `_pico`. Cada menú (el programa que muestra tus juegos, como Pico Launcher en
el DSpico) lo guarda en una carpeta:

| Menú | Carpeta de `usrcheat.dat` |
|---|---|
| TWiLight Menu++ | `_nds/TWiLightMenu/extras` |
| AKMenu-Next | `_nds/akmenunext/cheats` |
| Wood R4 | `__rpg/cheats` |
| YSMenu | `TTMenu` |
| AKAIO | `__aio/cheats` |

El de TWiLight Menu++ y el de AKMenu-Next traen además marcados los trucos que tenías.

Otros archivos de trucos no sirven: ni el `cheat.dat` de otros cartuchos, como la R4 original o la M3, ni
el `cheats.xml` del Action Replay o de AKAIO. Si tienes uno de esos, descarga el `usrcheat.dat` de
DeadSkullzJr.

## Usar los trucos

1. En Pico Launcher, ve a un juego de DS con la cruceta y pulsa Y. Desde Pico Launcher 1.3.0 también
   puedes mantener el lápiz sobre él medio segundo. Se abre «Cheats», la lista de trucos de ese juego.
2. Muévete con la cruceta; L y R saltan una página. Pulsa A sobre un truco para marcarlo o desmarcarlo:
   al marcarlo, se marca la casilla de su izquierda. Con el lápiz, toca esa casilla; si tocas el nombre,
   el primer toque solo lo elige. Lo que lleva un icono de carpeta es un grupo de trucos: A entra y B
   vuelve atrás.

   Con el cursor sobre un truco, abajo sale su descripción. Léela antes de jugar: muchos trucos solo
   funcionan si pulsas una combinación de botones dentro del juego, como «(Press L+R+Select)», que es
   pulsar L, R y Select a la vez. Un truco sin combinación funciona desde que empiezas a jugar.
3. Para cerrar la lista, pulsa Y, o B cuando no estés dentro de un grupo. Al cerrarla se guardan los
   cambios; si apagas la consola con la lista abierta, se pierden. En un juego con muchos trucos, la
   consola se queda parada un momento al cerrar la lista: espera, no está colgada. Tampoco abras y
   cierres la lista muy deprisa, porque en Pico Launcher 1.3.0 eso puede colgar la consola.
4. Pulsa A sobre el juego para jugar con los trucos que marcaste. La primera vez que uses trucos en un
   juego, haz antes una copia de su partida, como explica [Tu partida](#tu-partida).

Los trucos marcados se quedan así para ese juego, también después de apagar, hasta que los desmarcas. X,
con la lista abierta, desmarca de golpe todos los de ese juego. Algunos grupos solo dejan marcado un
truco: al marcar otro, el anterior se desmarca. En la pantalla no se distinguen de los demás grupos.

Si en otro sitio lees que hay que activar un «master code», o código maestro, para que funcionen los
trucos, con Pico Launcher no hace falta. Otra cosa son los trucos que se llaman así dentro de un juego,
como «Item Master Code» en Diddy Kong Racing DS: su descripción dice «This code must be on if using item
codes.», es decir, que hay que marcarlo para usar los trucos de objetos.

## Actualizar el archivo de trucos

DeadSkullzJr publica cada versión nueva en su hilo de GBAtemp. Antes de la del 31 de octubre de 2026, la
última era del 12 de agosto de 2025. La fecha de la última versión sale en el primer mensaje, debajo del
título «DeadSkullzJr's NDS(i) Cheat Databases», como «October 31, 2026». La fecha que va más arriba,
junto a «The next update is in the works», no es una versión. Pico Launcher no muestra qué versión
tienes, así que apunta la fecha de la que descargas.

Para actualizar, descarga el `usrcheat.dat` nuevo y reemplaza el tuyo, con los pasos de
[El archivo de trucos](#el-archivo-de-trucos). Si el viejo sigue en tu carpeta de descargas, bórralo
antes. Si no, el navegador guarda el nuevo con otro nombre, como `usrcheat (1).dat`, y con ese nombre
Pico Launcher no lo lee.

Pico Launcher guarda qué trucos tienes marcados dentro de `usrcheat.dat`. Con el archivo nuevo, todos los
trucos salen desmarcados, y se pierden los códigos que hayas añadido tú, así que apúntalos aparte antes
de cambiar el archivo. Poner un `usrcheat.dat` nuevo es también la única forma de desmarcar a la vez los
trucos de todos los juegos.

Al actualizar Pico Launcher no se toca `usrcheat.dat`, porque no viene en su descarga. Pero si en Mac
copias la carpeta `_pico` entera encima de la tuya, el Finder la reemplaza y lo borra, como avisa
[Actualizar](primeros-pasos.md#actualizar).

## Añadir un código tuyo

Si encuentras un código de Action Replay que no está en tu `usrcheat.dat`, puedes añadirlo. Un código de
Action Replay tiene una o más líneas, y cada línea, dos grupos de 8 cifras o letras de la A a la F, como
`94000130 FFFB0000`. Los de CodeBreaker, otro aparato de trucos, tienen la misma forma, pero cada línea
hace otra cosa, así que no sirven tal cual.

Para añadirlo hace falta r4cce (R4 Cheat Code Editor), un programa gratis para Windows. Su web ya no
existe; la wiki de TWiLight Menu++ enlaza
[una copia guardada en archive.org](https://web.archive.org/web/20241130133125/http://hp.vector.co.jp/authors/VA013928/soft_en.html).
Para Mac no hay un programa sencillo: si lo necesitas, pregunta en
[r/NivelCero](https://www.reddit.com/r/NivelCero/), la comunidad de esta guía en Reddit.

r4cce sale en el idioma de Windows. Los pasos dan sus nombres en español y, entre paréntesis, en inglés.

1. En la copia de archive.org, en el apartado «r4cce (R4 Cheat Code Editor) ver.0.86», pulsa
   «r4cce.zip». Si no empieza a bajar, prueba con otro navegador. Descomprime el zip con clic derecho y
   «Extraer todo», y en la carpeta que sale abre `r4cce.exe` con doble clic: desde dentro del zip no
   funciona. Si Windows esconde las extensiones, verás tres archivos `r4cce`, y el programa es el de tipo
   «Aplicación». Si Windows avisa de que protegió tu PC, pulsa «Más información» y después «Ejecutar de
   todas formas».
2. Copia `_pico/usrcheat.dat` de la microSD a la computadora, y guarda aparte otra copia por si algo
   sale mal. Copia también el archivo del juego, el mismo con el que juegas en el DSpico.
3. En r4cce, elige «Archivo» > «Abrir...» («File» > «Open...») y abre `usrcheat.dat`.
4. Escribe una palabra del nombre del juego, sin tildes, en la barra de abajo y pulsa «Encontrar»
   («Find»). Los nombres van sin tildes, como «Edicion Platino», y con la región entre paréntesis, como
   «(Spain)». Si detrás de la región hay otro paréntesis, es un ROM hack o una traducción.

   Si tu juego no está, pulsa «Anadir Juego» («Add Game») y escribe su nombre en «Titulo Juego» («Game
   Title»). Después, con el botón de tres puntos junto a «Chequear?» («Dup?»), elige el archivo del juego
   que copiaste. Tiene que ser el mismo con el que juegas: Pico Launcher reconoce el juego por su código y
   por el principio del archivo, y con otra copia u otra región no coincide.
5. Con el juego elegido, pulsa «Anadir Codigo» («Add Code»). Escribe un nombre en «Titulo Codigo» («Code
   Title») y pega el código en «Lista de Codigos» («Code List»), con sus saltos de línea. Escribe el
   nombre sin tildes ni eñes, porque r4cce no guarda esas letras como las lee Pico Launcher.
6. Guarda con «Archivo» > «Guardar» («File» > «Save»). Si r4cce pregunta «El archivo parece estar hecho
   por otro software. Reescribir?», pulsa «Sí». Copia `usrcheat.dat` de vuelta a la carpeta `_pico` de
   la microSD, acepta reemplazar el que hay y expulsa la microSD como en
   [El primer arranque](primeros-pasos.md#el-primer-arranque).
7. En Pico Launcher, abre la lista de trucos de ese juego y mira que tu código esté marcado. Si no, márcalo
   con A.

## Si no funciona

### Al pulsar Y no sale la lista

Si es un juego de DS, tu Pico Launcher es anterior a 1.2.0, aunque hayas actualizado Pico Loader.
Actualízalo como en [Actualizar](primeros-pasos.md#actualizar).

La lista solo se abre en los juegos de DS (`.nds`, `.dsi` y `.srl`). En los de GBA y en los de otras
consolas, Y no hace nada: no hay trucos para ellos.

### Sale «No cheats found.»

Pico Launcher no encontró trucos para ese juego. Revisa esto en orden:

- Que `usrcheat.dat` esté dentro de `_pico`, con ese nombre, y que se copiara entero: mira cuánto ocupa,
  como en el paso 4 de [El archivo de trucos](#el-archivo-de-trucos).
- Que sea un `usrcheat.dat` de verdad, y no otro archivo de trucos al que le cambiaste el nombre.
- Que no tenga la marca de solo lectura. Pico Launcher necesita escribir en él para guardar tus trucos
  marcados, y si no puede, no lo usa. En Windows, haz clic derecho sobre el archivo, elige
  «Propiedades», desmarca «Solo lectura» y pulsa «Aceptar».
- Que el archivo de trucos tenga tu versión del juego. Pico Launcher busca el juego por su código (cuatro
  letras o números que van dentro del archivo del juego, como `CPUS` en Pokémon Platino de España) y por
  el principio del archivo. Por eso cada región, y cada versión corregida de un mismo juego, cuenta
  aparte. Una copia mala del juego tampoco coincide.

Con los [ROM hacks](../glosario.md#rom-hack) y las traducciones pasa lo mismo: si cambian el principio
del archivo, ya no coinciden con el juego original. El archivo de DeadSkullzJr trae trucos para unos 440
ROM hacks y traducciones, siete de ellos al español, pero cada uno solo para una versión concreta.

### El truco no hace nada

- Lee su descripción: puede que tengas que pulsar una combinación de botones dentro del juego.
- Pulsa Y sobre el juego y mira que el truco siga marcado.
- Si no sabes si tu Pico Loader es 1.6.0 o más nuevo, actualízalo como en
  [Actualizar](primeros-pasos.md#actualizar). Con uno anterior, ningún truco funciona y no avisa.
- Los trucos no funcionan en los programas caseros (homebrew), solo en los juegos.

Si todo eso está bien, puede que el truco venga mal en el archivo de trucos. Pregunta en
[r/NivelCero](https://www.reddit.com/r/NivelCero/) diciendo el juego, su región y el nombre del truco.

### El juego no arranca

Si con trucos marcados el juego se queda en blanco o en negro, o sale «Failed to apply arm7 patches.»,
apaga la consola. Al encenderla, pulsa Y sobre el juego, luego X para desmarcar todos sus trucos, y otra
vez Y para cerrar la lista. Después, prueba otra vez con A.

Con trucos, Pico Loader cambia una parte más del juego, y en algunos juegos no la encuentra. Entonces sale
«Failed to apply arm7 patches.» con cualquier truco marcado, y ese juego no admite trucos en Pico Loader
1.7.1. Si sin trucos sigue saliendo, mira
[«Failed to apply arm7 patches.»](problemas.md#failed-to-apply-arm9-patches-y-failed-to-apply-arm7-patches)
en «Problemas».

Si en cambio el juego se queda en blanco o en negro, puede ser un truco concreto: márcalos de uno en uno
para encontrar el que falla.

Muchos juegos traen en el archivo de trucos un truco «Anti-Piracy Bypass Code», que quita la protección
anticopia. En el DSpico, Pico Loader ya quita esa protección a los juegos que vienen en
`_pico/aplist.bin`. Si un juego no arranca con ese truco marcado, desmárcalo.

## Tu partida

Un truco cambia la memoria del juego mientras juegas, y lo que guardes después lleva ese cambio. Antes
de usar trucos en un juego, haz una copia de su partida, como explica
[Hacer copias](partidas.md#hacer-copias). Si algo sale mal, vuelves a ella.

DeadSkullzJr pone «WARNING» en la descripción de los trucos peligrosos para tu partida. En Pokémon Platino
de España, por ejemplo, «All Gym Badges» (todas las medallas) dice «WARNING: This will set event flags
that causes the story to break.», es decir, que puede romper la historia. «Wild Pokemon Have Max IVs»
avisa de que esos Pokémon no se podrán intercambiar ni usar en línea en los juegos de Pokémon de 3DS. A
un usuario, los trucos de djinn de Golden Sun: Oscuro Amanecer le cambiaron todos los djinn por el mismo
al pulsar la combinación.

## Lo que el DSpico no hace

No hay ningún menú de trucos dentro del juego. Para cambiar los trucos, guarda la partida, apaga la
consola y cámbialos en Pico Launcher.

Desde la consola solo se marcan y desmarcan trucos. Un código nuevo solo se puede añadir en la
computadora, como explica [Añadir un código tuyo](#añadir-un-código-tuyo).

## Fuentes

Esta página se basa en el código y la documentación de
[Pico Launcher](https://github.com/LNH-team/pico-launcher) 1.3.0 y
[Pico Loader](https://github.com/LNH-team/pico-loader) 1.7.1, en el
[archivo de trucos de DeadSkullzJr](https://gbatemp.net/threads/deadskullzjrs-nds-i-cheat-databases.488711/)
del 31 de octubre de 2026 y su documentación, en la
[descripción de los códigos de Action Replay de GBATEK](https://problemkaputt.de/gbatek-ds-cart-cheat-action-replay-ds.htm)
y en la [guía de trucos de agtteam.net](https://agtteam.net/vampire/guide/nds/using-cheats/) para los pasos
de r4cce. Los nombres de los botones de r4cce salen de sus archivos de idioma, en la versión 0.86. Las
carpetas de los otros menús salen del código de [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu)
y [AKMenu-Next](https://github.com/coderkei/akmenu-next), y las de Wood R4, YSMenu y AKAIO, de la
[guía de flashcarts de Sanrax](https://sanrax.github.io/flashcart-guides/). También usa casos de usuarios
en r/flashcarts, r/DsPico y GBAtemp. Casi todas están en inglés.
