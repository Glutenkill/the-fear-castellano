# The FEAR (PS2) – Traducción al castellano

Traducción al español de España de **the FEAR** (ザ・フィアー), la aventura de terror rodada con actores reales que Enix publicó en 2001 para PlayStation 2, solo en Japón. Está hecha directamente desde la versión japonesa.

Eres el cámara de un equipo de televisión que va a grabar un programa de terror a una vieja mansión donde, según cuentan, murieron siete personas.

**Versión:** Beta 2.1 (los 4 DVD) · **Traducción:** Glutenkill

> **Primera traducción al castellano de The FEAR.** Hasta ahora este juego solo se podía jugar en japonés: no tenía subtítulos de ningún tipo, ni siquiera en su idioma original.

| | |
|---|---|
| ![Cita inicial](capturas/1_cita.png) | ![Autobús](capturas/2_autobus.png) |
| ![Mansión](capturas/3_mansion.png) | ![Diálogo](capturas/4_dialogo.png) |
| ![Fichas](capturas/5_fichas.png) | ![Nota de Higuchi](capturas/6_nota.png) |

*Las imágenes están sacadas de los archivos traducidos.*

## Estado

| Disco | Estado |
|---|---|
| DVD 1 (SLPM-65040) | Traducido (beta 2.1) |
| DVD 2 (SLPM-65041) | Traducido (beta 2.1) |
| DVD 3 (SLPM-65042) | Traducido (beta 2.1) |
| DVD 4 (SLPM-65043) | Traducido (beta 2.1) |

El juego original no tiene subtítulos: los personajes hablan en japonés sin ningún texto en pantalla. Esta traducción los añade a los vídeos.

### Qué está traducido

- **Subtítulos en los cuatro discos:** más de 4.600 frases en más de 1.100 vídeos
- Cita inicial, aviso de ficción y nombres de las voces
- Pantallas de ayuda: mapa, flashbacks, indicador y combate contra las chicas convertidas en monstruos
- Resumen de la historia, fichas de personajes, objetos y habitaciones
- Cartas, diarios, libros e informes
- Concurso de preguntas de terror
- Menús de título, pausa y opciones, y mensajes de guardar, cargar y cambiar de disco
- Nota manuscrita de Higuchi y cartel del reparto

Los créditos finales siguen en inglés, como en el original.

## Cómo se ha hecho

The FEAR no tiene ni un solo texto escrito para sus diálogos: todo lo que se dice está solo en el audio de los vídeos. Por eso no bastaba con traducir: primero hubo que **sacar el guion entero de oído**. Este es el trabajo que hay detrás:

1. **Volcado de los cuatro discos.** Herramientas propias para leer las ISO, localizar los más de 2.200 vídeos (formato PSS de PS2) y el archivo de datos de cada disco (`DATAn.BIN`, con cerca de mil archivos internos).
2. **Extracción del audio.** El sonido de los vídeos va en un formato propio de Sony dentro de cada PSS. Se escribió un extractor que lo convierte a audio normal, vídeo por vídeo.
3. **Transcripción del japonés.** Todo el audio se pasó por reconocimiento de voz (Whisper), en dos pasadas y con distintos modelos, y se repasó a mano lo que salía raro.
4. **Traducción** de unas 9.000 líneas de diálogo, cuidando nombres, contexto de cada escena y quién habla.
5. **Sincronización.** Se midió dónde empieza de verdad la voz en cada vídeo y se ajustaron unas 3.000 frases que entraban antes de tiempo.
6. **Repaso de huecos.** Se buscaron automáticamente los trozos con voz que se habían quedado sin subtítulo y se volvieron a transcribir uno a uno.
7. **Textos e imágenes del juego.** Los textos están guardados como imágenes ya dibujadas, en tiras de un ancho fijo que el juego no tolera cambiar (si se cambia, se cuelga). Se redibujaron en castellano respetando esas medidas. Las pantallas de ayuda, la nota de Higuchi y el cartel del reparto son imágenes en formato IPU, para el que se escribió un codificador propio.
8. **Vídeos con subtítulos.** Cada vídeo se recodifica con los subtítulos dentro y se reconstruye para que ocupe exactamente lo mismo que el original, conserve sus marcas internas (las que usa el juego para esperar a que pulses un botón) y no vaya ni un fotograma más tarde. Así no hay cuelgues ni tirones.
9. **Sin datos del juego.** El parche solo lleva diferencias y el guion: los vídeos se generan en tu PC a partir de tu propia ISO.

## Qué necesitas

- Tu propia copia de los **discos japoneses (SLPM-65040 a SLPM-65043)**, en formato ISO y sin modificar. **El juego no está incluido.**
- Windows 10 u 11, con conexión a internet la primera vez.
- Espacio libre para una segunda copia de la ISO y unos 600 MB más.

## Cómo se aplica

Hay un zip para cada disco:

