<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/blastpad-logo-dark-bg.svg">
    <img alt="Blastpad" src="assets/blastpad-logo-light-bg.svg" height="80">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
  <a href="https://github.com/klubelar-org/Blastpad-soundboard/releases/latest"><b>⬇ Descargar la última versión</b></a>
</p>

**Blastpad es una app para Windows que lanza sonidos por tu micrófono.**

Tus sonidos se mezclan con tu voz en tiempo real, así que todos los que están en tu chat de voz o en tu partida los oyen como si salieran de tu micro. Tú también los oyes en tus cascos, y puedes lanzarlos con una tecla sin salir del juego.

<p align="center">
  <img alt="Ventana principal de Blastpad" src="assets/screenshot-main-es.png" width="820">
</p>

- **Funciona con cualquier app que te deje elegir micrófono:** chats de voz, videollamadas y juegos.
- **Tu voz sigue sonando:** los sonidos van por encima, con volúmenes separados para tu voz, los sonidos y tus cascos.
- **Teclas rápidas globales** que funcionan con el juego en primer plano, además de «Parar todo» y «Silenciar mi voz».
- **Biblioteca sencilla:** arrastra MP3, WAV, OGG, FLAC o M4A, ordénalos en categorías e iguala su volumen al importarlos.
- **Incluye Blastpad Trim:** recorta, limpia y graba audios, y guárdalos directamente en tu biblioteca.
- **Instalador o versión portable**, en español y en inglés.

## Cómo funciona

```
Tu micro ──► Blastpad ──► CABLE Input ══► CABLE Output ──► chat de voz / juego
               ▲    │
   tus sonidos ┘    └──► tus cascos (solo los sonidos, no tu voz)
```

Blastpad no puede crear un micrófono por sí misma. Para eso usa **VB-Audio Virtual Cable**, un programa gratuito que crea un cable de audio virtual con dos extremos:

- **CABLE Input:** Blastpad envía aquí tu voz y los sonidos.
- **CABLE Output:** tu app de chat de voz o el juego lo usan como si fuera tu micrófono.

## Contenido

