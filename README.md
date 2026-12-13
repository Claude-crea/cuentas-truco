# Anotador de Truco 🃏

Anotador de puntos para el truco argentino. Los porotos se dibujan como fósforos, en cuadrados de cinco, separados en **malas** y **buenas**, como en la mesa. Un solo `index.html`, sin dependencias, funciona sin internet.

## Qué hace

- Dos equipos con nombre editable.
- Partidas a 15 o a 30 puntos.
- Botones de −1, +1, +2 y +3 para anotar envidos, trucos y demás.
- Avisa quién ganó y lleva la cuenta de partidas ganadas.
- Guarda el estado en el navegador: si cerrás la pestaña, no perdés el partido.

## Usarlo

Abrí `index.html` en el navegador. En el celular, desde GitHub Pages, podés agregarlo a la pantalla de inicio.

## Publicarlo con GitHub Pages

En **Settings → Pages** elegí **Source: GitHub Actions**. Con cada push a `main` queda en `https://TU-USUARIO.github.io/truco/`.

## Obtener el APK (Android)

GitHub lo construye solo, sin instalar nada en tu computadora:

1. Subí el repositorio a GitHub (rama `main`).
2. En la pestaña **Actions**, esperá a que termine **Construir APK** (unos 5 a 10 minutos).
3. Abrí esa ejecución y bajá `Truco.apk` desde **Artifacts**.

Para publicarlo en **Releases**: `git tag v1.0.0 && git push origin v1.0.0`.

Es un APK de depuración, así que se instala directo, aunque el celular te va a pedir permitir apps de orígenes desconocidos.

## Licencia

MIT. Ver [LICENSE](LICENSE).