| Disco | Parche | SHA-256 |
|---|---|---|
| DVD 1 | [`The_Fear_ES_beta2.1_DVD1.zip`](parche/The_Fear_ES_beta2.1_DVD1.zip) | `33246068a10bafb686cb4fc521bca8cd4d26efb4990b9372af51cfa6afd54075` |
| DVD 2 | [`The_Fear_ES_beta2.1_DVD2.zip`](parche/The_Fear_ES_beta2.1_DVD2.zip) | `8f4a3723050f51c1d6b9be99368e836e31cf32787c93741df23bec4b04ea0801` |
| DVD 3 | [`The_Fear_ES_beta2.1_DVD3.zip`](parche/The_Fear_ES_beta2.1_DVD3.zip) | `c23aad1b3d6eb78130f1cf27acb1165e4c7733d16ab763a0784f2751340bb2dd` |
| DVD 4 | [`The_Fear_ES_beta2.1_DVD4.zip`](parche/The_Fear_ES_beta2.1_DVD4.zip) | `d8a27230d8bd38cddeae8d78a26742a70216795ab1396b23d8246e1ccc657de9` |

1. Descarga el zip de cada disco y descomprímelo en su propia carpeta.
2. Arrastra la ISO japonesa de ese disco encima de `ARRASTRA_AQUI_LA_ISO.bat`. Si arrastras la de otro disco, el programa avisa y no toca nada.
3. Espera a que ponga **LISTO**. Crea los vídeos con subtítulos en tu PC, así que tarda un rato. Si lo cierras, luego sigue por donde iba.
4. Abre `The Fear Disco N CASTELLANO.iso` y empieza una partida nueva. No cargues *savestates* de la versión japonesa.

La ISO original no se modifica. Si ya aplicaste una beta anterior, repite los pasos con la nueva y deja la ISO traducida donde está: el programa la actualiza y solo rehace lo que ha cambiado.

## Límites conocidos

- Los gritos, llantos y jadeos sin palabras no llevan subtítulo, a propósito.
- Los diálogos se han transcrito con reconocimiento de voz y traducido con ayuda de IA: puede haber alguna frase mal entendida.
- Probada en emulador (PCSX2). Falta probarla en una PS2 real.

## Cambios

- **Beta 2.1:** en las escenas vistas a través de la cámara, los subtítulos quedan ahora por encima del contador blanco del «REC», que antes los tapaba. Los vídeos con franja negra no cambian y no se vuelven a procesar.
- **Beta 2:** los cuatro DVD traducidos; arreglados los vídeos que se quedaban en japonés por un «corte fuera de rango»; arreglado el fallo al instalar ffmpeg en carpetas con corchetes en el nombre; subtítulos sincronizados con la voz; frases que faltaban; pantallas de ayuda, aviso de ficción y nombres de las voces en castellano; crédito en la pantalla de inicio.
- **Beta 1.5:** arreglado el cuelgue al empezar partida (START); vídeos fluidos, como el original; el principio de cada vídeo se conserva intacto.
- **Beta 1.2:** arreglado el cuelgue al abrir el menú de pausa; menús de pausa, opciones y título en castellano; subtítulos aún más altos; vídeos sin tirones.
- **Beta 1.1:** subtítulos más altos, porque las frases de una sola línea quedaban pegadas al borde inferior.
- **Beta 1:** primera versión pública.

## Avisar de un error

Abre una *issue* con una captura y, si puedes, di en qué escena estabas.

## Carpetas

- `parche`: el programa que aplica la traducción. El código va dentro del zip, en `datos`.
- `guion`: los subtítulos de los cuatro discos con sus tiempos y los textos del juego en castellano.

## Créditos

- **Traducción y proyecto:** Glutenkill
- **Transcripción, traducción, herramientas y gráficos:** hechos con la ayuda de Claude (IA de Anthropic)
- **Juego original:** © 2001 Digital Frontier, TAO Communications, Inatec, tri-Crescendo y Enix

## Recursos de terceros

| Recurso | Licencia | Uso |
|---|---|---|
| Liberation Sans | SIL OFL 1.1 | Subtítulos (se incluye) |
| Carlito, Crimson Text, Gelasio y Patrick Hand | SIL OFL 1.1 | Textos y nota manuscrita |
| Caladea | Apache 2.0 | Informes |
| [FFmpeg](https://ffmpeg.org) | LGPL/GPL | Vídeo (se descarga al usar el parche) |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | MIT | Transcripción (no se incluye) |

## Aviso y condiciones de uso

Traducción no oficial hecha por fans, sin ánimo de lucro y sin relación con Square Enix, Digital Frontier ni Sony. The FEAR y todos sus contenidos pertenecen a sus respectivos dueños.

Este repositorio no incluye el juego: solo el parche, los textos traducidos y algunas capturas.

Sobre la traducción:
- Puedes descargarla, usarla y compartir el parche gratis, citando a Glutenkill y enlazando a este repositorio.
- No está permitido venderla ni distribuirla dentro de una copia del juego.
- Si quieres modificarla o usarla como base para otra traducción, pregunta antes.
