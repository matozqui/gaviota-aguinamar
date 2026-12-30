# Gaviota ladrona · Aguinamar®

Lo mejor del bar, lo mejor de casa.

Videojuego sencillo para móvil: eres una gaviota en el paseo de La Concha, en Donostia, y tienes 60 segundos para robar todo lo que puedas de las terrazas.

**Jugar:** https://matozqui.github.io/gaviota-aguinamar/

## Cómo se juega

- Arrastra el dedo para volar. En el ordenador, flechas o WASD, y espacio para soltar la caca.
- Pasa por encima de un plato para robarlo y llévalo al nido, en la farola.
- Pulpo, mejillones, langostinos, gildas, boquerones, anchoas, aros de mar y pintxo donostiarra valen lo mismo: 10 puntos.
- Puedes llevar 6 platos. Cuantos más entregues de golpe, más puntos, pero vuelas más lenta.
- Los camareros golpean donde vas a estar: cuando levanten la escoba, cambia de rumbo. Si te dan, pierdes lo que lleves encima.
- Salen refuerzos a los 12 y a los 38 segundos.
- Cada plato robado te da una caca (máximo 2). Suéltasela al camarero para pararlo.
- En los últimos 10 segundos, los puntos valen doble.
- Al acabar, ves la lista de lo que has comido.

## Cómo modificarlo

Todo el juego está en `index.html`. Al principio del código está el bloque `AJUSTES`.

El ranking usa Firebase Realtime Database (plan gratuito), en un proyecto propio, independiente de los otros juegos. Las reglas están en `reglas-firebase.json`.

Hecho con ayuda de IA (Claude).
