# Patata Bomba

Juego de palabras para jugar con amigos y familia. Te toca la bomba con 2 o 3 letras, por ejemplo **NE**. Escribe una palabra que las lleve (ama**NE**cer) y pásala antes de que explote.

## Subirlo a GitHub

1. Crea un repositorio **público**, por ejemplo `PATATA-BOMBA`.
2. Pulsa **Add file → Upload files** y arrastra los tres archivos sueltos, sin carpeta: `index.html`, `palabras.js` y `README.md`. Pulsa **Commit changes**.
3. Entra en **Settings → Pages**. En **Source** deja **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. En un par de minutos estará en `https://TU-USUARIO.github.io/PATATA-BOMBA/`.

## Cómo se juega

- **Juntos:** el ordenador o la tele crea la sala y enseña la bomba. Los demás escanean el QR o ponen el código, y escriben desde el móvil. También puede jugar gente con el teclado del ordenador.
- **Cada uno en su casa:** quien crea la sala comparte el enlace. Todos ven la bomba en su ordenador o móvil y escriben ahí mismo.

Reglas:

- Empiezas con 2 vidas. Si te explota la bomba, pierdes una. Gana quien quede en pie.
- No se sabe cuánto queda. Cuando la pantalla se pone roja, corre.
- No vale repetir una palabra que ya haya salido en la partida. Las tildes dan igual.
- Si usas todas las letras del abecedario en la misma partida, ganas una vida extra. En el móvil, las teclas ya usadas se ven en amarillo.
- Pueden jugar hasta 12 personas. Con una sola se puede practicar.

En la sala se cambian el número de letras, el ritmo y si la K y la W cuentan para la vida extra.

## Cosas que conviene saber

- La partida vive en el dispositivo que crea la sala. Si cierra la pestaña, se acaba. Si solo recarga la página, la partida sigue.
- No hay servidor propio. Los dispositivos se hablan a través de servidores públicos y gratuitos de MQTT (EMQX, HiveMQ y Mosquitto), y el juego usa varios a la vez por si uno falla. Por ahí solo pasan los nombres y las palabras de la partida. Son públicos, así que no pongas datos personales en el nombre. La lista está en `SERVIDORES`, dentro de `index.html`.

## Créditos

HECHO POR @BYALVARO__

- Diccionario: [RLA-ES](https://github.com/sbosio/rla-es) (GPL/LGPL/MPL) y [an-array-of-spanish-words](https://github.com/words/an-array-of-spanish-words) (MIT). Frecuencias de [wordfreq](https://github.com/rspeer/wordfreq) (CC BY-SA 4.0).
- Tipografías: Bowlby One y Archivo (SIL OFL). Código QR: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT).
