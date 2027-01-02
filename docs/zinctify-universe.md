# Zinctify Universe

Zinctify Universe conecta servidores Zinctify independientes y de confianza (por ejemplo `zincserver` y el de un amigo,
`leoserver`) para que su gente pueda buscar y escuchar la música del otro, seguirse, escribirse, escuchar juntos y jugar a
«Adivina la canción». No se juntan cuentas, contraseñas, bases de datos ni archivos: cada servidor sigue siendo dueño de lo suyo.

Llega con Zinctify 2.0 y **viene apagado**. Hasta que un administrador lo activa, el servidor se comporta exactamente como antes
(las rutas `/fed/` responden 404 y no se crea ninguna clave).

Las reglas, en corto:

- **Emparejar nunca es automático.** Un servidor lo pide y el administrador del otro lo acepta (o lo rechaza).
- **Cada servidor tiene una identidad criptográfica.** Todas las peticiones entre servidores van firmadas, y también sus respuestas. Caducan en minutos y no se pueden repetir.
- **Cada uno manda en lo suyo.** Las cuentas y sesiones se quedan en su servidor. La música y las playlists, en el de su dueño. Las salas, en el servidor donde se crearon. Lo de otro servidor se ve y se escucha **a través del tuyo**, sin copiarlo.
- **Desconectar corta el acceso en el momento**, en los dos sentidos.
- **Tailscale sirve para encontrarse y llegar, no para autenticar.** Sin Tailscale se pone la dirección a mano; con Tailscale todo va firmado igual.
- **Las radios nunca se comparten.**

---

## 1. Uso

### 1.1 Activarlo

*Administración → Zinctify Universe → «Activar Zinctify Universe en este servidor».* La primera vez se crea la identidad del
servidor (`<datos>/universe.key`, 32 bytes, permisos 0600; nunca sale del servidor). En «Este servidor» se configura:

| Campo | Para qué |
|---|---|
| **Nombre corto** | Cómo se ve a tu gente desde otros servidores: `usuario@zincserver`. Solo minúsculas, números y guiones (1–32). Por defecto, el nombre del equipo. |
| **Nombre visible** y **descripción** | Lo que ven los demás servidores en la búsqueda y en la tarjeta del servidor. |
| **Dirección para los demás servidores** | Vacía: `http://<IP de Tailscale>:<puerto>`. Si los demás llegan por otra vía (HTTPS, otra red), escríbela aquí. |
| **Qué compartes** | La biblioteca · las playlists públicas · los perfiles · las salas públicas de «Escuchar juntos» · los números de la biblioteca. Sin la biblioteca no se comparten ni las playlists ni las salas. |
| **Aceptar solicitudes nuevas** | Apagado: los demás no pueden ni pedirlo. |
| **Opciones avanzadas** | Puertos en los que buscar servidores (siempre se prueban también el de este servidor y el 4534) y el socket de Tailscale. |

El servidor tiene que escuchar en una dirección a la que lleguen los demás (`--host 0.0.0.0` o la IP de Tailscale). Si solo
escucha en `127.0.0.1`, la página lo avisa.

### 1.2 Emparejar dos servidores

1. En uno de los dos (p. ej. zincserver), **«Buscar en mi red»**. Se leen los equipos en línea de la tailnet (API local
   de `tailscaled`, solo lectura) y en cada uno se pregunta `GET /fed/v1/info` en los puertos configurados. Salen los que tienen
   Zinctify con Universe activado. **Sin Tailscale**, escribe la dirección del otro (`http://100.64.1.2:4534`,
   `https://musica.ejemplo.com`).
2. **«Enviar solicitud»**, con una nota opcional para su administrador. Aparece en «Solicitudes enviadas».
3. El administrador del otro servidor recibe un aviso en la campana y ve la solicitud en «Solicitudes recibidas», con el
   **código de verificación** (`1234-5678-9012`). Antes de aceptar, conviene comprobar por otro medio (en persona, por teléfono)
   que los dos administradores ven el mismo código. Si coincide, nadie se ha colado en medio.
4. **«Aceptar»** o **«Rechazar»**. Al aceptar, los dos servidores pasan a «Servidores emparejados». Si los dos se lo piden a la
   vez, quedan emparejados directamente (los dos han dicho que sí).

