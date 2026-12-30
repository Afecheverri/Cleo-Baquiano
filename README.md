# Cleo - Baquiano

App para ver el mapa, los giros, los radares, la música, las llamadas y los mensajes en el tablero redondo (Tripper Dash) de la Royal Enfield Guerrilla 450.

Creada por **Afecheverri**. Es una versión modificada y no oficial de [REau](https://github.com/Murkiriel/reau) 0.5.0, con licencia AGPL-3.0. No tiene relación con Royal Enfield, Google ni Waze.

## Instalar

1. En el celular, abre **Releases** (a la derecha de esta página, o más abajo en el celular).
2. Entra en la versión que dice **Latest**, baja hasta **Assets** y toca **Cleo-Baquiano.apk**.
3. Instálala encima de la que tengas. Los ajustes se conservan.

El paso a paso con imágenes está en el **[manual en PDF](Manual%20Cleo%20Baquiano.pdf)**.

## Usar

1. Prende la moto y toca **Conectar**.
2. En **Mapa**, elige **Propio**, **Waze** o **Maps**.
3. Con el mapa propio, toca **¿A dónde vas?** y escribe el lugar. También puedes tocar **Compartir** en Google Maps o Waze y elegir **Cleo**.

Si hay varios caminos, Cleo te muestra hasta tres y eliges por cuál ir. La ruta se calcula para moto.

En la moto, pulsa el **centro** del joystick una vez para despertarlo:

| Joystick | Qué hace |
|---|---|
| Izquierda y derecha | Alejan y acercan el mapa |
| Abajo | Abre el menú en arco |
| Centro, sobre el mapa propio | Vuelve al zoom automático |
| Centro, dentro del menú | Abre lo que está marcado |

## Mapa sin señal

- La ruta que buscas guarda su mapa en el celular. Espera a que diga **Mapa guardado** antes de salir.
- En **Ajustes > Mapa propio** puedes guardar 30 km a la redonda.
- Con el mapa propio elegido, Cleo también guarda sola las calles cercanas.
- Buscar un lugar o calcular una ruta nueva sí necesita conexión.

## Llamar desde la moto

En **Ajustes > Llamar desde la moto**, agrega hasta 8 personas. En la moto: abajo, **Llamadas**, y eliges con el joystick. Cleo no lee tus contactos: solo guarda a quienes escoges.

## Mensajes

Android pide un permiso especial para leer las notificaciones: **Ajustes > Aplicaciones > Cleo - Baquiano > ⋮ > Permitir ajustes restringidos**. Es opcional.

## Si algo falla

En **Ajustes > Avanzado > Enviar informe de la moto** sale un archivo con lo que pasó en el viaje. No lleva tu ubicación ni tus mensajes.

## Seguridad

Los radares vienen de OpenStreetMap: puede faltar alguno. El mapa propio no conoce el tráfico, los cierres ni el pico y placa. Respeta siempre las señales y usa el celular con la moto parada.

## Apoya el proyecto

Cleo es gratis. Si te sirve, puedes [hacer una donación](DONAR.md).

## Créditos

- Mapa: [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org/), datos © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright).
- Rutas: [Valhalla](https://github.com/valhalla/valhalla), en el servidor de FOSSGIS.
- Búsqueda: [Photon](https://photon.komoot.io).
- Clima: [Open-Meteo](https://open-meteo.com).

## Para quien la modifique

El código completo de cada versión está en **Releases**, en **Codigo-fuente.zip**.

Aquí la app se arma aplicando en orden `baquiano.patch`, `baquiano-2.patch` y los `cleo*.patch` sobre REau. Cada `cleo-N.patch` nuevo compila y publica una versión. Para hacer la tuya, usa otro nombre y tu propia clave de firma, en el secreto `FIRMA_B64`.