1. [Cómo funciona](#cómo-funciona)
2. [Requisitos](#requisitos)
3. [Instalar Blastpad](#1-instalar-blastpad)
4. [Instalar VB-Audio Virtual Cable](#2-instalar-vb-audio-virtual-cable)
5. [Configurar Blastpad](#3-configurar-blastpad)
6. [Configurar tu chat de voz o tu juego](#4-configurar-tu-chat-de-voz-o-tu-juego)
7. [Dónde conseguir sonidos](#dónde-conseguir-sonidos)
8. [Uso](#uso)
9. [Blastpad Trim](#blastpad-trim)
10. [Problemas frecuentes](#problemas-frecuentes)
11. [Dónde se guardan tus datos](#dónde-se-guardan-tus-datos)
12. [Sugerencias y errores](#sugerencias-y-errores)
13. [Licencia](#licencia)

## Requisitos

- Windows 10 u 11 de 64 bits.
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/), que es gratuito.
- Sonidos en MP3, WAV, OGG, FLAC o M4A.

## 1. Instalar Blastpad

Entra en la [última versión](https://github.com/klubelar-org/Blastpad-soundboard/releases/latest) y descarga uno de estos archivos:

| Archivo | Qué es |
|---|---|
| `Blastpad-Setup-<versión>.exe` | **Instalador** (recomendado). No necesita permisos de administrador. Añade Blastpad al menú Inicio, te deja elegir el idioma, la carpeta de sonidos y si se inicia con Windows, y se desinstala desde la Configuración de Windows. [Blastpad Trim](#blastpad-trim) es un componente opcional, marcado por defecto. |
| `Blastpad-<versión>-portable.zip` | **Versión portable.** Descomprime el ZIP donde quieras (también en un USB) y abre `blastpad.exe`. Incluye Blastpad Trim (`blastpad-trim.exe`). Tus ajustes y sonidos se quedan dentro de esa carpeta. |

Para actualizar, ejecuta el instalador nuevo encima del anterior o, en la versión portable, sustituye `blastpad.exe` y `blastpad-trim.exe`. Tus sonidos y ajustes se conservan.

> [!NOTE]
> **¿Windows ha protegido tu PC?** Blastpad no tiene firma digital, así que Windows SmartScreen puede avisarte la primera vez que abras el instalador o la app. Pulsa **Más información** → **Ejecutar de todas formas**. Si quieres comprobar que la descarga está íntegra, compara su SHA-256 (`Get-FileHash <archivo>` en PowerShell) con el de `SHA256SUMS.txt` de la versión.

## 2. Instalar VB-Audio Virtual Cable

1. Descarga el paquete para Windows desde <https://vb-audio.com/Cable/>.
2. Descomprime el ZIP en una carpeta.
3. Haz clic derecho en `VBCABLE_Setup_x64.exe` → **Ejecutar como administrador** → **Install Driver**.
4. **Reinicia el PC.**

> [!IMPORTANT]
> Al instalarlo, Windows a veces pone «CABLE Input» como salida de sonido predeterminada, y entonces dejas de oír el PC. Si te pasa:
> 1. Ve a **Configuración → Sistema → Sonido**.
> 2. En **Salida**, vuelve a elegir tus cascos o altavoces.

## 3. Configurar Blastpad

1. Abre Blastpad desde el menú Inicio (o `blastpad.exe` en la versión portable).
2. Pulsa **Ajustes** (arriba a la derecha) y revisa los dispositivos:

| Ajuste | Qué elegir |
|---|---|
| **Micrófono** | Tu micrófono real. Al hablar, la barra «Nivel del micro» debe moverse. |
| **Salida al micro virtual** | **CABLE Input (VB-Audio Virtual Cable)**. Normalmente se elige solo y aparece la etiqueta «Detectado». |
| **Mis cascos** | Tus cascos o altavoces, para que tú también oigas los sonidos. |

Si conectas o desconectas unos cascos con la app abierta, pulsa **Actualizar**.

Si arriba aparece «VB-Audio Virtual Cable no detectado», vuelve al paso 2: comprueba que lo instalaste como administrador y que reiniciaste el PC.

<p align="center">
  <img alt="Ajustes de Blastpad" src="assets/screenshot-settings-es.png" width="820">
</p>

La app está en español y en inglés. Para cambiar de idioma, ve a **Ajustes → Idioma**.

## 4. Configurar tu chat de voz o tu juego

La regla es siempre la misma: **elige «CABLE Output» como micrófono**. No elijas tu micro real: tu voz ya llega a través de Blastpad.

1. Abre los ajustes de audio o de voz de tu app de chat de voz o del juego.
2. Como **micrófono** (o dispositivo de entrada), elige **CABLE Output (VB-Audio Virtual Cable)**.
   - Si no hay opción de micrófono, ponlo como micrófono predeterminado de Windows: **Configuración → Sistema → Sonido → Entrada → CABLE Output**.
3. **Desactiva el procesamiento de voz** si la app lo tiene: **supresión de ruido**, **cancelación de eco** y **control automático de ganancia**. Si los dejas activados, la app puede confundir los sonidos con ruido de fondo y recortarlos o silenciarlos. Si no se puede desactivar del todo, ponlo lo más bajo posible.
4. **Revisa el modo de entrada:**
   - Con **actividad de voz**, quita la sensibilidad automática y baja el umbral, para que no se corte el principio de los sonidos.
   - Con **pulsar para hablar**, los sonidos solo se transmiten mientras mantienes pulsada la tecla.

Los demás oyen los sonidos igual que tu voz. Para lanzarlos sin salir del juego, usa las [teclas rápidas](#teclas-rápidas).

## Dónde conseguir sonidos

Blastpad no trae sonidos: añades los tuyos.

Un buen sitio para encontrarlos es **[myinstants.com](https://www.myinstants.com)**, una colección enorme de memes y efectos de sonido cortos:

1. Busca un sonido y abre su página.
2. Pulsa **Download MP3**.
3. En Blastpad, pulsa **Importar** o arrastra el MP3 sobre la ventana.

También puedes usar cualquier archivo MP3, WAV, OGG, FLAC o M4A que ya tengas.

> [!NOTE]
> Los sonidos de esas webs son de sus autores. Comprueba que puedes usarlos y úsalos con responsabilidad.

## Uso

### Sonidos

- **Importar sonidos:** pulsa **Importar** → **Archivos…**, o arrastra los archivos sobre la ventana. Se pueden importar varios a la vez.
  - Blastpad guarda una copia en su carpeta de sonidos: puedes borrar o mover el original.
  - **Importar** → **Carpeta…** importa una carpeta entera. Puedes conservarla como subcarpeta.
  - Con **Igualar volumen al importar** activado (está así por defecto), los sonidos muy fuertes o muy flojos se ajustan para que suenen parecido.
- **Carpeta de sonidos:** **Carpeta** la abre. Los audios que copies tú ahí se añaden al pulsar **Recargar** (`F5`).
- **Reproducir:** haz clic en la tarjeta del sonido. Otro clic lo para.
- **Opciones de cada sonido:** botón **⋯** de la tarjeta, o clic derecho. Puedes renombrarlo, asignarle tecla, cambiar volumen, color y categoría, o eliminarlo.
  - **Escuchar solo yo:** el sonido suena en tus cascos pero los demás no lo oyen. Sirve para probarlo antes.
- **Categorías:** el botón **+** de las pestañas crea una. Con clic derecho sobre una pestaña la renombras o la eliminas. Al eliminar una categoría, sus sonidos pasan a «Todos».
- **Buscar:** `Ctrl+F`.

### Barra inferior

- **Mi voz:** volumen de tu voz en el micro virtual. El botón de la izquierda la silencia.
- **Sonidos:** volumen de los sonidos para los demás.
- **Mis cascos:** volumen de los sonidos en tus cascos. No afecta a lo que oyen los demás.
- **Parar todo:** corta todos los sonidos.

### Teclas rápidas

Cada sonido puede tener su propia tecla:

1. Abre el menú **⋯** del sonido → **Asignar tecla**.
2. Pulsa la tecla o la combinación. Mientras la mantienes, se ve en pantalla (`Ctrl+Shift+…`).
3. Al soltarla, queda guardada.

Dentro de esa ventana, `Esc` cancela y `Retroceso` quita la tecla.

**Atajos admitidos:**
- Una tecla suelta: `F1`, `Num 1`, `Pausa`, `Insert`…
- Una combinación: `Ctrl`, `Alt`, `Shift` o `Win` más una tecla, como `Ctrl+Shift+1`, `Alt+F2` o `Ctrl+Alt+Num 5`.

**Atajos no admitidos:**
- Letras, números, Espacio, Intro o Tab sin `Ctrl`, `Alt` o `Win`. Dejarías de poder escribirlos en el chat.
- Los atajos que Windows reserva: `Alt+F4`, `Alt+Tab`, `Ctrl+Alt+Supr`, `F12` sola y casi todos los de `Win`.

**Atajos repetidos:** si eliges una tecla que ya usa otro sonido, Blastpad te pregunta si quieres pasársela al nuevo.

**Parar todo y Silenciar mi voz:**
- Con la ventana de Blastpad delante, `Esc` para todos los sonidos y `F12` silencia tu voz.
- Para usarlas desde un juego, asígnales una tecla en **Ajustes → Teclas rápidas → Cambiar**.

**Cosas a tener en cuenta:**
- **Las teclas funcionan aunque Blastpad esté minimizada o en la bandeja,** con el juego en primer plano. Si solo las quieres con la ventana delante, desactiva **Ajustes → General → Teclas activas dentro de juegos**.
- **Una tecla asignada solo la recibe Blastpad.** Si asignas `F1`, el juego ya no recibe `F1`. Elige teclas que tu juego no use.
- **Las teclas del teclado numérico** (`Num 0`–`Num 9`) solo funcionan con **Bloq Num** activado.
- **Si otra app ya usa ese atajo,** Blastpad muestra un aviso y la tecla aparece en rojo en la tarjeta. Elige otra.

### Ajustes de reproducción

- **Latencia:** retraso con el que llega tu voz a los demás.
  - Con «Baja · 10 ms» el retraso es menor, pero algunos equipos dan cortes.
  - Si tu voz suena entrecortada, prueba «Normal» o «Segura».
  - Debajo verás el retraso real de tu voz.
- **Al lanzar otro sonido:**
  - «Se mezclan»: el sonido nuevo suena a la vez que los anteriores.
  - «Corta el anterior»: el nuevo detiene los que estaban sonando.

### Bandeja del sistema e inicio con Windows

- **Cerrar ventana:** con la X, Blastpad sigue funcionando junto al reloj (puede estar escondida bajo `^`), y tu voz y las teclas siguen activas. Para cerrarla del todo, haz clic derecho en su icono → **Salir**.
  - Si prefieres que la X cierre la app, desactiva **Minimizar a la bandeja al cerrar**.
- **Iniciar con Windows:** Blastpad se abre minimizada en la bandeja al encender el PC.
  - Se guarda la ubicación de `blastpad.exe` en el momento de activarla. Si mueves la versión portable, desactívala y vuelve a activarla.
- Si abres Blastpad cuando ya está en marcha, se muestra la ventana que ya estaba abierta.

## Blastpad Trim

**Blastpad Trim** es un recortador de audio que viene con Blastpad. Sirve para quedarte solo con la parte de un sonido que quieres, limpiarlo y guardarlo directamente en tu carpeta de sonidos. Abre archivos MP3, WAV, OGG, FLAC y M4A de hasta 30 minutos.

<p align="center">
  <img alt="Blastpad Trim" src="assets/screenshot-trim-es.png" width="820">
</p>

**Abrirlo**
- **Desde Blastpad:** la tarjeta **Blastpad Trim** de la columna **Herramientas** lo abre vacío. En el menú **⋯** de un sonido, **Abrir en Blastpad Trim** lo abre con ese sonido.
- **Por separado:** **Blastpad Trim** en el menú Inicio, o `blastpad-trim.exe` en la versión portable. También puedes arrastrar un audio a su ventana.
- Si la tarjeta dice **Descargar**, Blastpad Trim no está instalado. Vuelve a ejecutar el instalador y marca **Blastpad Trim**.

**Editar**
- Arrastra sobre la onda para seleccionar un trozo y pulsa **Quedarme solo con la selección** o **Eliminar selección** (`Supr`).
  - Los cortes del medio se suavizan solos para que no se oigan chasquidos.
  - Lo que quites se puede recuperar con **Restaurar**.
- **Quitar silencios** del principio y del final, y también los del medio si marcas **También silencios intermedios**.
- **Normalizar a −1 dB** y añadir **Fundido de entrada** y **Fundido de salida**.
- **Escuchar** con `Espacio`:
  - **Mis cascos:** solo lo oyes tú.
  - **Por el micro:** suena por el cable virtual, como lo oirán en tu chat de voz o en tu juego.
- `Ctrl+Z` y `Ctrl+Y` deshacen y rehacen. El archivo original nunca se cambia.

**Guardar**
- **Guardar en Blastpad** (`Ctrl+S`) lo guarda como WAV en tu carpeta de sonidos. Al volver a Blastpad ya está ahí; si no, pulsa **Recargar** (`F5`).
- **Guardar como…** lo guarda en cualquier otro sitio.

**Grabar lo que suena en tu PC**
1. Pulsa **Grabar**. En **Grabar de**, elige la salida que quieres grabar. Por defecto es la que usa Windows.
2. Pulsa **Iniciar** y pon lo que quieras grabar.
   - **Parar** pone la grabación en pausa.
   - **Iniciar** sigue con la misma grabación.
3. Pulsa **Finalizar**: la grabación se abre en el recortador, lista para cortarla y guardarla. **Descartar** la tira.

Las grabaciones duran como mucho 10 minutos. Algunos contenidos protegidos no se pueden grabar y salen en silencio.

> [!NOTE]
> Lo que grabes es de sus autores. Comprueba que puedes usarlo y úsalo con responsabilidad.

## Problemas frecuentes

**No me oyen.**
- **En la app de voz:** el micrófono debe ser **CABLE Output**.
- **En Ajustes de Blastpad:**
  - **Micrófono:** tu micro real. La barra de nivel debe moverse al hablar.
  - **Salida al micro virtual:** CABLE Input.
- **En la barra inferior:** tu voz no debe estar silenciada y el volumen de «Mi voz» no debe estar a 0.

**Me oyen a mí, pero no los sonidos.**
- Revisa el volumen de «Sonidos».
- Comprueba que el sonido no tenga activado «Escuchar solo yo».

**Los sonidos llegan cortados o a medias.**
- Desactiva la supresión de ruido, la cancelación de eco y el control automático de ganancia de tu app de chat de voz. Mira el [paso 4](#4-configurar-tu-chat-de-voz-o-tu-juego).

**Mi voz suena robótica o con cortes.**
- Sube la **Latencia** a «Normal» o «Segura».
- Si en Ajustes aparecen cortes de audio, cierra programas pesados o prueba otro puerto USB para los cascos.

**No oigo los sonidos en mis cascos.**
- Revisa **Mis cascos** en Ajustes y el volumen «Mis cascos» de la barra inferior.
- Si desconectaste los cascos, vuelve a conectarlos y pulsa **Actualizar**.

**Dejé de oír el PC al instalar VB-Cable.**
- Windows cambió la salida predeterminada. Mira el aviso del [paso 2](#2-instalar-vb-audio-virtual-cable).

**Las teclas no funcionan dentro del juego.**
- Activa **Teclas activas dentro de juegos**.
- Comprueba que la tecla no esté en rojo en la tarjeta. Si lo está, otra app ya la usa.
- Para teclas `Num`, activa Bloq Num.
- Si el juego se ejecuta como administrador, prueba a ejecutar también Blastpad como administrador.

## Dónde se guardan tus datos

| | Instalador | Portable |
|---|---|---|
| **Ajustes** (`config.json`) | Junto a `blastpad.exe`, por defecto en `%LOCALAPPDATA%\Programs\Blastpad` | Junto a `blastpad.exe` |
| **Sonidos** | La carpeta que elegiste al instalar (por defecto `%APPDATA%\Blastpad\sounds`) | `sounds\`, junto a `blastpad.exe` |
| **Preferencias de Blastpad Trim** (`trim.json`) | Junto a `blastpad-trim.exe` | Junto a `blastpad-trim.exe` |

- `config.json` guarda dispositivos, volúmenes, ajustes, la biblioteca de sonidos y las teclas. Las teclas aparecen en texto legible, por ejemplo `"Ctrl+Shift+1"`.
- Para cambiar de sitio tus sonidos, usa **Ajustes → Carpetas → Carpeta de sonidos → Cambiar…**. Blastpad te ofrece mover los que ya tienes.
- Si Blastpad no puede escribir junto a `blastpad.exe` (por ejemplo, dentro de `C:\Program Files`), guarda los ajustes en `%APPDATA%\Blastpad` y te avisa.
- Para hacer una copia de seguridad o llevártelo todo a otro PC, copia `config.json` y la carpeta de sonidos con Blastpad cerrada.
- Al desinstalar nunca se borran tus sonidos, `config.json` ni `trim.json`, por si vuelves a instalarlo.
- Si `config.json` se daña, Blastpad lo guarda como `config.json.bak` y empieza con la configuración por defecto.

Para abrir una carpeta como `%APPDATA%\Blastpad`, escribe la ruta en la barra de direcciones del Explorador.

## Sugerencias y errores

¿Has encontrado un error o tienes una idea? [Abre un issue](https://github.com/klubelar-org/Blastpad-soundboard/issues). Indica tu versión de Windows, qué hiciste y qué pasó. Puedes escribir en español.

## Licencia

Blastpad es gratuito, pero no es de código abierto. Se distribuye bajo la [PolyForm Strict License 1.0.0](LICENSE).

En resumen:

- **Puedes** usarlo para cualquier fin no comercial: uso personal, ocio, aprendizaje, proyectos de afición, o dentro de organizaciones sin ánimo de lucro, centros educativos o administraciones públicas.
- **No puedes** distribuirlo ni modificarlo, ni crear obras derivadas a partir de él.
- **No hay garantía:** se ofrece tal cual, y el autor no responde de los daños que pueda causar.

Este resumen solo sirve de orientación: lo que vale es el texto de [`LICENSE`](LICENSE).

### Créditos

- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/), de VB-Audio Software. Se instala por separado, con su propia licencia.
- Fuentes [Inter](https://rsms.me/inter/) y [JetBrains Mono](https://www.jetbrains.com/lp/mono/), con licencia SIL Open Font License.
- Iconos [Phosphor](https://phosphoricons.com/).
- Blastpad está hecho con Rust y bibliotecas de código abierto. Sus licencias están en [`THIRD_PARTY_LICENSES.html`](THIRD_PARTY_LICENSES.html), que también va incluido con la app.