Otras acciones en la misma página:

- retirar una solicitud enviada;
- «Comprobar» la conexión;
- «Cambiar dirección», si el otro cambia de IP o de puerto (se comprueba que en la nueva responde **el mismo** servidor);
- «Desconectar»;
- «Volver a pedir» a un servidor desconectado (tiene que aceptarlo otra vez).

Abajo está el **registro** (solicitudes, emparejamientos, errores de entrega).

### 1.3 Lo que ven los usuarios

- **Zinctify Universe** (el globo, en la barra lateral y en «Más»): los servidores emparejados, si están en línea, sus números y lo
  último de su biblioteca.
- **Búsqueda**: a tus resultados se añaden los de los servidores emparejados, con un distintivo con el nombre de su servidor. Si
  uno no contesta a tiempo, se dice.
- **Álbumes, artistas, canciones y playlists públicas** de otro servidor se abren y se escuchan como los tuyos. «Guardar copia»
  crea una playlist tuya con esas canciones. En tus playlists puedes mezclar canciones de varios servidores.
- **Personas `usuario@servidor`**: perfil, seguir, amigos y mensajes (como siempre, solo entre amigos). Si su servidor no
  responde, el mensaje queda «Pendiente» y se entrega solo cuando vuelve.
- **Escuchar juntos y Adivina la canción**: las salas públicas (y las de tus amigos) de los servidores emparejados salen en la
  lista con su servidor. También se entra con **`CÓDIGO@servidor`**.
- **Wrapped**: lo que escuchas de otro servidor cuenta en tu Wrapped (en tu servidor).
- **Ajustes → «Participar en Zinctify Universe»**: quien lo apaga deja de ser visible desde otros servidores y no usa lo de otros
  servidores. Su cuenta sigue igual en el suyo.

---

## 2. Qué se comparte y qué no

| | ¿Sale del servidor? | Cómo |
|---|---|---|
| Canciones, álbumes, artistas y portadas | Sí, si se comparte «La biblioteca» | Se ven y se escuchan a través del servidor de quien escucha. Nunca salen rutas de archivos ni la base de datos. |
| Playlists públicas | Sí, si se comparten | Siguen siendo de su servidor y desde fuera solo se leen. No salen las privadas, las colaborativas ni los mixes. |
| Perfiles, seguir, amigos | Sí, si se comparten «Los perfiles» | Cada usuario puede salirse en sus ajustes. No se ven las listas de seguidores de gente de otros servidores. |
| Mensajes directos | Sí, entre amigos | Cola con reintentos. Cada servidor guarda su copia de la conversación. |
| Salas de «Escuchar juntos» y el juego | Sí, si se comparten | Las públicas y las de amigos. La sala vive en el servidor donde se creó. |
| Números de la biblioteca | Si se comparten | Canciones, álbumes, artistas y usuarios. |
| Escuchas (Wrapped) | **No** | Cuentan solo en el servidor del que escucha. El servidor de la canción no las cuenta. |
| Radios | **Nunca** | En una sala de otro servidor, una radio sale como «no disponible» (sin su URL) y se salta. |
| Cuentas, contraseñas, sesiones, correos, claves API | **Nunca** | Cada uno entra en su propio servidor. |
| Letras, «Me gusta», papelera, «lo que suenan tus amigos» | No, para canciones de otro servidor | |

---

## 3. Diseño

### 3.1 Identidades

- **Servidor.** Tiene una clave X25519: 32 bytes aleatorios en `universe.key`. Su **ID** es la huella de la clave pública,
  `base32(SHA-256("zinctify-universe-id" ‖ pública))[:16]`, p. ej. `htks7sklxq6k263v`. El nombre corto (`zincserver`) es solo
  para personas: lo que identifica al servidor es el ID.
- **Usuario.** Se escribe `usuario@servidor`. Las personas de otros servidores se guardan en `fed_users`: solo su nombre,
  nombre visible, foto, banner y biografía. Dentro de la base de datos se usan con ID **negativo** (`-fed_users.id`) en
  `follows`, `chat_messages` y `chat_reads`. Así nunca chocan con las cuentas de aquí y no pueden iniciar sesión.
