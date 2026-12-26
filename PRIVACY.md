# SimFleet Privacy Policy

*Last updated: 26 December 2026* · [Versión en español](#política-de-privacidad-de-simfleet)

SimFleet is a Windows desktop companion for Microsoft Flight Simulator 2020
and 2024, developed independently by Daniel Espinal. This policy explains
what SimFleet stores, what it sends and why.

## Stored on your PC

SimFleet works locally. Your logbook, flight tracks, landing videos, copies of
your screenshots, maintenance, economy, settings and catalogue cache live in SimFleet's data
folder on your PC (a `data` folder next to the program, or
`%LOCALAPPDATA%\SimFleet\data`). Your sign-in session and the keys of the
services you connect (Google Drive, TechLog, Skybound, OpenSky) are kept
encrypted with Windows' DPAPI.

## Signing in with Google

SimFleet asks you to sign in with your Google account. It requests:

- **Your name, e-mail address and profile picture** (`openid`, `email`,
  `profile`), to identify your licence and show your pilot name.
- **Its own private folder in your Google Drive** (`drive.appdata`), to keep
  your SimFleet data in sync between your PCs. SimFleet can only see the file
  it creates there; it cannot see, open or change any other file in your
  Drive. The file also holds the name of each of your PCs and when it last
  synced. You can delete that data at any time from Drive (Settings › Manage
  apps) or in SimFleet, and disconnect Drive in SimFleet, which can also take
  the permission away in your Google account.

SimFleet's use and transfer of information received from Google APIs adheres
to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. Google data is used only to provide
these features. It is never sold, used for advertising or shared with anyone
else.

## Sent to SimFleet's server

SimFleet uses a server (hosted on Supabase) for licences, friends and
support.

**Always, for your licence:** your Google name and e-mail, the pilot name you
choose and your photo if you add one, a salted identifier of each PC (derived
from Windows' installation id, never the id itself), the PC's network name,
and the app version, time and IP address of each activation and check.

**Unless you turn it off.** Settings › General › Privacy has a switch for
each part and shows the data it sends:

- **Live flight:** every few seconds while you fly, the aircraft, its
  registration and airline, position, altitude, speed, heading, phase,
  squawk and gate, the callsign and flight number, the route, the start time,
  the planned distance and a simplified track.
- **Screens you open:** which screen of SimFleet you open and when. The
  server keeps the last 1,000.
- **Finished flights:** your totals and, for each flight, the route,
  aircraft, registration, airline and flight number, times, distance,
  highest altitude, landing rate, where you touched down on the runway, score,
  passengers, fuel and a simplified track of at most 120 points.
- **Installed add-ons:** the name, title, author, version and type of each
  package, and whether it is active.
- **SimFleet's errors:** the short error messages the app records, so
  problems can be fixed. The server keeps the last 1,000.

The app version, the simulator, the language, the PC's name and which of these
parts you share go with them. What you turn off is no longer sent, and the
server's copy of your flights, add-ons and position is emptied the next time
SimFleet reaches it. Screens and errors already sent stay until you ask to have
them deleted.

**Problem reports, only when you send one:** what you write, your images,
SimFleet's logs, and what you were doing (the screen and the last ones you
opened, the simulator's state, your current or last flight and recent
errors). You can read all of it before sending, and leave out the images, the
logs and what you were doing. The title, what you write and the versions of
SimFleet, the simulator and Windows also become a public GitHub issue.

**The diagnosis of Settings › Help › SimFleet's status** is a file saved
where you choose on your PC. SimFleet does not send it anywhere.

User names, folders, e-mail addresses, keys and tokens are removed from
logs, errors and what you write before anything is sent, and from the
diagnosis before it is saved.

Only the developer can read this data, through a private administration
website. It is used to run licences, give support and improve SimFleet.

**Friends.** If you add friends in SimFleet (each of you accepts the other
with a friend code), those friends, and only they, see your pilot name and
photo, whether you are online, your current flight while you fly (route,
callsign, flight number, aircraft, registration, airline, position, altitude,
speed, heading, phase and track) and a summary of your latest finished flight
(route, flight number, aircraft, registration, airline, date, duration,
distance, landing rate and grade), plus your Crew VS duels. They do not see
what you turn off above either. Removing a friend stops it at once.

## Other services

SimFleet asks other services for what it shows you. Like any website, each of
them sees your IP address and what it is asked for; your name, your e-mail
and your flights are not sent to them, except as said here:

- **Add-on catalogues and download sites**, flightsim.to among them: what you
  search for and download. With a torrent, whoever shares the same file sees
  your IP address too. If you sign in to flightsim.to inside SimFleet, that
  session stays on your PC.
- **SimBrief:** the pilot id you enter, to read your latest flight plan.
- **Weather and maps:** aviationweather.gov (the airports whose weather you
  see), Esri ArcGIS, OpenStreetMap and MapLibre (the area of the map you look
  at), RainViewer, NOAA and EUMETSAT (weather images).
- **Airports, aircraft and airlines:** OurAirports, OpenSky, adsbdb,
  planespotters.net, Wikipedia and Wikimedia, avs.io, Daisycon and flagcdn
  (the airport, registration or airline being shown).
- **What you have installed:** Navigraph's forum (the latest AIRAC),
  FSDreamTeam (the latest GSX) and the websites of PMDG, Fenix, iniBuilds,
  TFDi Design and Headwind (the pictures of their aircraft).
- **GitHub:** whether there is a new version of SimFleet.
- **ntfy (ntfy.sh), only if you turn on the notices on your phone:** the minutes
  left and the destination airport, or that MSFS closed and what failed, in a
  channel with a random name. Never your name, your e-mail or the registration.
  It keeps them for some hours to deliver them. The code you scan opens a page
  hosted on GitHub, which does not get the name of the channel.
- **Discord:** your flight status goes to the Discord app on your own PC,
  which shows it on your profile. You can turn it off in Settings.

Each of these services has its own privacy policy.

## Keeping and deleting data

Data on your PC stays until you delete it or uninstall SimFleet. Server data
is kept while your licence is active. To have your server data deleted, or
for any question about this policy, open an issue at
<https://github.com/Daniiel18/SimFleet/issues> or contact the developer
through the support address shown on SimFleet's Google sign-in screen.

Changes to this policy are published in this file.

---

# Política de privacidad de SimFleet

*Última actualización: 26 de diciembre de 2026*

SimFleet es un acompañante de escritorio para Microsoft Flight Simulator
2020 y 2024, desarrollado de forma independiente por Daniel Espinal. Esta
política explica qué guarda SimFleet, qué envía y para qué.

## Lo que se guarda en tu PC

SimFleet funciona en local. Tu bitácora, trazas, vídeos de aterrizaje, copias de
tus capturas, mantenimiento, economía, ajustes y caché del catálogo están en la carpeta de
datos de SimFleet en tu PC (una carpeta `data` junto al programa, o
`%LOCALAPPDATA%\SimFleet\data`). Tu sesión y las claves de los servicios que
conectas (Google Drive, TechLog, Skybound, OpenSky) se guardan cifradas con
DPAPI de Windows.

## Inicio de sesión con Google

SimFleet te pide iniciar sesión con tu cuenta de Google y solicita:

- **Tu nombre, correo y foto de perfil** (`openid`, `email`, `profile`),
  para identificar tu licencia y mostrar tu nombre de piloto.
- **Su propia carpeta privada en tu Google Drive** (`drive.appdata`), para
  sincronizar tus datos de SimFleet entre tus PCs. SimFleet solo ve el
  archivo que crea ahí; no puede ver, abrir ni cambiar ningún otro archivo
  de tu Drive. El archivo guarda también el nombre de cada uno de tus PCs y
  cuándo se sincronizó. Puedes borrar esos datos cuando quieras desde Drive
  (Configuración › Administrar aplicaciones) o en SimFleet, y desconectar
  Drive en SimFleet, que también puede quitar el permiso en tu cuenta de
  Google.

El uso y la transferencia de información recibida de las API de Google se
ajustan a la [Política de datos de usuario de los servicios de API de
Google](https://developers.google.com/terms/api-services-user-data-policy),
incluidos los requisitos de uso limitado. Esos datos solo se usan para estas
funciones; nunca se venden, no se usan para publicidad ni se comparten con
nadie.

## Lo que se envía al servidor de SimFleet

SimFleet usa un servidor (alojado en Supabase) para licencias, amigos y
soporte.

**Siempre, para tu licencia:** tu nombre y correo de Google, el nombre de
piloto que elijas y tu foto si pones una, un identificador con sal de cada PC
(derivado del id de instalación de Windows, nunca el id en sí), el nombre de
red del PC y la versión, hora e IP de cada activación y comprobación.

**Salvo que lo apagues.** Ajustes › General › Privacidad tiene un interruptor
para cada parte y muestra los datos que envía:

- **Vuelo en vivo:** cada pocos segundos mientras vuelas, el avión, su
  matrícula y aerolínea, posición, altitud, velocidad, rumbo, fase, squawk y
  puerta, el indicativo y el número de vuelo, la ruta, la hora de inicio, la
  distancia del plan y una traza simplificada.
- **Pantallas que abres:** qué pantalla de SimFleet abres y cuándo. El
  servidor guarda las últimas 1.000.
- **Vuelos terminados:** tus totales y, de cada vuelo, la ruta, el avión, la
  matrícula, la aerolínea y el número de vuelo, horas, distancia, altitud
  máxima, tasa de aterrizaje, dónde tocaste la pista, puntuación, pasajeros,
  combustible y una traza simplificada de 120 puntos como mucho.
- **Addons instalados:** nombre, título, autor, versión y tipo de cada
  paquete, y si está activo.
- **Errores de SimFleet:** los mensajes de error breves que registra la app,
  para poder corregirlos. El servidor guarda los últimos 1.000.

Con ello van la versión, el simulador, el idioma, el nombre del PC y cuáles de
estas partes compartes. Lo que apagas deja de enviarse, y la copia del servidor
de tus vuelos, addons y posición se vacía la próxima vez que SimFleet se conecta
con él. Las pantallas y los errores ya enviados se quedan hasta que pidas que se
borren.

**Reportes de problemas, solo cuando envías uno:** lo que escribes, tus
imágenes, los registros de SimFleet y lo que hacías (la pantalla y las últimas
que abriste, el estado del simulador, tu vuelo actual o el último y los
errores recientes). Puedes leerlo todo antes de enviarlo y dejar fuera las
imágenes, los registros y lo que hacías. El título, lo que escribes y las
versiones de SimFleet, el simulador y Windows se publican además como issue de
GitHub.

**El diagnóstico de Ajustes › Ayuda › Estado de SimFleet** es un archivo que se
guarda donde elijas de tu PC. SimFleet no lo envía a ningún sitio.

De los registros, los errores y lo que escribes se quitan nombres de usuario,
carpetas, correos, claves y tokens antes de enviar nada, y del diagnóstico
antes de guardarlo.

Solo el desarrollador puede leer estos datos, desde una web de
administración privada. Se usan para gestionar licencias, dar soporte y
mejorar SimFleet.

**Amigos.** Si añades amigos en SimFleet (cada uno acepta al otro con un
código de amigo), esos amigos, y solo ellos, ven tu nombre de piloto y tu
foto, si estás conectado, tu vuelo actual mientras vuelas (ruta, indicativo,
número de vuelo, avión, matrícula, aerolínea, posición, altitud, velocidad,
rumbo, fase y traza) y un resumen de tu último vuelo terminado (ruta, número
de vuelo, avión, matrícula, aerolínea, fecha, duración, distancia, tasa de
aterrizaje y nota), además de tus duelos de Crew VS. Tampoco ven lo que
apagues arriba. Al quitar a un amigo deja de verlo al instante.

## Otros servicios

SimFleet pide a otros servicios lo que te muestra. Como cualquier web, cada
uno ve tu IP y lo que se le pide; no se les envían tu nombre, tu correo ni tus
vuelos, salvo lo que se dice aquí:

- **Catálogos y sitios de descarga de addons**, entre ellos flightsim.to: lo
  que buscas y descargas. Con un torrent, quien comparte el mismo archivo ve
  también tu IP. Si inicias sesión en flightsim.to dentro de SimFleet, esa
  sesión se queda en tu PC.
- **SimBrief:** el id de piloto que indiques, para leer tu último plan de
  vuelo.
- **Meteorología y mapas:** aviationweather.gov (los aeropuertos cuyo tiempo
  ves), Esri ArcGIS, OpenStreetMap y MapLibre (la zona del mapa que miras),
  RainViewer, NOAA y EUMETSAT (imágenes meteorológicas).
- **Aeropuertos, aviones y aerolíneas:** OurAirports, OpenSky, adsbdb,
  planespotters.net, Wikipedia y Wikimedia, avs.io, Daisycon y flagcdn (el
  aeropuerto, la matrícula o la aerolínea que se muestra).
- **Lo que tienes instalado:** el foro de Navigraph (el último AIRAC),
  FSDreamTeam (el último GSX) y las webs de PMDG, Fenix, iniBuilds, TFDi
  Design y Headwind (las fotos de sus aviones).
- **GitHub:** si hay una versión nueva de SimFleet.
- **ntfy (ntfy.sh), solo si activas los avisos en el móvil:** los minutos que
  faltan y el aeropuerto de destino, o que MSFS se cerró y qué falló, en un
  canal con un nombre al azar. Nunca tu nombre, tu correo ni la matrícula. Los
  guarda unas horas para poder entregarlos. El código que escaneas abre una
  página alojada en GitHub, que no recibe el nombre del canal.
- **Discord:** el estado de tu vuelo va a la app de Discord de tu propio PC,
  que lo muestra en tu perfil. Puedes apagarlo en Ajustes.

Cada servicio tiene su propia política de privacidad.

## Conservación y borrado

Los datos de tu PC se quedan hasta que los borres o desinstales SimFleet. Los
datos del servidor se conservan mientras tu licencia esté activa. Para pedir
que se borren, o para cualquier duda sobre esta política, abre un issue en
<https://github.com/Daniiel18/SimFleet/issues> o escribe al correo de soporte
que aparece en la pantalla de inicio de sesión de Google de SimFleet.

Los cambios a esta política se publican en este archivo.
