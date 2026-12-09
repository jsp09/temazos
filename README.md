# Temazos

Juego de fiesta para adivinar en qué año salió cada canción. Suena un tema, lo colocas en la línea del tiempo y gana quien consiga antes 10 cartas.

**Jugar:** https://jsp09.github.io/temazos/

Funciona en el navegador del móvil, sin instalar nada. Con Spotify Premium las canciones suenan sin que nadie vea el título.

## Cómo se juega

1. Elige jugadores o equipos, las reglas y las barajas, y pulsa **Empezar partida**.
2. En cada turno suena una canción. El jugador elige el hueco de la línea del tiempo donde cree que va y confirma.
3. Antes de revelar el año, los demás pueden gastar un comodín 🃏 para apostar por otro hueco. Si el jugador falla y uno de ellos acierta, se lleva la carta.
4. Se revela el año. Si la canción es del mismo año que otra carta, vale ponerla a cualquiera de sus dos lados.
5. Gana quien llegue primero al número de cartas elegido.

### Niveles

Se elige en Reglas y es el mismo para todos:

- **Fácil:** basta con colocar la canción. Si además dices título y artista, ganas un comodín.
- **Medio:** colocarla y decir el artista o el título. Si dices los dos, ganas un comodín.
- **Pro:** colocarla y decir artista y título.
- **Experto:** además, el año exacto. Antes de sonar, el jugador elige de qué década quiere la canción.
- **Al azar:** de cada 10 turnos, 4 Fácil, 3 Medio, 2 Pro y 1 Experto, igual para todos.

En la línea del tiempo, el color de cada carta indica su década y los cuadraditos el nivel en que se ganó (uno Fácil, dos Medio, tres Pro, cuatro Experto; la ficha, comprada). Al revelar, la tarjeta sale en verde si está todo acertado, en naranja si falta confirmar lo que se ha dicho y en rojo si es un fallo.

### Comodines

- 1 comodín: saltar una canción.
- 3 comodines: comprar la carta, que se coloca sola.
- Robar: apostar por otro hueco cuando juega otro. En Medio, Pro y Experto, quien roba también tiene que cumplir su nivel (artista o título en Medio; artista y título en Pro y Experto), y si lo consigue recupera el comodín.

## Opciones

- Línea del tiempo compartida o una por jugador.
- Número de comodines y de cartas para ganar.
- Temporizador de 30, 45 o 60 segundos.
- Filtro por décadas.
- Modo tele: pantalla en horizontal y en grande, para duplicar el móvil en la tele.
- ✏️ para corregir un año que esté mal (se guarda para siguientes partidas) y ↶ para deshacer.
- Estadísticas al final de la partida.

## Música

Hay dos formas de que suene, se elige en el panel de Música:

- **YouTube** (por defecto): no hace falta cuenta y no hay límite de jugadores. El juego busca cada canción en YouTube a partir de su enlace de Spotify (con song.link) y la reproduce escondida en el propio aparato. Los vídeos encontrados se guardan en Firebase para no buscarlos dos veces.
- **Spotify**: suena en tu app de Spotify. Hace falta Premium y que la cuenta esté en la lista de usuarios de la app de desarrollador (máximo 5), o crear tu propia app.

## Años

Al sacar cada carta, el juego consulta en MusicBrainz el año de primera publicación. Si no coincide, al revelar pregunta cuál es el bueno. Las correcciones (también las de "Este año está mal") se guardan en Firebase y sirven para todos los jugadores.

## Barajas

Trae siete barajas (De todo un poco, En español, Reggaetón y urbano, Rock, Clásicos, Fiesta e Internacional de ahora) y se pueden mezclar. Además puedes añadir tantas playlists propias como quieras: pegando el enlace de una playlist de YouTube o Deezer, o subiendo un CSV (de Spotify con [exportify.net](https://exportify.net); de Apple Music, Amazon, Tidal y demás con [tunemymusic.com](https://www.tunemymusic.com)). Si una canción no trae año, se busca en MusicBrainz al importar. Los años vienen de Spotify y a veces corresponden a una remasterización; se pueden corregir durante la partida.

## Instalar como app

En el iPhone, abre la web en Safari y pulsa **Compartir → Añadir a pantalla de inicio**. En Android, menú de Chrome → **Añadir a pantalla de inicio**. La app instalada guarda sus datos aparte de Safari, así que la primera vez hay que volver a conectar Spotify.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | El juego |
| `decks.json` | Las canciones de todas las barajas. Para corregir un año o añadir canciones solo se toca este archivo |
| `sw.js` | Hace que el juego se actualice solo y funcione sin conexión (salvo la música) |
| `manifest.webmanifest` | Nombre e icono al instalarlo en la pantalla de inicio |
| `icon-180.png`, `icon-512.png` | Iconos de la app |

Proyecto personal sin ánimo de lucro, no afiliado a Spotify.