- **Contenido.** Los IDs de otro servidor son `so-<ID del servidor>.<n>` (canción), y también `al-…` (álbum), `ar-…` (artista) y
  `pl-…` (playlist). Lo propio sigue siendo `so-5`, como siempre.
  - Entre servidores, cada ID viaja tal como lo ve quien lo manda, y el que lo recibe lo traduce: la `so-5` de leoserver es
    `so-<id de leo>.5` en zincserver, y `so-<id de zinc>.7` llega a zincserver como su `so-7`.
  - Una canción de otro servidor en una playlist o en el historial se guarda en `fed_refs`: título, artista, álbum y duración,
    nunca el audio. Se referencia con ID negativo en `playlist_songs` y `plays`.

### 3.2 Quién manda en qué

| | Servidor con la autoridad |
|---|---|
| Cuenta, contraseña, sesión, ajustes | El de la persona. |
| Canción, álbum, artista | Donde está el archivo. El servidor de quien escucha hace de intermediario firmado. |
| Playlist | El de su dueño. «Guardar copia» crea una playlist nueva, del que la guarda. |
| Canción de otro servidor dentro de tu playlist | Tu playlist guarda la referencia. Si su servidor no está o ya no la tiene, sigue en la playlist, marcada «no disponible», y vuelve cuando vuelva. Al abrir la playlist se revisan las referencias de más de un día. |
| Sala de «Escuchar juntos» | Donde se creó: cola, reproducción, anfitrión, permisos y chat. Los de fuera mandan sus acciones a través de su servidor. Si se desconectan, se quedan fuera de la sala como cualquier otro miembro (15 s sin noticias) y pueden volver a entrar. |
| «Adivina la canción» | El servidor de la sala: elige las canciones (de su biblioteca o de sus playlists públicas), sirve los clips y puntúa. El resultado de cada jugador de fuera se manda a su servidor (cola de avisos) para sus estadísticas. |
| Escuchas y Wrapped | El de quien escucha. |
| Mensajes | Cada servidor guarda su copia. |

### 3.3 Cómo viaja cada cosa

1. **Peticiones firmadas** (buscar, abrir un álbum o un perfil, acciones en una sala…). El navegador habla con su servidor y
   su servidor con el otro. Solo la lista de salas de cada servidor se guarda 4 s en memoria, para no preguntar en cada
   refresco.
2. **Cola de avisos** (`fed_outbox`): lo que tiene que llegar aunque el otro esté apagado (seguir, mensajes, resultados del
   juego, aceptar o deshacer el emparejamiento).
   - Cada aviso tiene un ID único (`eid`) y se entregan en orden, en lotes de hasta 50.
   - Se reintenta con esperas crecientes (5 s × 2ⁿ, como mucho 15 min) y se descarta a los 14 días.
   - El que recibe apunta los IDs en `fed_inbox` durante 30 días. Si un aviso llega dos veces por un reintento, cuenta una.
   - En el chat, un mensaje está «Pendiente» hasta que llega y «No entregado» (con el motivo) si se descarta.
3. **Empujones** (`push`): avisos efímeros del tipo «algo ha cambiado en la sala X». Si se pierden no pasa nada, porque la web
   vuelve a preguntar sola.
4. **Audio e imágenes**. El servidor de quien escucha pide el audio al otro y lo va pasando sin guardarlo. Se reenvía `Range`,
   así que se puede saltar dentro de la canción. Como mucho hay 24 audios a la vez por servidor.

Un hilo de fondo entrega la cola cada 5 s, o enseguida si hay algo nuevo. Cada minuto comprueba que los emparejados siguen ahí
(`ping`), y de paso actualiza su nombre, su versión y lo que comparten. Sin respuesta en 150 s, un servidor sale «sin conexión».

### 3.4 Escuchas, reintentos y duplicados

- La web manda cada escucha con su `eid` (`plays.eid`, con índice único) y, si falla, la reintenta más tarde desde una cola local
  (`zinctify.scrobq`). Una escucha repetida cuenta una sola vez.
