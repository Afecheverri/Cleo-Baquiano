# REau GRR450: guía de uso

Versión modificada, no oficial, de [REau](https://github.com/Murkiriel/reau) 0.5.0 para el Tripper Dash de la Royal Enfield Guerrilla 450.
Lleva Waze o Google Maps al tablero con Android Auto y agrega mensajes de WhatsApp y SMS.

> Haz la instalación y la primera prueba con la moto parada. No manipules el teléfono mientras conduces.

## 1. Descargar e instalar en el celular

1. Abre [la última versión](https://github.com/Afecheverri/reau-grr450/releases/latest) en Chrome, con tu cuenta de GitHub. Sin iniciar sesión verás un error 404.
2. En **Assets**, toca **REau-GRR450.apk** y luego **Abrir**.
3. Permite la instalación cuando Android lo pida. Deja Play Protect encendido.
4. La app se llama **REau GRR450** y queda aparte de la REau oficial. No uses las dos a la vez.

## 2. Primer uso

La app te guía paso a paso. Cada paso tiene un botón que abre el ajuste correcto:

1. Wi-Fi del teléfono.
2. Android Auto instalado.
3. Servidor de Android Auto: en sus ajustes, toca **⋮** e **Iniciar servidor de la unidad principal**. Si no aparece, toca antes **Versión** diez veces.
4. Batería sin límites.
5. Mensajes (opcional).
6. Casco o intercomunicador (opcional).
7. La moto: pon el contacto, cierra la app de Royal Enfield, toca **Encender** y elige el wifi que empieza por `RE_`.

El paso 3 hay que repetirlo cada vez que reinicies el teléfono.

## 3. Cada vez que salgas

1. Abre la app y mira la lista **Antes de salir**. Lo que falte tiene un botón **Arreglar**.
2. Pon el contacto y toca **Encender**.
3. Elige el destino en Waze o Google Maps.

## 4. Mensajes

En **Ajustes > Mensajes**:

- **Mensajes en el tablero**: quién escribió y hasta tres líneas, de 5 a 9 segundos. Una llamada los tapa.
- **Escucharlos en el casco**: los lee en voz alta, solo si hay un intercomunicador o audífonos conectados.
- **De quién**: todos, sin grupos o solo favoritos.
- **Responder con el joystick**: con un mensaje en pantalla, izquierda muestra tu respuesta e izquierda otra vez la envía. Otra dirección cancela. Viene apagado.

El texto de los mensajes no se guarda. Solo sale del teléfono la respuesta que tú envías.

Si Android bloquea el acceso a notificaciones: **Información de la app** > tres puntos > **Permitir ajustes restringidos**.
En los ajustes de Android Auto, apaga sus notificaciones de mensajes para no recibirlos dos veces.

## 5. Dos intercomunicadores

La voz del mapa sale como la música. Hay dos formas de que la oigan ambos:

- Conecta un intercomunicador al teléfono, empareja el segundo con el primero y activa **compartir música**. Depende de la marca y el modelo.
- Si tu teléfono tiene **Compartir audio** en los ajustes de Bluetooth, conecta los dos.

El botón **Probar** de la lista dice una frase en el casco. Tu acompañante también oirá los mensajes leídos en voz alta.

## 6. Modo simple

Viene encendido y muestra solo lo de cada día. Para ver todo lo que tiene REau, apágalo en **Ajustes**.

## 7. Si algo falla

| Problema | Qué hacer |
|---|---|
| Android Auto no conecta | Enciende otra vez su servidor (punto 2, paso 3) |
| El tablero sigue negro | Fuerza la detención de Android Auto; después apaga y enciende REau |
| No encuentra la moto | Revisa el contacto, el wifi del teléfono y que la app de Royal Enfield esté cerrada |
| Se cierra con la pantalla apagada | Permite batería sin límites a REau GRR450 |
| No llegan mensajes | Revisa el acceso a notificaciones y que el chat muestre el texto en sus notificaciones |
| No se oye en el casco | Toca **Probar** en la lista y revisa que el intercomunicador esté conectado como audio multimedia |

## 8. Compilar otra vez

Al cambiar `cambios.patch`, GitHub compila y publica la app en unos 15 minutos. También puedes usar **Actions > Compilar REau GRR450 > Run workflow**.

La firma se conserva sola durante 90 días después de cada compilación. Para no perderla nunca, descarga **clave-de-firma** en Artifacts y guarda el contenido de `FIRMA_B64.txt` como secreto `FIRMA_B64` en **Settings > Secrets and variables > Actions**. No compartas esa clave.

## Archivos y licencia

- `cambios.patch`: los cambios hechos sobre REau.
- `.github/workflows/compilar.yml`: descarga REau, aplica los cambios, crea el APK y lo publica.

Licencia [AGPL-3.0](https://github.com/Murkiriel/reau/blob/main/LICENSE), la misma de REau. Si compartes el APK, comparte también el código. Sin garantía.
Royal Enfield, Tripper, Android Auto, Waze y WhatsApp pertenecen a sus dueños.
