# Optional vocal music / Música vocal opcional

[English README](README.md) · [README en español](README_ES.md) · [Track names / Nombres de archivo](BGM_TRACKS.md)

## English

1. Find the song you want to replace in the [track table](BGM_TRACKS.md). You can change a single track or several. The remaining tracks keep their original audio.
2. Open [μ-wave by Kazuki](https://kazuki-4ys.github.io/web_apps/mu-wave/) and load your MP3. WAV and OGG sources also work in the converter. Choose **BCSTM** as the output format and **2 channels** for stereo. BX's original tracks are stereo **DSP ADPCM at 32,000 Hz**. To match the original rate, prepare a 32 kHz stereo WAV before conversion if your source uses a different rate and the converter offers no resampling control.
3. For a battle track that should repeat, enable looping and set the start and end in samples using your replacement audio. Original loop positions may land in the wrong place in a different recording. Preview the seam before exporting.
4. Save the converted file and give it the exact filename in the table. For example, use `M14.dspadpcm.bcstm` for **Fly, Dunbine**. The full ending is `.dspadpcm.bcstm`.
5. Put the converted files at the root of a regular ZIP, or select the loose files directly. For example, a ZIP for Dunbine and GaoGaiGar would contain `M14.dspadpcm.bcstm` and `M20.dspadpcm.bcstm`. Include each filename once. For this workflow you only need the BCSTM files.
6. In the BX patcher, choose your clean decrypted Japanese game, your translation language, and **Optional vocal music**. Select the ZIP or the loose files, run **Check files**, then **Rebuild translated game**. Try the replacement tracks in-game, including their loop transitions.

The HTML processes the game locally and checks that each supplied filename matches a real RomFS entry. The LayeredFS option is available with **Original music**. For custom music, use the rebuilt game.

## Español

1. Busca la canción que quieres reemplazar en la [tabla de pistas](BGM_TRACKS.md). Puedes cambiar una sola pista o varias. Las demás conservan el audio original.
2. Abre [μ-wave de Kazuki](https://kazuki-4ys.github.io/web_apps/mu-wave/) y carga tu MP3. El conversor también acepta WAV y OGG. Elige **BCSTM** como formato de salida y **2 canales** para estéreo. Las pistas originales de BX usan **DSP ADPCM estéreo a 32 000 Hz**. Si el audio de origen tiene otra frecuencia y el conversor no ofrece un control de remuestreo, prepara un WAV estéreo a 32 kHz antes de convertir.
3. Si la música de combate debe repetirse, activa el bucle y marca su inicio y fin en muestras usando tu grabación. En una versión vocal, el bucle original puede caer en otro punto. Escucha la transición antes de exportar.
4. Guarda el archivo convertido y ponle el nombre exacto de la tabla. Por ejemplo, usa `M14.dspadpcm.bcstm` para **Fly, Dunbine**. La terminación completa es `.dspadpcm.bcstm`.
5. Coloca los archivos en la raíz de un ZIP común o selecciónalos directamente como archivos sueltos. Por ejemplo, un ZIP para Dunbine y GaoGaiGar llevaría `M14.dspadpcm.bcstm` y `M20.dspadpcm.bcstm`. Incluye cada nombre una sola vez. Para este procedimiento solo necesitas los BCSTM.
6. En el parcheador de BX, selecciona el juego japonés limpio y descifrado, el idioma y **Música vocal opcional**. Agrega el ZIP o los archivos sueltos, usa **Comprobar archivos** y luego **Reconstruir juego traducido**. Prueba las pistas dentro del juego y revisa el punto del bucle.

El HTML procesa el juego localmente y comprueba que cada nombre corresponda a un archivo del RomFS. La opción LayeredFS está disponible con **Música original**. Para música personalizada, usa el juego reconstruido.
