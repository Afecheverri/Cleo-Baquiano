# REau GRR450: guía de uso

Versión modificada, no oficial, de [REau](https://github.com/Murkiriel/reau) 0.5.0 para el Tripper Dash de la Royal Enfield Guerrilla 450.
Lleva Waze o Google Maps al tablero con Android Auto y agrega la lectura de mensajes de WhatsApp y SMS.

> Haz la instalación y la primera prueba con la moto parada. No manipules el teléfono mientras conduces.

## 1. Descargar

1. Abre la pestaña **Actions** de este repositorio y entra en la última compilación en verde.
2. En **Artifacts**, descarga **REau-GRR450**. Es un ZIP con el APK.
3. Descarga también **clave-de-firma** y guárdala en un lugar privado (ver el punto 7). Se borra a los 7 días.

## 2. Instalar

1. Pasa el ZIP al teléfono, descomprímelo y abre `REau-GRR450.apk`.
2. Permite la instalación cuando Android lo pida. Deja Play Protect encendido.
3. La app se llama **REau GRR450**. Queda aparte de la REau oficial, pero no uses las dos a la vez.

## 3. Preparar Android Auto

1. En los ajustes de Android Auto, toca **Versión** unas diez veces para desbloquear la configuración para desarrolladores.
2. En el menú **⋮**, toca **Iniciar servidor de la unidad principal**.
3. Repite el paso 2 cada vez que reinicies el teléfono. Una actualización de Android Auto también puede apagarlo.

## 4. Conectar la moto

1. Pon el contacto y cierra la app de Royal Enfield.
2. Abre REau GRR450 y toca **Encender**.
3. Elige el wifi del tablero, que empieza por `RE_`.
4. Abre Waze o Google Maps en Android Auto y elige el destino.

La [guía oficial de REau](https://murkiriel.github.io/reau/es/) explica estos pasos con imágenes.

## 5. Activar los mensajes

1. En los ajustes de la app, grupo **En el Dash**, enciende **Mensajes en el tablero**.
2. Se abre la página de Android para dar el acceso a notificaciones. Permítelo.
3. Si Android lo bloquea: **Información de la app** > tres puntos > **Permitir ajustes restringidos**, y repite el paso 1.
4. En los ajustes de Android Auto, apaga las notificaciones de mensajes para no verlos dos veces.

Cómo funcionan:

- Se ve quién escribió y hasta tres líneas, de 5 a 9 segundos. Si llegan varios, se ve el último.
- Una llamada tiene prioridad y tapa el mensaje.
- No aparecen los grupos que Android tiene en silencio.
- El texto no se guarda ni se envía. No se puede contestar desde el tablero.

## 6. Si algo falla

| Problema | Qué hacer |
|---|---|
| Android Auto no conecta | Enciende otra vez el servidor de la unidad principal (punto 3) |
| El tablero sigue negro | Fuerza la detención de Android Auto; después apaga y enciende REau |
| No encuentra la moto | Revisa el contacto, el wifi del teléfono y que la app de Royal Enfield esté cerrada |
| Se cierra con la pantalla apagada | Quita el ahorro de batería a REau GRR450 |
| No llegan mensajes | Revisa el acceso a notificaciones y que el chat muestre el texto en sus notificaciones |

## 7. Actualizar sin desinstalar

Haz esto antes de la siguiente compilación. Si no, la app nueva llevará otra firma y habrá que desinstalar la anterior.

1. En este repositorio, abre **Settings > Secrets and variables > Actions > New repository secret**.
2. Nombre: `FIRMA_B64`. Valor: todo el contenido de `FIRMA_B64.txt`, que está en **clave-de-firma**.
3. No compartas esa clave ni la subas como archivo.

Para compilar otra vez: **Actions > Compilar REau GRR450 > Run workflow**. Tarda unos 11 minutos.

## Archivos y licencia

- `cambios.patch`: los cambios hechos sobre REau.
- `.github/workflows/compilar.yml`: la receta que descarga REau, aplica los cambios y crea el APK.

Licencia [AGPL-3.0](https://github.com/Murkiriel/reau/blob/main/LICENSE), la misma de REau. Si compartes el APK, comparte también el código. Sin garantía.
Royal Enfield, Tripper, Android Auto, Waze y WhatsApp pertenecen a sus dueños.
