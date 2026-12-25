# The FEAR (PS2) – Traducción al castellano

Traducción al español de España de **the FEAR** (ザ・フィアー), la aventura de terror rodada con actores reales que Enix publicó en 2001 para PlayStation 2, solo en Japón. Está hecha directamente desde la versión japonesa.

Eres el cámara de un equipo de televisión que va a grabar un programa de terror a una vieja mansión donde, según cuentan, murieron siete personas.

**Versión:** Beta 1.5 (DVD 1 de 4) · **Traducción:** Glutenkill

| | |
|---|---|
| ![Cita inicial](capturas/1_cita.png) | ![Autobús](capturas/2_autobus.png) |
| ![Mansión](capturas/3_mansion.png) | ![Diálogo](capturas/4_dialogo.png) |
| ![Fichas](capturas/5_fichas.png) | ![Nota de Higuchi](capturas/6_nota.png) |

*Las imágenes están sacadas de los archivos traducidos, no del juego en marcha.*

## Estado

| Disco | Estado |
|---|---|
| DVD 1 | Traducido (beta) |
| DVD 2, 3 y 4 | En preparación |

El juego original no tiene subtítulos: los personajes hablan en japonés sin ningún texto en pantalla. Esta traducción los añade a los vídeos.

### Qué está traducido en el DVD 1

- Subtítulos en 449 vídeos, unas 1.400 frases
- Cita inicial
- Resumen de la historia, fichas de personajes, objetos y habitaciones
- Cartas, diarios, libros e informes
- Concurso de preguntas de terror
- Mensajes de guardar, cargar y cambiar de disco
- Nota manuscrita de Higuchi y cartel del reparto

Los créditos siguen en inglés, como en el original.

### Qué falta por comprobar

- Los subtítulos del principio están vistos en emulador y van sincronizados. Los menús y el resto del disco necesitan más pruebas.
- Los diálogos se han transcrito con reconocimiento de voz (Whisper) y se han traducido con ayuda de IA. Puede haber frases mal entendidas.
- No está probada en consola real.

## Qué necesitas

- Tu propia copia del **disco 1 japonés (SLPM-65040)**, en formato ISO y sin modificar. **El juego no está incluido.**
- Windows 10 u 11, con conexión a internet la primera vez.
- Espacio libre para una segunda copia de la ISO y unos 600 MB más.

## Cómo se aplica

1. Descarga [`The_Fear_ES_beta1.5_DVD1.zip`](parche/The_Fear_ES_beta1.5_DVD1.zip) y descomprímelo.
2. Arrastra la ISO japonesa encima de `ARRASTRA_AQUI_LA_ISO.bat`.
3. Espera a que ponga **LISTO**. Crea los vídeos con subtítulos en tu PC, así que tarda un rato. Si lo cierras, luego sigue por donde iba.
4. Abre `The Fear Disco 1 CASTELLANO.iso` y empieza una partida nueva. No cargues *savestates* de la versión japonesa.

La ISO original no se modifica. El programa comprueba que sea la correcta antes de tocar nada.

SHA-256 del zip: `d41b2b845ab8294d440080bcded89525c095918366fc8ab065fda965e071dfb7`

Si ya aplicaste una beta anterior, repite los mismos pasos con la nueva y deja la ISO traducida donde está: el programa la actualiza.

## Cambios

- **Beta 1.5:** arreglado el cuelgue al empezar partida (START); vídeos fluidos, como el original; el principio de cada vídeo se conserva intacto.
- **Beta 1.2:** arreglado el cuelgue al abrir el menú de pausa; menús de pausa, opciones y título en castellano; subtítulos aún más altos; vídeos sin tirones.
- **Beta 1.1:** subtítulos más altos, porque las frases de una sola línea quedaban pegadas al borde inferior.
- **Beta 1:** primera versión pública.

## Avisar de un error

Abre una *issue* con una captura y, si puedes, di en qué escena estabas.

## Carpetas

- `parche`: el programa que aplica la traducción. El código va dentro del zip, en `datos`.
- `guion`: los subtítulos con sus tiempos y los textos del juego en castellano.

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