- Las escuchas de canciones de otro servidor solo se aceptan si ese servidor está emparejado. Se guardan con los datos de la
  canción para el Wrapped. El «Escuchando ahora» de una canción de otro servidor no se anuncia.

---

## 4. Protocolo `/fed/v1/`

### 4.1 Firma y autenticación mutua

Cada pareja de servidores comparte un secreto que solo pueden calcular ellos dos (X25519 + HKDF-SHA256 de un paso):

```
s = X25519(mi privada, su pública)
k = HMAC-SHA256( HMAC-SHA256("zinctify-universe-v1", s),  "zu-mac" ‖ pública menor ‖ pública mayor ‖ 0x01 )
```

Cada petición lleva estas cabeceras:

| Cabecera | |
|---|---|
| `X-Zu-From`, `X-Zu-To` | IDs de los dos servidores |
| `X-Zu-Ts` | Hora Unix |
| `X-Zu-Nonce` | 16–64 caracteres aleatorios |
| `X-Zu-Proto` | Versión del protocolo |
| `X-Zu-Sig` | `base64url(HMAC-SHA256(k, "ZU1⏎método⏎ruta?consulta⏎from⏎to⏎ts⏎nonce⏎sha256(cuerpo)"))` |

La respuesta también va firmada, en `X-Zu-Sig`:

- JSON: `"ZU1R⏎nonce⏎estado⏎sha256(cuerpo)"`.
- Audio e imágenes: `"ZU1S⏎nonce⏎estado⏎Content-Type"`. El cuerpo binario no entra en la firma (ver §7).

Si una respuesta no trae una firma válida, se descarta.

Una petición se rechaza con 401 en estos casos:

- la firma no cuadra;
- la hora se aleja más de 300 s o es anterior al arranque del servidor;
- el nonce ya se ha usado (se recuerdan 10 min).

Las peticiones salientes no siguen redirecciones, no usan el proxy del sistema y no aceptan respuestas de más de 24 MB.

**Código de verificación:** `SHA-256("zu-verify" ‖ pública menor ‖ pública mayor)`, reducido a 12 cifras. Es el mismo en los dos
servidores solo si cada uno tiene la clave pública auténtica del otro.

### 4.2 Rutas

| Ruta | Quién puede | Qué hace |
|---|---|---|
| `GET info` | Cualquiera (1/s por IP, ráfagas de 60) | ID, clave pública, nombre, versión, protocolo, qué comparte, si acepta solicitudes y números |
| `POST pair/request` | Cualquiera, firmada con la clave que presenta (10/hora por IP) | Solicitud. Queda pendiente; como mucho 20 pendientes. |
| `POST pair/accept` · `pair/reject` · `pair/cancel` · `unpair` | La otra parte | Aceptar, rechazar, retirar, deshacer |
| `POST ping` | Emparejado | Datos al día de los dos |
| `POST events` | Emparejado | Cola de avisos (`follow`, `chat`, `game_result`). Responde `{done, failed}`. |
| `POST push` | Emparejado | Empujones de salas |
| `POST search` · `album` · `artist` · `artist_page` · `song` · `songs` · `playlist` · `overview` | Emparejado, si se comparte la biblioteca o las playlists | Biblioteca y playlists públicas |
| `GET stream` · `cover` | Emparejado, si se comparte la biblioteca | Audio y portadas |
| `POST profile` · `GET image` | Emparejado, si se comparten los perfiles | Perfil, foto y banner (si esa persona no se ha salido) |
| `POST room` · `rooms` · `GET gameclip` | Emparejado, si se comparten las salas | Acciones en una sala (`join`, `leave`, `state`, `chat`, `settings`, `perms`, `host`, `game`, `control`), lista de salas y clip del juego |

Todas las rutas de datos tienen un límite de 60 peticiones/s por servidor (ráfagas de 600). Las rutas del servidor dueño solo
aceptan IDs propios: nunca se reenvía nada a un tercer servidor.

### 4.3 Errores

| Estado | Significado |
|---|---|
| 401 | Sin firma, firma no válida, hora no válida o petición repetida |
| 403 | No emparejado. Con `"code": "unpaired"` si está desconectado o rechazado: el que lo recibe (firmado) deja de considerarse emparejado. |
| 404 | No existe, o Universe está apagado |
| 429 | Demasiadas peticiones |
| 502 | Respuesta del otro servidor sin firma válida |

