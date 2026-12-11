# Lytra · Origins

A free, fan-made deck tracker for **Origins TCG** on Windows — from the makers of
[Lytra](https://github.com/teoisnotdead/lytra), the tracker for MARVEL SNAP.

*(Versión en español más abajo.)*

**[Download the latest version](https://github.com/teoisnotdead/lytra-origins-releases/releases/latest)**
— the file ending in `-setup.exe`. What changed in each version is in the
[changelog](CHANGELOG.md).

## What it does

- **An overlay beside the board**: your deck on the left — what is left in it, what you
  have drawn and played, the cards made during the match, your odds of drawing a card — and
  your opponent's cards on the right, as they reveal them, with how many they swapped at the
  mulligan and how many are left in their deck. Your panel also says which way combat goes and
  who reveals first this round, and under your deck, its record: wins, losses and win rate with
  exactly that list, all time or this session. It opens by itself when a match starts and puts
  itself away when it ends, leaving only a small eye at the edge of your screen.
- **A dashboard in your browser**: every ranked match you played while it ran, round by round —
  the board, the lives and the towers — and your decks, each with the game's own code to
  share it or paste it in the game. Click **YOU** on the overlay, or *Open dashboard* in
  the tray.
- **A deck builder**: build a deck with the game's filters and copy its code; the game
  imports it as it imports its own. In the dashboard, and online at
  [origins.lytra.app/deck-builder](https://origins.lytra.app/deck-builder).
- **For your stream**: the overlay as an OBS browser source, at
  `http://127.0.0.1:47750/obs/`, following what you fold, hide and point at.
- **Each panel its own**: they start six by two, small, in the top corners of the screen, with the
  counters beside the cards. From the tray, a grid and a size for yours and for your opponent's,
  and the counters under the cards or beside them. Drag either panel by its header to wherever
  the board leaves room.
- **In English or Spanish**: *Language* in the tray — the menu, the overlay, the dashboard and
  the cards' texts, in Spanish the game's own translation.
- **Updates itself**: when it opens, it installs a newer version if there is one.

## What it reads, and what it does not

Lytra · Origins reads, on your computer only: **the game's memory while the game runs**,
the card list and pictures from the game's own installation, and your decks and their names
from the game's own files. It only reads — it does
not inject anything into the game, change it or automate it — and it shows only what the
game already shows you: never the cards in your opponent's hand or deck. One thing more it
says: when your opponent is a bot, which the game knows.

**Your match history and the dashboard stay on your computer.** It connects to this page to
check for new versions and download them. And it shares **anonymous community stats** from your
Ranked matches: your deck, the result and what your opponent showed, never a name or an account.
It tells you before anything goes, and one click in the tray or the dashboard's Profile page turns
it off; in the EU, the EEA and the UK it stays off until you say yes. No account, no sign-in.

**Saw something wrong?** *Send a bug report* in the tray, or the dashboard's Reports page, sends
what the overlay showed and what the app read of the match, privately, and gives you a code to
post on [the Discord](https://discord.gg/QNSTW2PNqF). Only when you click it.

## Installing

Run the `-setup.exe`. It installs for your Windows user only and needs no administrator.
Windows may say it "protected your PC", because the installer is not signed: choose
*More info*, then *Run anyway*. Start Origins TCG, and Lytra · Origins finds it.

To stop it, right-click its icon in the taskbar's notification area and choose *Quit
Lytra · Origins*. Uninstall it from Windows' *Installed apps*.

## Bugs, ideas and news

On **[Lytra's Discord](https://discord.gg/QNSTW2PNqF)**, in Origins' own channel: new
versions, bugs and your ideas. For a bug, say what went wrong and when, with a screenshot.

## Support Lytra

Lytra is free, and stays free for everyone. If it helps you, you can leave a tip on
[Ko-fi](https://ko-fi.com/teo730). A tip unlocks nothing.

## Not affiliated

Lytra · Origins is not affiliated with, endorsed or sponsored by Koin Games, the makers of
Origins TCG. Origins, its cards, names and art belong to their owners. Origins' terms may
restrict third-party tools that read the game: whether using Lytra · Origins fits the rules of
your account is your call and your risk. The installer shows the full terms.

---

# Lytra · Origins (español)

Un tracker de mazos gratuito para **Origins TCG** en Windows, hecho por fans — de quien hace
[Lytra](https://github.com/teoisnotdead/lytra), el tracker de MARVEL SNAP.

**[Descarga la última versión](https://github.com/teoisnotdead/lytra-origins-releases/releases/latest)**
— el archivo que termina en `-setup.exe`. Qué cambió en cada versión está en el
[changelog](CHANGELOG.md).

## Qué hace

- **Un overlay junto al tablero**: tu mazo a la izquierda — lo que te queda, lo que has
  robado y jugado, las cartas creadas durante la partida, la probabilidad de robar una
  carta — y las cartas de tu rival a la derecha, a medida que las revela, con cuántas cambió
  en el mulligan y cuántas le quedan en el mazo. Tu panel también dice hacia dónde va el combate
  y quién revela primero esta ronda, y debajo de tu mazo, su récord: victorias, derrotas y % de
  victorias con exactamente esa lista, en total o en esta sesión. Se abre solo cuando empieza una partida y se
  guarda solo cuando termina, dejando solo un pequeño ojo en el borde de tu pantalla.
- **Un dashboard en tu navegador**: cada partida ranked que jugaste con la app abierta, ronda a
  ronda — el tablero, las vidas y las torres — y tus mazos, cada uno con el código del juego
  para compartirlo o pegarlo en el juego. Haz clic en **YOU** en el overlay, o en *Open
  dashboard* en la bandeja.
- **Un creador de mazos**: arma un mazo con los filtros del juego y copia su código; el
  juego lo importa igual que los suyos. En el dashboard, y en línea en
  [origins.lytra.app/deck-builder](https://origins.lytra.app/deck-builder).
- **Para tu stream**: el overlay como fuente de navegador de OBS, en
  `http://127.0.0.1:47750/obs/`, siguiendo lo que pliegas, ocultas y señalas.
- **Cada panel con lo suyo**: empiezan en 6 × 2 y pequeños en las esquinas de arriba de la pantalla, con los
  contadores al lado de las cartas. Desde la bandeja, una cuadrícula y un tamaño para el tuyo y
  para el de tu rival, y los contadores debajo de las cartas o al lado. Arrastra cualquiera de
  los dos paneles por su cabecera hasta donde el tablero deje espacio.
- **En inglés o en español**: *Idioma* en la bandeja — el menú, el overlay, el dashboard y los
  textos de las cartas, en español con la traducción del propio juego.
- **Se actualiza solo**: al abrirse, instala la versión nueva si la hay.

## Qué lee, y qué no

Lytra · Origins lee, solo en tu computador: **la memoria del juego mientras está abierto**,
la lista de cartas y sus imágenes desde la propia instalación del juego, y tus mazos con sus
nombres desde los archivos del propio juego. Solo lee — no
inyecta nada en el juego, no lo modifica ni lo automatiza — y muestra solo lo que el juego
ya te muestra: nunca las cartas de la mano ni del mazo de tu rival. Dice una cosa más:
cuándo tu rival es un bot, que el juego sabe.

**Tu historial de partidas y el dashboard se quedan en tu computador.** Se conecta con esta
página para buscar versiones nuevas y descargarlas. Y comparte **estadísticas anónimas de la
comunidad** de tus partidas ranked: tu mazo, el resultado y lo que mostró tu rival, nunca un nombre
ni una cuenta. Te avisa antes de enviar nada, y un clic en la bandeja o en la página Perfil del
dashboard lo desactiva; en la UE, el EEE y el Reino Unido queda desactivado hasta que digas que sí.
Sin cuenta, sin iniciar sesión.

**¿Viste algo mal?** *Enviar reporte de bug* en la bandeja, o la página Reportes del dashboard,
envía en privado lo que mostraba el overlay y lo que la app leyó de la partida, y te da un código
para publicar en [el Discord](https://discord.gg/QNSTW2PNqF). Solo cuando haces clic.

## Instalar

Ejecuta el `-setup.exe`. Se instala solo para tu usuario de Windows y no pide
administrador. Windows puede decir que "protegió tu PC", porque el instalador no está
firmado: elige *Más información* y luego *Ejecutar de todas formas*. Abre Origins TCG y
Lytra · Origins lo encuentra.

Para cerrarlo, haz clic derecho en su icono en el área de notificación de la barra de
tareas y elige *Quit Lytra · Origins*. Se desinstala desde *Aplicaciones instaladas* de
Windows.

## Bugs, ideas y novedades

En el **[Discord de Lytra](https://discord.gg/QNSTW2PNqF)**, en el canal propio de Origins:
las versiones nuevas, los bugs y tus ideas. Para un bug, cuenta qué salió mal y cuándo, con
una captura.

## Apoya a Lytra

Lytra es gratis, y sigue gratis para todos. Si te sirve, puedes dejar una propina en
[Ko-fi](https://ko-fi.com/teo730). Donar no desbloquea nada.

## Sin afiliación

Lytra · Origins no está afiliado a Koin Games, los creadores de Origins TCG, ni cuenta con su
respaldo o patrocinio. Origins, sus cartas, nombres e ilustraciones pertenecen a sus dueños.
Los términos de Origins pueden limitar las herramientas de terceros que leen el juego: si usar
Lytra · Origins se ajusta a las reglas de tu cuenta es tu decisión y tu riesgo. El
instalador muestra las condiciones completas.
