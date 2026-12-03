# El Redescubrimiento del Carménère

**Experiencia inmersiva de realidad virtual web con audio espacial 8D**

Proyecto final de la Unidad 3 (Interfaces Gráficas) del Taller de Diseño de Interfaces, desarrollado para el concurso **Chile Re-Descubre**.

| | |
|---|---|
| Demo en vivo | `https://<usuario>.github.io/<repositorio>/` |
| Cápsula audiovisual (1 min, 16:9) | `<enlace al video>` |
| Tecnología principal | A-Frame 1.5.0 (Three.js r158) · Web Audio API |
| Módulo de la unidad | Módulo 03: Realidad Virtual y Entornos Inmersivos 360° |
| Autor | `<Nombre Apellido>` · `<Carrera, Universidad>` |

## Demo

[![El Redescubrimiento del Carménère: portada y recorrido por la cava](demo/demo.gif)](demo/demo.mp4)

[Ver el video completo (MP4)](demo/demo.mp4)

---

## Índice

1. [Contexto: bases del concurso](#1-contexto-bases-del-concurso)
2. [El hito: el redescubrimiento del Carménère](#2-el-hito-el-redescubrimiento-del-carménère)
3. [Concepto](#3-concepto)
4. [Proceso de diseño](#4-proceso-de-diseño)
5. [La experiencia interactiva](#5-la-experiencia-interactiva)
6. [Arquitectura técnica](#6-arquitectura-técnica)
7. [Ejecución y despliegue](#7-ejecución-y-despliegue)
8. [Créditos](#8-créditos)

---

## 1. Contexto: bases del concurso

**Chile Re-Descubre** es una convocatoria impulsada por Congreso Futuro, ACHIPEC y CRTIC. Busca divulgar hitos de la ciencia, el patrimonio y la innovación nacional mediante narrativas tecnocreativas.

**Marco temático.** Cada participante elige uno de los 15 hitos inspirados en el libro *Hecho en Chile. 50 ideas, descubrimientos e innovaciones*. Los hitos se agrupan en dos ejes:
- Patrimonio, Naturaleza y Ciencia Básica.
- Innovación Tecnológica, Ingeniería y Salud.

Este proyecto aborda el **Redescubrimiento del Carménère**, del primer eje.

**Requisitos técnicos.** La pieza debe ejecutarse en el navegador con al menos una de las tecnologías de la unidad:
- Interacción natural con MediaPipe.
- Realidad aumentada con AR.js.
- Realidad virtual con A-Frame o Three.js.

**Entregables.**
- Prototipo web funcional publicado en GitHub Pages.
- Repositorios de los tres ejercicios modulares y de este proyecto final, con documentación.
- Cápsula audiovisual de un minuto en formato horizontal 16:9 (MP4/H.264) que muestre la interfaz, la interacción y el relato divulgativo.

**Criterios de evaluación.**

| Criterio | Peso |
|---|---|
| Innovación tecnocreativa y funcionamiento | 15 % |
| Calidad artística, conceptual y de experiencia de usuario | 20 % |
| Pertinencia temática y síntesis narrativa (formato de 1 minuto) | 20 % |
| Documentación y ejercicios en Git | 20 % |
| Presentación en aula | 25 % |

---

## 2. El hito: el redescubrimiento del Carménère

El Carménère es una cepa tinta originaria de Burdeos.

**La pérdida en Europa.** Desde 1863, la plaga de la filoxera (*Daktulosphaira vitifoliae*), un insecto que ataca las raíces de la vid, devastó los viñedos franceses. Las vides se replantaron injertadas sobre pie americano, resistente a la plaga. El Carménère, delicado y de bajo rendimiento, prácticamente desapareció de su tierra de origen.

**La supervivencia en Chile.** Antes de la plaga, hacia mediados del siglo XIX, Chile había importado esquejes bordeleses en los que el Carménère venía mezclado con el Merlot. El país funcionó como una reserva fitosanitaria natural, aislada por cuatro barreras que la filoxera no cruzó:
- el Desierto de Atacama al norte,
- la Cordillera de los Andes al este,
- el Océano Pacífico al oeste,
- los hielos de la Patagonia al sur.

En ese aislamiento, la cepa creció sana y sobre sus propias raíces.

**Un siglo de confusión.** El Carménère se plantaba en los mismos cuarteles que el Merlot, sus hojas son muy parecidas y madura varias semanas más tarde. Por eso los viticultores chilenos lo consideraron durante generaciones una variante tardía del Merlot: el «Merlot chileno» o «Merlot tardío».

**La identificación.** El 24 de noviembre de 1994, el ampelógrafo francés Jean-Michel Boursiquot reconoció en un viñedo de Alto Jahuel (Valle del Maipo) que parte de esas parras correspondía en realidad al Carménère. En 1998 la identidad fue confirmada y Chile reconoció oficialmente la cepa, lo que autorizó su etiquetado varietal.

**El impacto.** El Carménère se convirtió en la cepa emblemática de la vitivinicultura chilena e impulsó la zonificación de valles como Maipo, Cachapoal, Colchagua, Curicó y Maule. Hoy Chile es su principal productor mundial y custodia un patrimonio genético que se creía perdido.

---

## 3. Concepto

**Idea central: ver lo que siempre estuvo ahí.** El redescubrimiento del Carménère no fue la aparición de algo nuevo, sino un cambio en la forma de mirar. La experiencia traslada esa idea a la interacción:
- El usuario asume el papel de investigador y avanza mirando. La mirada sostenida sobre un objeto es el gesto que revela información.
- La mecánica de activación por mirada (*gaze*) es la misma acción que permitió el hallazgo: observar con atención.

**Estructura en dos actos: de la penumbra a la luz.**

| | Acto 1 · La cava | Acto 2 · El viñedo |
|---|---|---|
| Espacio | Interior, cerrado, subterráneo | Exterior, abierto, 360° al aire libre |
| Tiempo narrativo | El error (1850–1993) y el hallazgo (1994) | La causa (siglo XIX) y el legado (1998) |
| Atmósfera | Penumbra cálida, archivo, investigación | Contraste: bruma europea frente al sol chileno |
| Tonalidad musical | Fa menor | Fa mayor |

El paso de un acto al otro ocurre a través de un portal de luz natural. Es el momento en que la investigación en el archivo se convierte en comprensión del paisaje.

**El paisaje como argumento.** El exterior está dividido por una frontera de luz en el eje central:
- A la izquierda, Europa en el siglo XIX: cielo plomizo, niebla y parras secas y retorcidas por la filoxera.
- A la derecha, el Valle Central de Chile: cielo despejado, la Cordillera de los Andes nevada y parras vigorosas con racimos.

Al girar la cabeza, el usuario recorre la causa histórica del fenómeno sin necesidad de texto. En el centro del camino, una cepa mitad seca y mitad viva sintetiza la historia en un solo objeto.

**La música como relato.** La portada y los dos actos tienen pistas distintas, elegidas por su relación tonal:
- La portada abre en Si♭ menor.
- La cava continúa en Fa menor, tonalidad vecina.
- El viñedo resuelve en Fa mayor: la misma tónica en modo mayor.

El cambio de modo sobre una misma nota traduce al sonido el paso del error histórico al reconocimiento.

---

## 4. Proceso de diseño

**1. Investigación del hito.** Se definieron los hechos que la pieza debía comunicar con rigor: el error de catalogación, la identificación de 1994, la causa geográfica y el reconocimiento de 1998.

**2. Guion cronometrado.** El relato se condensó en cuatro bloques de locución calibrados para el formato de un minuto exigido por las bases:

| Tiempo | Escena | Locución |
|---|---|---|
| 00:00–00:15 | Cava · Expediente | El error del «Merlot tardío» |
| 00:15–00:28 | Cava · Hallazgo | Identificación de Boursiquot, 24 de noviembre de 1994 |
| 00:28–00:44 | Viñedo · Contraste | La filoxera en Europa frente al escudo natural de Chile |
| 00:44–01:00 | Viñedo · Legado | Reconocimiento oficial de 1998 |

**3. Dirección de arte.** Se definió una paleta por espacio:
- Cava: piedra húmeda `#1A1512`, ladrillo `#3B241A`, roble `#4A2E1B`, luz cálida `#E6A15C`.
- Europa: gris plomo `#8D99AE`, neblina `#B8C2CC`, suelo húmedo `#3B342E`.
- Chile: azul `#2B6CB0`, sol `#F6AD55`, follaje `#2F6B3B`, racimo `#5E1224`.
- Interfaz: tipografía *Cormorant Garamond* para títulos, que remite a la etiqueta y al documento de archivo, e *Inter* para la lectura funcional.

**4. Diseño sonoro.** Cada espacio tiene un ambiente propio ubicado en coordenadas fijas. Así el oído orienta al usuario dentro de la escena:
- La cava suena desde el frente.
- Europa suena desde la izquierda.
- Chile suena desde la derecha.

**5. Decisiones de interacción.**
- Doble modo de activación, por mirada y por clic: la misma experiencia funciona con visor VR, en celular y en escritorio, y facilita la demostración en aula.
- Un modo de recorrido guiado de 60 segundos reproduce el guion con tiempos exactos, para registrar la cápsula audiovisual en una sola toma.
- El portal de salida se habilita después de revisar el primer expediente. El relato mínimo queda asegurado sin bloquear la exploración libre.
- El usuario puede volver a la cava sin perder su avance.

**6. Decisiones técnicas.**
- Toda la experiencia vive en una sola escena. Recargar la página destruiría el contexto de audio del navegador.
- La geometría y las texturas se generan por código. No dependen de descargas pesadas y mantienen una tasa de cuadros estable.
- Los paneles informativos se dibujan como texturas, lo que garantiza que tildes y eñes se muestren correctamente dentro del entorno 3D y en modo VR.

---

## 5. La experiencia interactiva

### Flujo

1. **Portada.** Título del proyecto, instrucciones de uso y dos modos de inicio: exploración libre o recorrido guiado de 60 segundos. La música de la portada comienza con la primera interacción del usuario, como exigen las políticas de reproducción de los navegadores.
2. **Acto 1, la cava.** El usuario aparece frente a un escritorio de estudio con un libro de registro abierto, láminas botánicas, una lupa y una botella sin etiqueta. Alrededor hay hileras de barricas, botelleros y haces de luz cenital con polvo en suspensión.
3. **Transición.** Un fundido a negro de 900 ms lleva del portal de la cava al exterior.
4. **Acto 2, el viñedo.** El paisaje partido entre Europa y Chile, con tres nodos informativos y una puerta para regresar a la cava.
5. **Cierre.** En el recorrido guiado, una tarjeta final permite volver a la cava o seguir explorando el viñedo.

### Nodos informativos

| Nodo | Ubicación | Contenido |
|---|---|---|
| 1A · Expediente «Merlot tardío» | Sobre el libro abierto | Por qué la cepa se catalogó erróneamente. Comparación ilustrada de hojas. |
| 1B · Hallazgo de 1994 | A la derecha del escritorio | Ficha de campo de Jean-Michel Boursiquot y sello del reconocimiento de 1998. |
| Portal · Salir al viñedo | Al frente, tras el escritorio | Transición al exterior. Se habilita al revisar el nodo 1A. |
| 2A · Crisis de la filoxera | Sobre una parra seca europea | El insecto, su llegada en 1863 y la desaparición del Carménère en Francia. |
| 2B · El escudo geográfico | Frente al viñedo chileno | Las cuatro barreras naturales de Chile, en un mapa esquemático. |
| 2C · Legado mundial | Sobre un racimo maduro | El reconocimiento de 1998 y el lugar de Chile como principal productor. Incluye la opción de reiniciar el recorrido. |
| Puerta · Volver a la cava | A espaldas del usuario, en el viñedo | Regreso al acto 1, conservando el avance. |

Cada nodo, al activarse:
- abre un panel con texto e ilustración,
- reproduce un sonido de activación y su locución con subtítulos,
- actualiza la etiqueta temporal en la parte superior de la pantalla.

### Controles

| Acción | Visor VR o celular | Escritorio |
|---|---|---|
| Mirar alrededor | Movimiento de la cabeza o del dispositivo | Arrastrar con el mouse |
| Activar un nodo | Mantener la retícula central 1,5 s sobre él | Clic sobre el nodo |
| Desplazarse | — | Teclas W, A, S, D |
| Cerrar un panel | Mirar el botón de cierre | Clic en el botón de cierre o tecla Esc |
| Recorrido guiado | — | Botón «Recorrido guiado» o tecla G |
| Silenciar | — | Botón «Sonido» o tecla M |
| Pantalla completa | — | Botón «Pantalla completa» o tecla F |
| Volver a la cava | Mirar la puerta de piedra | Clic en la puerta o en el botón «Volver a la cava» |

Se recomienda el uso de audífonos para percibir la espacialización del sonido.

---

## 6. Arquitectura técnica

### Tecnologías

- **A-Frame 1.5.0**, sobre Three.js r158, con arquitectura declarativa Entity-Component.
- **Web Audio API** para la espacialización HRTF, la mezcla dinámica y la síntesis de los ambientes sonoros.
- **GLSL**: shaders propios para el cielo y el suelo divididos del acto 2.
- **Canvas 2D** para las texturas procedurales y los paneles informativos.
- **Web Speech API** para la locución de respaldo.
- **HTML y CSS** para la portada, el HUD de subtítulos y la tarjeta final.

### Estructura de la escena

Una única `<a-scene>` contiene dos contenedores cuya visibilidad se alterna:

```
a-scene
├── #rig › #cam                 cámara: look-controls, wasd-controls
│   ├── #gaze-cursor            cursor de mirada (fuse 1500 ms)
│   └── #fade-sphere            esfera de fundido entre actos
├── #escena-cava                acto 1 (componente cava-env)
│   ├── hotspot 1A, 1B
│   ├── info-panel 1A, 1B
│   └── portal (to: 2)
└── #escena-exterior            acto 2 (componente exterior-env)
    ├── hotspot 2A, 2B, 2C
    ├── info-panel 2A, 2B, 2C
    └── portal (to: 1)
```

### Componentes propios

| Componente | Función |
|---|---|
| `cava-env` | Construye la cava: muros, bóveda, pilares, barricas instanciadas, botelleros, escritorio con objetos, haces de luz y partículas de polvo. |
| `exterior-env` | Construye el paisaje: cielo y suelo divididos por shader, cordillera y colinas, viñedos instanciados (parras secas y vivas), niebla, aves y partículas de luz en la frontera. |
| `hotspot` | Nodo interactivo con núcleo, anillos, halo y etiqueta. Gestiona el estado de visita y la respuesta al cursor. |
| `info-panel` | Panel flotante orientado hacia la cámara, con texto e ilustración dibujados en canvas. |
| `portal` | Portal de transición entre actos, con estados abierto y cerrado. |
| `billboard` | Orienta un elemento hacia la cámara. |
| `app-loop` | Sincroniza el oyente de audio con la cámara en cada cuadro y limita el desplazamiento. |

### Motor de audio

- **Espacialización 8D.** Nodos `PannerNode` con `panningModel: 'HRTF'`, `distanceModel: 'inverse'`, `refDistance: 1`, `maxDistance: 15` y `rolloffFactor: 1.2`. La posición y la orientación del `AudioListener` se actualizan en cada cuadro a partir de la cámara.
- **Ambientes anclados en el espacio.**

| Ambiente | Posición | Contenido |
|---|---|---|
| Cava | (0, 1.5, −2) | Tono de bodega subterránea, crujidos de madera y gotas, con reverberación. |
| Europa | (−3.5, 1.5, −2) | Viento invernal y ramas secas. |
| Chile | (3.5, 1.5, −2) | Brisa entre hojas, agua de acequia y cantos sintetizados de chincol y zorzal. |

- **Música por acto.** Cada pista se reproduce en bucle continuo. Al cambiar de acto, la nueva pista comienza desde su inicio con un fundido cruzado de dos segundos.
- **Mezcla dinámica.** Durante la locución, el volumen de la música desciende de 0,35 a 0,14 en 400 ms y vuelve al terminar.
- **Locución.** Por defecto se usa la síntesis de voz del navegador, con subtítulos sincronizados. Si se incorporan archivos de voz grabados, la locución orbita alrededor del oyente en un arco frontal de ±45° a 1,8 m.

### Rendimiento y robustez

- Las parras, los racimos, las barricas y los postes se dibujan con `InstancedMesh`, lo que reduce las llamadas de dibujo.
- Las texturas se generan con canvas al iniciar, sin descargar imágenes.
- A-Frame se carga con una cadena de respaldos (aframe.io, jsDelivr, unpkg y la copia local en `lib/`), y la aplicación solo se inicia cuando la librería está disponible.
- Si falla la carga de un archivo de audio, ese canal pasa automáticamente a audio sintetizado.

### Estructura del repositorio

```
/
├── index.html                  escena, componentes, motor de audio e interfaz
├── README.md
├── lib/
│   └── aframe-v1.5.0.min.js    copia local de A-Frame (respaldo)
└── assets/
    └── audio/
        ├── musica_intro.mp3    portada
        ├── musica_cava.mp3     acto 1
        └── musica_vinedo.mp3   acto 2
```

### Configuración de audio

Las rutas de audio están en dos lugares de `index.html`:

| Configuración | Ubicación | Uso |
|---|---|---|
| `INTRO_MUSIC` | Primer `<script>` | Música de la portada |
| `musica` | Objeto `AUDIO_FILES`, segundo `<script>` | Música del acto 1 |
| `musica_exterior` | Objeto `AUDIO_FILES` | Música del acto 2 |
| `amb_cava`, `amb_europa`, `amb_chile` | Objeto `AUDIO_FILES` | Reemplazan los ambientes sintetizados y conservan su posición espacial |
| `voz_01` a `voz_05` | Objeto `AUDIO_FILES` | Locuciones grabadas de los nodos 1A, 1B, 2A, 2C y 2B. Los textos están en el objeto `NARR`. |

Una ruta vacía (`''`) activa el audio sintetizado para ese canal.

Las pistas musicales fueron recortadas para hacer bucle sin cortes y normalizadas a un nivel de sonoridad común (−18/−19 LUFS).

---

## 7. Ejecución y despliegue

### Publicación en GitHub Pages

1. Subir a la raíz del repositorio `index.html`, `README.md` y las carpetas `lib/` y `assets/`.
2. En **Settings → Pages**, elegir **Deploy from a branch**, rama `main`, carpeta `/(root)`.
3. El sitio queda disponible en `https://<usuario>.github.io/<repositorio>/`.

### Ejecución local

La página debe servirse mediante un servidor HTTP. Al abrir el archivo directamente (`file://`), el navegador bloquea la carga de los archivos de audio. Dos opciones:

- **Visual Studio Code:** extensión *Live Server*, opción *Open with Live Server* sobre `index.html`.
- **Python:** desde la carpeta del proyecto, ejecutar `python -m http.server 8000` y abrir `http://localhost:8000`.

### Compatibilidad

- Escritorio: Chrome, Edge y Firefox recientes.
- Celular: navegadores con WebGL.
- Visores VR: compatibles con WebXR, mediante el botón VR de la esquina inferior derecha.

---

## 8. Créditos

### Música

Pistas obtenidas de Pixabay y usadas bajo la [Licencia de contenido de Pixabay](https://pixabay.com/service/license-summary/).

| Uso | Pista | Autor |
|---|---|---|
| Portada | *Dunes* | [freesound_community](https://pixabay.com/users/freesound_community-46691455/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=7115) en [Pixabay](https://pixabay.com/music/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=7115) |
| Acto 1 · Cava | *Ambient Piano & Pad* | [Julius H.](https://pixabay.com/users/juliush-3921568/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=1133) en [Pixabay](https://pixabay.com/music/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=1133) |
| Acto 2 · Viñedo | *Solstice – Ambient Soundscape* | [ODennehy](https://pixabay.com/users/odennehy-38200903/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=503983) en [Pixabay](https://pixabay.com/music/?utm_source=link-attribution&utm_medium=referral&utm_campaign=music&utm_content=503983) |

Los ambientes sonoros, los efectos y las voces de aves fueron sintetizados con la Web Audio API.

### Software y recursos

- [A-Frame](https://aframe.io): licencia MIT.
- [Three.js](https://threejs.org): licencia MIT.
- Tipografías [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) e [Inter](https://fonts.google.com/specimen/Inter), vía Google Fonts: SIL Open Font License.

### Fuentes del relato

- *Hecho en Chile. 50 ideas, descubrimientos e innovaciones*, marco temático del concurso Chile Re-Descubre.
- Identificación del Carménère en Chile por Jean-Michel Boursiquot (1994) y reconocimiento oficial de la cepa (1998).
- Crisis de la filoxera (*Daktulosphaira vitifoliae*) en los viñedos europeos desde 1863.

---

Taller de Diseño de Interfaces · Unidad 3: Interfaces Gráficas · 2026