Los mensajes de error se traducen al inglés si el cliente lo pide.

### 4.4 Versiones y compatibilidad entre servidores

- `info` anuncia `proto` y `minProto` (ahora 1 y 1). Dos servidores hablan si sus rangos se solapan. Si no, al emparejar se
  explica que hay que actualizar.
- `features` dice qué comparte cada servidor: `library`, `stream`, `playlists`, `users`, `chat`, `rooms`, `quiz`.
- Un aviso de tipo desconocido (de una versión más nueva) se da por recibido, para no atascar la cola.

---

## 5. Seguridad

**Modelo de confianza.**

- Un servidor emparejado es de confianza **solo para sus propios usuarios**. Puede actuar en nombre de `alguien@suservidor`,
  porque es quien lo autentica, pero nunca en nombre de usuarios de este servidor ni de un tercero.
- Cada acción se autoriza aquí con las mismas reglas que para un usuario local: amistad para los mensajes, visibilidad de
  playlists y salas, permisos y anfitrión de la sala, etc.
- Un servidor **no** emparejado solo puede leer `info` y mandar una solicitud.

**Medidas.**

- Identidad criptográfica por servidor y autenticación mutua en cada petición y cada respuesta (ECDH X25519 + HMAC-SHA256).
- Código de verificación para detectar un intermediario al emparejar.
- Tokens de vida limitada: cada firma vale 5 minutos y un solo uso (nonce).
- Autorización en cada petición: estado del emparejamiento, lo que comparte el servidor, la opción de cada usuario y las reglas
  de siempre.
- **Revocación inmediata.** «Desconectar» corta al momento en este servidor y avisa al otro (con reintentos). Desde ese momento,
  cualquier petición del servidor desconectado recibe `403 unpaired`, y lo suyo sale como «no disponible».
- Validación de entradas: IDs con formato estricto, nombres, tamaños y número de elementos acotados.
- Límites de tasa (§4.2).
- Nunca se mandan rutas de archivos, la base de datos, correos, claves API, sesiones, `universe.key` ni URLs de radios.
- Registro de diagnóstico en *Administración → Zinctify Universe* y en el registro del servidor.

**Privacidad: qué sabe el otro servidor de ti.**

- Cuando buscas, abres álbumes, artistas, playlists o perfiles y cuando escuchas, el otro servidor solo sabe que pregunta tu
  servidor, no quién.
- Sabe tu nombre (y tu nombre visible, foto y biografía, si no te has salido) en estos casos:
  - cuando sigues a alguien de allí o le escribes;
  - cuando entras en una de sus salas o juegas en ella;
  - cuando miras su lista de salas, para poder enseñarte también las de tus amigos.
- Quien apaga «Participar en Zinctify Universe» no aparece en búsquedas ni perfiles de otros servidores, y su foto no se sirve
  fuera.

---

## 6. Base de datos y migraciones

### 6.1 Lo nuevo

| | |
|---|---|
| `fed_peers` | Servidores emparejados o con una solicitud a medias (`outgoing`, `incoming`, `active`, `rejected`, `revoked`) |
| `fed_users` | Personas de otros servidores con las que alguien de aquí se relaciona |
| `fed_refs` | Datos de canciones de otros servidores que están en playlists o en el historial (`gone = 1`: su servidor ya no la tiene) |
| `fed_outbox` / `fed_inbox` | Cola de avisos salientes e IDs de avisos recibidos (anti-duplicados) |
| `fed_log` | Registro que se ve en Administración |
| `plays.eid` | Columna nueva más índice único parcial `plays_eid`: ID de cada escucha |
| `settings` | `fed_enabled`, `fed_name`, `fed_title`, `fed_desc`, `fed_endpoint`, `fed_accept`, `fed_share` (JSON), `fed_ports`, `fed_ts_socket` |
| Preferencia `universe` | En las preferencias de cada usuario (por defecto, sí) |
| `universe.key` | Clave privada del servidor, en la carpeta de datos |

### 6.2 Migración

