# Play Console — Data safety y borrado de cuenta (Wildlife Collection 2.4.0, con guardado en la nube)

> Notas internas, **no se publican**: `_redirects` manda `/docs/*` a la portada, porque
> Cloudflare Pages sirve la raíz del repo. El repo es público en GitHub, así que esto se
> puede leer allí; no pongas nada que no pueda ser público.

La release 2.4.0 añade el inicio de sesión con Google Play Games (PR
adrianrnieto/Wildlifecollection#768, `@capacitor-firebase/authentication` 8.3.0). Crea un
usuario de Firebase Auth con un `uid` seudónimo y el nombre de jugador de Play Games, lo
enseña en **Ajustes › Cuenta** ("Conectado como …") y permite borrarlo con **Borrar cuenta
en la nube**. Desde la fase 3 (PR
adrianrnieto/Wildlifecollection#790, `docs/architecture/cloud-save.md`) la partida
también se sube a Firestore mientras el jugador está conectado. Las dos fases salen en
**una misma release** (detrás de `VITE_CLOUD_AUTH`), así que **Data safety se rellena una
sola vez con todo lo de abajo, §1 y §4 juntos**.

Fuentes: en Wildlifecollection, `docs/architecture/cloud-identity.md`, `src/cloud/auth.ts`,
`src/cloud/identity.ts`, `docs/architecture/analytics.md` y
`docs/design/cloud-save-firestore.md` (rama `feat/cloud-auth-phase2`), además de
la [guía de Firebase para Data safety](https://firebase.google.com/docs/android/play-data-disclosure).

Todo esto se rellena **a mano** en Play Console › Contenido de la app (*App content*) ›
Seguridad de los datos (*Data safety*), y tiene que estar enviado y aprobado **antes** de
publicar 2.4.0. Los nombres de los campos van como aparecen en la consola en inglés; en
español pueden cambiar un poco.

Actualizado el 26 oct 2026 para la fase 3 (guardado en Firestore), y el 28 oct 2026 para
la clasificación (§5); 11 nov 2026: puntos y perfil (§5).

Decisiones tomadas (22 oct 2026): las páginas legales siguen solo en inglés (Play no
exige otro idioma); la cuenta se guarda hasta que el jugador la borra, sin caducidad por
inactividad.

---

## 1. Lo que cambia con 2.4.0

### Recopilación y seguridad (preguntas generales)

| Pregunta | Antes | 2.4.0 |
|---|---|---|
| Does your app collect or share any of the required user data types? | Yes | Yes (sin cambios) |
| Is all of the user data collected by your app encrypted in transit? | Yes | **Yes**: Firebase Auth va por HTTPS ("Firebase encrypts the data in transit using HTTPS", según la guía de Firebase) |
| Which of the following methods of account creation does your app support? | (ninguno, la app no tenía cuentas) | **OAuth** / inicio de sesión con un proveedor externo (Google Play Games). No hay usuario y contraseña propios |
| Delete account URL | — | **`https://maraversegames.com/delete-data#account`** (ver §3) |
| Do you provide a way for users to request that some or all of their data is deleted, without requiring them to delete their account? | Yes, si ya estaba declarado (borrado de analítica por email con el data ID) | **Yes**: la analítica se sigue pudiendo borrar por email con el data ID sin borrar la cuenta. URL opcional: `https://maraversegames.com/delete-data` |

### Tipos de dato nuevos

| Categoría › tipo | Collected | Shared | ¿Efímero? | ¿Obligatorio u opcional? | Finalidades |
|---|---|---|---|---|---|
| **Personal info › User IDs** | **Yes**: el `uid` de Firebase Auth | **No** | No | **Optional**: los usuarios eligen si se recoge | **App functionality**, **Account management** |
| **Personal info › Name** | **Yes**: el nombre de jugador de Play Games (Play define *Name* como "first or last name, or nickname", y un nombre de jugador es un apodo) | **No** | No | **Optional** | **App functionality**, **Account management** |

Por qué cada respuesta:

- **Shared = No.** Firebase/Google procesa los datos por cuenta nuestra como proveedor de
  servicio, y Play no cuenta como "compartir" una transferencia a un proveedor que trata
  los datos en nombre del desarrollador. No se envían a nadie más.
- **Optional.** El selector de cuenta sale al arrancar, pero si el jugador lo cierra, lo
  rechaza o falla, sigue jugando y la app no vuelve a preguntar sola. El bloqueo
  (`cloud_signin_required`) sale **apagado** (`0`). **Si alguna vez se pone a `1`, hay que
  cambiar estos dos tipos a *Required* y reenviar Data safety antes de activarlo.**
- **Finalidad.** Enseñar "Conectado como …" y ligar el guardado en la nube (§4) al jugador. En 2.4.0 el `uid` no iba a Analytics ni a Sentry. **Desde 2.5.0 sí va a Analytics, hasheado: ver §6.** **Desde la release de Wildlifecollection#832 va también a Sentry, tal cual: ver §7.** Sigue sin ir a anuncios.
- **Email: no lo recibimos, no se declara.** El inicio de sesión actual es
  `PlayGamesAuthPlugin.java` (Play Games v2): `requestServerSideAccess(webClientId, false)`
  sin ningún scope extra, así que no pide el email a Google y la cuenta de Firebase no lo
  tiene. La app tampoco lo lee (`toUser` en `src/cloud/auth.ts` se queda solo con `uid` y
  `displayName`). La política (§2.6) y `delete-data.html` dicen "we do not receive your
  email address". Si alguna vez se vuelve a pedir el email (otro plugin, un scope
  nuevo), hay que añadir **Personal info › Email address** con las mismas respuestas que
  User IDs y cambiar la política.
- **Teléfono y foto:** no se declaran.
- **La IP que Firebase Auth recoge al iniciar sesión** para evitar abusos no tiene tipo
  propio en Data safety y no se usa para sacar la ubicación, así que no cambia
  *Location*. Está explicada en la política de privacidad (§2.6).
- **El progreso de juego sí se declara ahora:** ver §4.

---

## 2. Lo que ya estaba declarado (debería seguir igual)

No tengo acceso a Play Console. Esto es lo que **debería** estar declarado según la
política de privacidad y los SDK que la app lleva hoy. **Compáralo con lo que hay
guardado en la consola** y corrige lo que no coincida. Ninguna de estas filas cambia con
2.4.0.

| Categoría › tipo | Collected / Shared | Opcional | Finalidad | SDK |
|---|---|---|---|---|
| App activity › App interactions | Collected | Required* | Analytics | Google Analytics for Firebase. Los eventos `cloud_signin_*` y `cloud_account_deleted` de 2.4.0 entran aquí |
| App info and performance › Crash logs | Collected | Required* | Analytics (diagnóstico) | Sentry |
| App info and performance › Diagnostics | Collected | Required* | Analytics | Sentry, Firebase |
| Device or other IDs | Collected; **Shared** para anuncios | Required* | Advertising or marketing, Analytics, Fraud prevention (según lo que ya declaraste) | AdMob (advertising ID), Firebase (app instance ID) |

\* Si hoy está como opcional, déjalo como está: esta release no cambia eso.

Dudas que ya existían y que esta release no toca: si la ubicación aproximada que GA4
deduce de la IP se declara o no, y qué finalidades exactas tiene AdMob. Sigue
[la guía de AdMob](https://support.google.com/admob/answer/10457950) y
[la de Analytics](https://support.google.com/analytics/answer/11582702).

---

## 3. URL de borrado de cuenta

- **Campo:** Play Console › App content › Data safety › *Delete account URL* (en la
  sección de creación de cuentas). Si la consola lo pide en otra pantalla (*App content ›
  Data deletion*), es el mismo valor.
- **Valor:** `https://maraversegames.com/delete-data#account`. Cloudflare Pages sirve
  `delete-data.html` también en `/delete-data`. Comprueba que la URL responde **después**
  de mergear y desplegar este PR, no antes.
- **Lo que pide Play y dónde lo cumple la página:**
  - Nombra la app y el desarrollador tal como aparecen en la ficha ("Wildlife Collection
    by Maraverse Games").
  - Da los pasos dentro de la app (Ajustes › Cuenta › Borrar cuenta en la nube).
  - Ofrece una vía **sin la app y sin reinstalarla**: un email a
    support@maraversegames.com con el nombre de jugador de Play Games.
  - Dice qué se borra (la cuenta de Firebase: `uid`, nombre, vínculo con Play Games, y la partida en la nube con sus copias), qué
    se queda (la partida del dispositivo, la cuenta de Google) y en qué plazo (al momento
    en Firebase, y en menos de un mes si se pide por email).

### Cómo atender una petición por email (proceso interno)

La consola de Firebase **no busca usuarios por nombre visible** (solo por `uid`, email o
teléfono), y un usuario de Play Games no tiene email. Por eso:

1. `firebase auth:export users.json --project wildlife-collection` y busca el
   `displayName` que te ha dado el jugador.
2. Pega ese `uid` en el buscador de Firebase › Authentication › Users y borra el usuario.
   **Primero el usuario**: así el móvil ya no puede renovar su token.
3. **Borra también la partida y la entrada de la clasificación** en Firebase › Firestore:
   los documentos con ese `uid` como id en `saves`, `saves_daily`, `saves_weekly` y
   `xp_ranking` (la consola de administrador puede
   borrarlos aunque las reglas solo dejen al propietario hacerlo desde la app).
4. **Vuelve a mirar pasada al menos una hora** y borra cualquiera de esos documentos que
   haya reaparecido. Si el jugador sigue conectado en un móvil, su token de Firebase vale
   hasta una hora después de borrar el usuario (las reglas de Firestore no comprueban si
   se ha revocado) y la app puede volver a subir la partida en ese tiempo.
5. Si te manda también el data ID, borra la analítica como hasta ahora.
6. Contesta en menos de un mes, después del paso 4. Borra el `users.json` exportado.

Si dos cuentas tienen el mismo nombre, pregunta algo antes de borrar: el país aproximado,
la fecha en que empezó a jugar, etc.

---

## 4. Guardado en la nube (fase 3, Firestore)

Qué sube la app (`docs/architecture/cloud-save.md`): un documento `saves/{uid}` con la
partida entera (sobre firmado del export, gzip + base64), un `summary` en claro (cartas,
XP, monedas, packs abiertos, **nombre de perfil** y avatar, puntos de quiz), la versión de
formato y de app, la hora del servidor y un id aleatorio de instalación. Además una copia
diaria y otra semanal (`saves_daily`, `saves_weekly`). El nombre de Play Games solo llega a
Firestore como nombre de perfil: al conectarse sin haber elegido nombre, la app lo toma como
nombre de perfil (`adoptCloudDisplayName`). Se sube solo, sin opt-in aparte, mientras haya sesión.

| Categoría › tipo | Collected | Shared | ¿Efímero? | ¿Obligatorio u opcional? | Finalidades |
|---|---|---|---|---|---|
| **App activity › Other actions** (o *Other user-generated content*; Play no tiene un tipo "game progress", elige el que mejor encaje al rellenarlo) | **Yes**: progreso del juego | **No** | No | **Optional** (solo si el jugador se conecta) | **App functionality** |
| **Personal info › User IDs** (ya añadido en §1) | Yes | No | No | Optional | App functionality, Account management |
| **Personal info › Name** (ya añadido en §1) | Yes: ahora cubre también el **nombre de perfil** que el jugador escribe en el juego, además del nombre de Play Games | No | No | Optional | App functionality, Account management |

- **Shared = No**: Google/Firebase lo trata como proveedor de servicio; no hay otro destinatario.
- **Cifrado en tránsito:** Sí (Firestore va por HTTPS/gRPC con TLS). El payload no está
  cifrado por nosotros, solo comprimido: no lo describas como "cifrado de extremo a extremo".
- **Retención / borrado:** hasta que el jugador borra la cuenta; sin TTL ni caducidad por
  inactividad. *Borrar cuenta en la nube* **borra primero** la partida y sus copias diaria
  y semanal (`deleteCloudData`, un batch) y **después** el usuario de Auth; si lo primero
  falla, no se borra la cuenta. Por tanto la respuesta a "¿puede el usuario pedir el
  borrado?" sigue siendo Sí y la URL de borrado (§3) cubre también la partida.
- Si `cloud_signin_required` pasa a `1`, User IDs, Name y el progreso pasan a *Required*
  (reenviar Data safety antes de activarlo).

---

## 5. Clasificación (Wildlifecollection#802)

Un documento público por jugador con sesión, `xp_ranking/{uid}` = `{ name, cards, xp,
avatar, updatedAt }` (`docs/architecture/xp-leaderboard.md`): nombre de perfil (máx. 24),
cartas coleccionadas (especies + variantes), XP total, avatar como código `a<speciesId>[.<variantId>]` y hora del
servidor. Se escribe solo, sin opt-in aparte, como mucho cada hora y solo si algo cambió.
**Cualquier jugador con sesión puede leer todas las entradas** (las reglas no filtran
campos), así que la XP y la hora también son legibles aunque la app no las enseñe. *Borrar
cuenta en la nube* la borra en el mismo batch que la partida.

| Categoría › tipo | Collected | Shared | ¿Efímero? | ¿Obligatorio u opcional? | Finalidades |
|---|---|---|---|---|---|
| **Personal info › Name** (ya en §1/§4) | Yes: ahora también es **visible para otros jugadores** | **Decídelo tú** (ver abajo) | No | Optional | App functionality |
| **App activity › Other actions** (ya en §4) | Yes: cartas, XP y avatar entran en la entrada pública | Igual que Name | No | Optional | App functionality |

- **¿"Shared"?** Play llama *sharing* a transferir datos a un tercero, y exime lo que el
  usuario inicia esperando que se comparta. Aquí la entrada se publica sola al iniciar
  sesión, sin un paso propio, así que la exención no encaja limpiamente. Lo conservador
  es marcar **Shared = Yes** para Name y Other actions con finalidad *App functionality*;
  lo que dice la política (§2.8) vale para las dos respuestas.
- **Actualización 11 nov 2026 (puntos y perfil, Wildlifecollection#863/#867/#869):** la entrada
  pasa a llevar, además, `points` (lo que vale la colección) y campos de perfil que otro
  jugador ve al tocar la fila: nivel, trofeos (ids de colecciones completadas), brillantes,
  variantes, favoritas, sobres abiertos, aciertos/preguntas/mejor racha de Wild Trivia, mes de
  inicio y `quiet` (el interruptor «Ocultar mi actividad»). Todo son números, sin texto libre.
  **No hay tipo de dato nuevo en Data safety:** sigue siendo *App activity › Other actions*
  (y *Name*) con las mismas respuestas que arriba; solo comprueba que lo que declaraste ahí
  cubre «progreso y estadísticas de juego visibles para otros jugadores». La política (§2.8)
  ya lo dice.
- **Denuncias:** llegan a support@maraversegames.com. Un nombre se corrige o se borra a mano
  en Firebase › Firestore › `xp_ranking` › documento del `uid`.

Región de Firestore: el diseño pide `eur3` (o una región europea única) y es irreversible,
pero el código no la fija; **confirma en Firebase › Firestore que es europea** (la política
dice "located in the European Union").

---

## 6. Analítica con identificador de usuario (Wildlifecollection#801, 2.5.0)

Cada evento de GA4 de un jugador con sesión lleva un `user_id` = `SHA-256('wlc-ga4:' + uid)`
(`src/analytics/index.ts`, `docs/architecture/analytics.md`). Nunca el `uid`. Sin sesión, o
tras *Borrar cuenta en la nube*, no se manda. Sirve para reconocer al mismo jugador entre
dispositivos y reinstalaciones.

| Categoría › tipo | Collected | Shared | ¿Efímero? | ¿Obligatorio u opcional? | Finalidades |
|---|---|---|---|---|---|
| **Personal info › User IDs** (ya en §1) | Yes: ahora también es el identificador hasheado que acompaña a los eventos de GA4 | **No** (Google lo trata como proveedor de servicio) | No | Optional (solo si el jugador se conecta) | App functionality, Account management, **Analytics** (añadir esta) |

- **Lo único que cambia en la consola** es añadir la finalidad **Analytics** a *User IDs*.
  *App activity › App interactions* ya la tiene.
- **GA4, fuera de Play:** Admin › Identidad de informes = *Combinada*, para que el `user_id`
  se use de verdad.
- **Política:** `privacy.html` §2.1 lo explica desde esta release.

---

## 7. Diagnóstico de errores con identificador de usuario (Wildlifecollection#832)

Cada evento de Sentry de un jugador con sesión lleva una etiqueta `uid` con el **uid de Firebase
tal cual** (no el hash de GA4): es el id de sus documentos en Firestore, y sirve para leer un
error al lado de su guardado y de su entrada del ranking (`setSentryPlayerId` en
`src/monitoring/sentry.ts`, `docs/architecture/monitoring.md`). Sin sesión, o tras *Borrar
cuenta en la nube*, no se manda. Conocer el `uid` no da acceso a nada: las reglas de
Firestore exigen estar autenticado como ese usuario.

| Categoría › tipo | Collected | Shared | ¿Efímero? | ¿Obligatorio u opcional? | Finalidades |
|---|---|---|---|---|---|
| **Personal info › User IDs** (ya en §1 y §6) | Yes: ahora también acompaña a los informes de error de Sentry | **No** (Sentry procesa como proveedor de servicio) | No | Optional (solo si el jugador se conecta) | App functionality, Account management, Analytics |

- **En la consola no cambia nada:** la finalidad **Analytics** ya está marcada en *User IDs*
  desde §6, y su definición en Play incluye «diagnosticar y solucionar errores o bloqueos».
- **Política:** `privacy.html` §2.3 lo explica desde esta release.
