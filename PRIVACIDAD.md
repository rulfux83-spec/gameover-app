# Política de privacidad de Game Over App

Última actualización: 03/12/2026

Game Over App es una aplicación de escritorio para Windows creada por **rulink007** para pilotos de simracing (iRacing, Assetto Corsa, Automobilista 2 y Assetto Corsa EVO). Esta política explica qué datos usa la app, para qué y dónde quedan.

**Resumen:** la app trabaja en tu PC. No tiene publicidad ni analítica, no vende datos y el desarrollador no recibe tu telemetría ni tus conversaciones. Solo se envían datos a otros servicios cuando tú usas una función que los necesita (lo explicamos abajo). En la versión gratuita, tus récords de vuelta y el resumen de tus carreras se publican en el Discord de Game Over.

## 1. Datos que se quedan en tu PC

- **Telemetría y sesiones de iRacing, Assetto Corsa, Automobilista 2 y Assetto Corsa EVO:** la app lee la telemetría que iRacing deja en tu PC (SDK oficial y archivos .ibt) y la memoria compartida y los archivos de los demás simuladores, y guarda tus sesiones, informes, setups y la memoria de KITT en tu carpeta de datos (`%LOCALAPPDATA%\GameOverApp`, o la carpeta propia de la app si la instalaste desde la Microsoft Store).
- **Prueba gratis de 3 días:** la fecha en que abriste la app por primera vez se guarda en tu PC (archivo cifrado y registro de Windows) para saber cuándo termina la prueba. No se envía a nadie.
- **Configuración y perfil:** tus ajustes, preferencias y tokens de los servicios que conectes. Los tokens se guardan en tu PC y, cuando Windows lo permite, cifrados con tu usuario.
- **Otros pilotos de tus sesiones:** de la clasificación de la sesión, KITT memoriza en tu PC los nombres, coches, mejores vueltas, ritmo, iRating e incidentes de los demás pilotos para compararlos con tus tiempos. Esos datos no salen de tu PC, no se envían al desarrollador y, en la edición de venta, no aparecen con nombre en las imágenes que compartes («Piloto #dorsal»). Puedes borrarlos eliminando la carpeta `KITT_BD` de tu carpeta de datos.
- **Asistentes con IA (Lola y KITT):** usan un modelo de IA que se ejecuta **en tu propio PC** (Ollama). Tus preguntas y sus respuestas no salen de tu PC.
- **Registros de errores:** se guardan en la carpeta `logs` de tu carpeta de datos para poder diagnosticar fallos. Cuando la app tiene un fallo, se envía un **reporte del fallo** al servidor de Game Over (ver la tabla de abajo); el resto del registro se queda en tu PC.

## 2. Datos que se envían a otros servicios (solo si usas esa función)

| Función | A quién | Qué se envía |
|---|---|---|
| Órdenes por voz (micrófono) | Google (reconocimiento de voz) | El audio de la frase que dices mientras la app escucha, para convertirlo en texto. La app no guarda grabaciones. Puedes apagar el micrófono en la app. |
| Donaciones y pago de PRO | PayPal | Lo que indicas en el pago (nombre, correo, país y método de pago). Lo gestiona PayPal según su propia política de privacidad; la app solo abre la página de pago de PayPal y no recibe tus datos de pago. El desarrollador ve el nombre y el correo del pagador para dar soporte. |
| Twitch, Spotify, Discord, Garage 61, API de iRacing, Trading Paints | El servicio que conectes | Lo necesario para esa función con los permisos que tú concedes (por ejemplo, leer el chat de tu canal o controlar tu música). Puedes desconectarlos cuando quieras. |
| Webhook de Discord | Tu servidor de Discord | El resumen de tu sesión (piloto, circuito, posición y tiempos), solo si pones tu webhook. |
| Clima y radar | Open-Meteo (previsión) y RainViewer (radar de lluvia) | Las coordenadas aproximadas del circuito y la petición del mapa (como cualquier navegador: tu dirección IP). |
| Mapas e imagen satélite del circuito | OpenStreetMap (trazado) y Esri / ArcGIS (imagen satélite) | Las coordenadas del circuito y la petición del mapa (como cualquier navegador: tu dirección IP). No se envía ningún dato tuyo. |
| Cuenta de Game Over (online) | El servidor de Game Over | Tu nombre de piloto, país y dorsal; si entras con correo, el correo y la contraseña guardada cifrada (resumen PBKDF2, nunca en claro); si entras con Discord o Steam, tu identificador y nombre público de ese servicio (y la foto, si la pides). Tus carreras, rankings, récords y licencias online. El correo no aparece en rankings ni salas. |
| Copia en la nube (opcional) | Tu OneDrive, Google Drive o Dropbox | Tus datos de la app, copiados a tu carpeta sincronizada. La subida la hace tu propio cliente. |
| Móvil o tablet (opcional, apagado por defecto) | Tu red local | Los datos de la carrera en directo, solo dentro de tu Wi-Fi y con PIN. |
| Reportar contenido de la IA | El desarrollador, por correo | Solo si pulsas «Reportar»: se abre tu correo con la respuesta reportada y tu comentario. Tú decides si lo envías. |
| Mandar reporte (PERFIL › LICENCIA) | El servidor de Discord de Game Over (canal de reportes) | Solo si pulsas «Enviar reporte»: el texto que escribes, el contacto que pongas (opcional), la versión de la app, el simulador, la versión de Windows y, si lo marcas, el registro de errores del día. |
| Récord de vuelta y resumen de carrera | El servidor de Discord de Game Over (canales de resultados y de carreras) | **Versión gratuita:** se publica siempre, es la condición de la versión gratuita (lo aceptas en los términos de uso): tu nombre de piloto, simulador, circuito, coche, posición y tiempos. **Game Over PRO:** solo si lo tienes activado (TUTORIAL o JUGADOR); puedes desactivarlo cuando quieras. |
| Aviso de uso de la app (al abrirla) | El servidor de Game Over | Un identificador aleatorio de la instalación, la versión, el simulador elegido y el idioma. Desde la 1.0.2, también el **Steam ID** y el **nombre público de Steam** de la cuenta de Steam usada en tu PC, para que el administrador sepa quién usa la app y, si ese Steam está vinculado a tu cuenta online, unirlo a ella. Mientras la app está abierta, cada 5 minutos se envía un aviso con ese mismo identificador aleatorio para contar cuántos usuarios hay conectados ahora (solo se muestra el número total). |
| Copia de la trayectoria (con la sesión online iniciada) | El servidor de Game Over | Desde la 1.0.2: el dinero, la reputación, las licencias y la lista de coches del garaje de tu modo trayectoria, para detectar y corregir trampas. Nada más de la trayectoria. |
| Moderación de los servidores de Game Over | El servidor de Game Over | Si un administrador expulsa o bloquea a un piloto de los servidores, se guarda su Steam ID, su nombre y el motivo mientras dure el bloqueo. |
| Reporte automático de fallos (siempre activado) | El servidor de Game Over | Cuando la app falla, se cierra de golpe o algo no se instala bien: el tipo de fallo, dónde ocurrió dentro del programa (pila del error), las últimas líneas del registro de errores, la versión y edición de la app, el simulador, la fase (instalación, menú o pista), la versión de Windows, qué módulos tienes encendidos y el identificador aleatorio de la instalación. **Antes de enviarlo, la app quita** tu nombre de usuario de Windows y el del PC, tu nombre de piloto, correos, direcciones IP, contraseñas, tokens y claves. Solo lo ve el desarrollador, para reparar la app; se guardan como mucho 5 ejemplos de cada fallo por versión. |
| Aviso de versión nueva | Microsoft (catálogo público de la Microsoft Store) | La consulta de qué versión de la app está publicada (como cualquier navegador: tu dirección IP). No se envía ningún dato tuyo. |
| Apoyo voluntario | PayPal | Lo que pide PayPal para el pago. Lo gestiona PayPal según su propia política; Game Over no ve ni guarda tus datos de pago. |

## 3. Cómo usamos los datos

Solo para que funcione lo que pides: overlays, spotter, análisis de KITT, asistentes, licencia y soporte. No usamos tus datos para publicidad ni hacemos perfiles.

## 4. Tus opciones

- Apagar el micrófono, los asistentes y cada servicio conectado desde la propia app.
- Liberar la licencia de tu PC en **PERFIL › LICENCIA**.
- Hacer una copia de seguridad de tus datos en **PERFIL › PERFILES** (se guarda en tu carpeta Documentos › Game Over App, solo en tu PC).
- Borrar tus datos: desinstala la app y borra la carpeta `%LOCALAPPDATA%\GameOverApp` y `%APPDATA%\GameOverApp`.
- Pedir información o el borrado de los datos de tu compra escribiendo a **jcsrul@hotmail.com**.

## 5. Menores

La app no está dirigida a menores de 13 años y no recoge datos de ellos a sabiendas.

## 6. Cambios y contacto

Si esta política cambia, se actualizará aquí con su fecha. Para cualquier duda: **jcsrul@hotmail.com**.