Se hace sola al arrancar y **solo añade** (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE … ADD COLUMN`). No cambia ni borra nada
de lo que ya había y se puede repetir las veces que haga falta. Una instalación 1.9.0 que se actualiza queda con Universe
apagado, sin clave y sin ningún cambio de comportamiento.

### 6.3 Desactivar y revertir

- **Desactivar** (sin perder nada): *Administración → Zinctify Universe*, quitar «Activar…». `/fed/` pasa a responder 404 y no
  sale nada. Al reactivarlo se conserva la misma identidad y los mismos emparejamientos.
- **Desconectar un servidor**: deja de compartirse todo con él al momento. Las conversaciones y las playlists se quedan; lo suyo,
  como «no disponible».
- **Quitarlo del todo**: con el servidor **parado** y después de copiar `zinctify.db`, ejecutar lo siguiente
  (`sqlite3 zinctify.db < quitar-universe.sql`; `json_extract` necesita SQLite ≥ 3.38 o JSON1):

```sql
-- Se pierde: los seguimientos y conversaciones con gente de otros servidores, las canciones de otros servidores de las
-- playlists, lo escuchado de otros servidores (deja de contar en el Wrapped) y las partidas jugadas con ellos.
BEGIN;
DELETE FROM play_artists WHERE play_id IN (SELECT id FROM plays WHERE song_id < 0);
DELETE FROM plays WHERE song_id < 0;
DELETE FROM playlist_songs WHERE song_id < 0;
DELETE FROM follows WHERE follower_id < 0 OR followed_id < 0;
DELETE FROM chat_messages WHERE sender_id < 0 OR recipient_id < 0;
DELETE FROM chat_reads WHERE user_id < 0 OR other_id < 0;
DELETE FROM notifications WHERE kind = 'universe' OR json_extract(data, '$.username') LIKE '%@%';
DELETE FROM game_results WHERE user LIKE '%@%' OR game_id LIKE '%:%';
DROP TABLE IF EXISTS fed_peers;
DROP TABLE IF EXISTS fed_users;
DROP TABLE IF EXISTS fed_refs;
DROP TABLE IF EXISTS fed_outbox;
DROP TABLE IF EXISTS fed_inbox;
DROP TABLE IF EXISTS fed_log;
DELETE FROM settings WHERE name LIKE 'fed\_%' ESCAPE '\';
DROP INDEX IF EXISTS plays_eid;
COMMIT;
```

La columna `plays.eid` puede quedarse, porque 1.9.0 no la usa. Con SQLite ≥ 3.35 también se puede quitar con
`ALTER TABLE plays DROP COLUMN eid;`. Borrar `universe.key` cambia la identidad del servidor, y los demás tendrían que volver a
emparejarse.

**Volver a 1.9.0.** Comprobado con el `zinctify-server-1.9.0.zip` de `release/` sobre una base de datos con datos de Universe:

- arranca y responde sin errores aunque no se haga la limpieza, porque ignora las tablas nuevas y las filas con IDs negativos
  (solo queda algún resto visual, como una escucha de otro servidor en «Recientes»);
- después del SQL de arriba queda limpia;
- la versión actual vuelve a migrarla sin problemas.

### 6.4 Compatibilidad con la app de Android y la API Subsonic

- La API Subsonic no cambia. Los IDs de otro servidor son cadenas (`so-<id>.<n>`) y solo aparecen si un usuario mete canciones
  de otro servidor en sus playlists. La app puede reproducirlas: `stream` y `getCoverArt` las sirven a través del servidor, y
  `scrobble` las cuenta en el Wrapped.
- Los avisos nuevos de tipo `universe` llevan también `message` con el texto ya escrito (en español, o en inglés si el cliente lo
  pide), para los clientes que no conocen ese tipo de aviso.

---

## 7. Limitaciones conocidas

- **Cifrado del transporte.** La firma garantiza quién habla y que nada se ha cambiado, pero no oculta el contenido. Dentro de
  Tailscale el tráfico ya va cifrado (WireGuard); fuera de Tailscale, usa HTTPS.
- **El cuerpo del audio y de las imágenes no va firmado** (sí el estado y el tipo). Un intermediario en la red podría cambiar el
  sonido, pero no los datos ni la identidad de nadie. Con Tailscale o HTTPS no hay intermediario posible.
- **X25519 está en Python puro** (solo biblioteca estándar, verificado con los vectores de la RFC 7748) **y no es de tiempo
  constante.** La clave solo se usa para calcular un secreto por servidor emparejado, que se guarda en memoria. En una red de
  confianza el riesgo es bajo, pero es una limitación.
- Los **nombres cortos** solo se comprueban por parejas: dos servidores que no se conocen pueden llamarse igual. Lo que no se
  admite es emparejarse con dos servidores del mismo nombre.
- Un **proxy inverso** delante de Zinctify no debe reescribir `/fed/` ni quitar las cabeceras `X-Zu-*`. Los relojes tienen que
  estar en hora (±5 min).
- **No se federan**:
  - las radios;
  - los mixes;
  - las playlists colaborativas (o privadas);
  - las listas de seguidores de gente de otros servidores;
  - «lo que suenan tus amigos» con canciones de otro servidor;
  - letras, «Me gusta» y papelera de canciones de otro servidor;
  - los avisos de «playlist nueva» de alguien de otro servidor.
- **No hay reenvío a terceros**: si A está emparejado con B y B con C, A no ve lo de C. Se empareja cada pareja.
- En una sala de otro servidor, **el juego** usa la biblioteca de ese servidor o sus playlists públicas.
- Los textos del registro y los motivos de «No entregado» guardados se escriben en español.

---

## 8. Diagnóstico

| Síntoma | Causa probable |
|---|---|
| «Ahí no responde un servidor Zinctify con Universe activado» | La dirección o el puerto no son correctos, el otro tiene Universe apagado o solo escucha en 127.0.0.1. |
| «La hora de la petición no es válida (¿relojes desajustados?)» | Los relojes se diferencian en más de 5 minutos (activa NTP). |
| «La respuesta de X no está firmada correctamente» | Algo en medio (un proxy) cambia las respuestas, o en esa dirección ya responde otro servidor. |
| «En esa dirección ahora responde otro servidor» | Al cambiar la dirección, ahí hay un servidor con otra identidad. |
| Un servidor sale «sin conexión» | 150 s sin respuesta. Los avisos esperan en la cola y se entregan al volver. |
| Un mensaje «No entregado» | El otro servidor lo ha rechazado (ya no sois amigos o se ha salido de Universe), o no se ha podido entregar en 14 días. |

---

## 9. Pruebas

Se levantan tres servidores de verdad en `127.0.0.1` (zincserver con una copia de una biblioteca real, leoserver con canciones
sintéticas y un tercero sin música) y un `tailscaled` falso que responde a la API local.

- **Batería federada (200 comprobaciones).** Cubre:
  - criptografía (vectores de la RFC 7748 y comparación con la biblioteca `cryptography`);
  - configuración y descubrimiento por Tailscale;
  - emparejamiento: solicitud, aceptar, rechazar, retirar, choques de nombre y no aceptar solicitudes;
  - versiones incompatibles;
  - seguridad: sin firma, firma falsa, petición repetida, hora desajustada, intermediario que altera respuestas y reenvío a un
    tercer servidor;
  - biblioteca y streaming;
  - playlists mixtas y canciones no disponibles;
  - perfiles, seguir, amigos y mensajes (incluido con el otro servidor caído y su reenvío);
  - errores de autorización;
  - salas entre servidores con reconexión, y el juego completo con jugadores de los dos servidores;
  - Wrapped con escuchas repetidas;
  - desconexión y revocación, y que las radios no salen.
- **Regresión.** API web y Subsonic (52 comprobaciones) y tiempo real (14), con Universe apagado y encendido.
- **Interfaz con Firefox sin ventana.** La aplicación completa (18 en escritorio y 18 en móvil) y Universe: 21 desde zincserver,
  17 desde leoserver y 9 en móvil. Incluye que suene una canción del otro servidor, que una sala de zincserver se vea y suene
  desde leoserver y que no haya errores en la consola.
- **Vuelta atrás.** 1.9.0 sobre una base de datos con datos de Universe, el SQL de §6.3 y la nueva migración.
