# El Redescubrimiento del Carménère · Experiencia VR 360°

**Taller de Diseño de Interfaces · Evaluación Unidad 3 (Módulo 03: Realidad Virtual y entornos inmersivos 360°)**
Proyecto para el concurso **Chile Re-Descubre** (Congreso Futuro · ACHIPEC · CRTIC).

🔗 **Demo en vivo:** `https://<tu-usuario>.github.io/<nombre-del-repo>/`
🎬 **Cápsula audiovisual (1 min, 16:9):** `<enlace al video>`

---

## Tema elegido

**Redescubrimiento del Carménère.** Es uno de los hitos de *Hecho en Chile. 50 ideas, descubrimientos e innovaciones*, en el eje Patrimonio, Naturaleza y Ciencia Básica.

## Descripción conceptual

El Carménère es una cepa tinta originaria de Burdeos. Tras la plaga de la filoxera del siglo XIX se dio por prácticamente desaparecida en Europa. En Chile sobrevivió sin que nadie lo supiera, plantada junto al Merlot y confundida durante décadas con un «Merlot tardío». El **24 de noviembre de 1994** el ampelógrafo francés **Jean-Michel Boursiquot** la identificó en un viñedo de Alto Jahuel (Valle del Maipo). En **1998** Chile la reconoció oficialmente.

La experiencia pone al usuario en primera persona y avanza en dos actos dentro de una sola escena WebVR:

| Acto | Ambiente | Nodos interactivos |
|---|---|---|
| **1 · Cava subterránea** | Escritorio de investigación en una cava de piedra y ladrillo con barricas, botelleros, haces de luz cenital y polvo en suspensión. | **1A** Expediente «Merlot tardío» (comparación de hojas) · **1B** Hallazgo de 1994 (ficha de campo y sello de 1998) · **Portal** «Salir al Viñedo» |
| **2 · Exterior al aire libre** | Paisaje 360° dividido por una frontera de luz: a la izquierda, Europa en el siglo XIX (cielo plomizo, niebla y parras secas por la filoxera); a la derecha, el Valle Central de Chile (sol, cordillera nevada y parras con racimos). | **2A** Crisis de la filoxera · **2B** El escudo geográfico de Chile · **2C** Legado mundial 1998 (con botón para reiniciar) · **Puerta** «Volver a la cava», a espaldas del usuario |

El contraste visual y sonoro entre ambos lados del paisaje cuenta la idea central: **la geografía de Chile funcionó como una reserva natural** (Atacama, los Andes, el Pacífico y la Patagonia) que protegió las vides originales.

## Instrucciones de uso e interacción

1. Abre la URL en Chrome, Edge o Firefox. **Usa audífonos** para escuchar el audio 8D.
2. Pulsa **«Iniciar Experiencia Inmersiva»** (exploración libre) o **«Recorrido guiado · 60 s»** (recorrido automático pensado para grabar la cápsula).
3. Para activar un nodo tienes dos opciones:
   - **Mirada (gaze):** mantén la retícula central sobre el nodo durante 1,5 s. Un anillo dorado muestra el progreso. Funciona en visor VR o en el celular.
   - **Clic:** haz clic directo con el mouse sobre el nodo.
4. Al revisar el expediente 1A se abre el **portal**. Míralo o haz clic en él para salir al viñedo.
5. Para **volver a la cava** desde el viñedo tienes tres caminos: date la vuelta y mira o haz clic en la **puerta de piedra** con luz de bodega; usa el botón **«↩ Volver a la cava»** de la barra inferior; o elige esa opción en la **tarjeta final** del recorrido guiado. Al volver se conserva tu avance: los nodos siguen marcados y el portal sigue abierto. Para empezar de cero, usa «Reiniciar recorrido» en el nodo 2C.
6. Controles de escritorio: **arrastra el mouse** para mirar y usa **WASD** para moverte.
   Atajos de teclado: `G` recorrido guiado · `M` silenciar · `F` pantalla completa · `Esc` cerrar panel.
7. Usa el botón **VR** (abajo a la derecha) para entrar con un visor o con Cardboard.

## Tecnologías empleadas

- **A-Frame 1.5.0** (sobre Three.js r158). Usa la arquitectura declarativa Entity-Component con componentes propios: `cava-env`, `exterior-env`, `hotspot`, `info-panel`, `portal`, `billboard` y `app-loop`.
- **Una sola `<a-scene>`** con dos contenedores (`#escena-cava` y `#escena-exterior`). El cambio de acto usa una esfera negra envolvente (`#fade-sphere`) con fundidos de 900 ms. La página no se recarga, así que el contexto de audio se mantiene.
- **Cursor dual:** cursor de mirada con `fuse` de 1500 ms y cursor de mouse con `rayOrigin: mouse`.
- **Web Audio API con espacialización 8D:** `PannerNode` con `panningModel: 'HRTF'`, `distanceModel: 'inverse'`, `refDistance 1`, `maxDistance 15` y `rolloffFactor 1.2`. El `AudioListener` se sincroniza con la cámara en cada frame.
  - Música procedural: chelo y piano en Re menor a 68 BPM. En el acto 2 se suman guitarra arpegiada y cuerdas, y la música modula a Re mayor.
  - Ambientes anclados en el espacio:
    - Cava en (0, 1.5, −2): silencio de bodega, crujidos y gotas.
    - Europa en (−3.5, 1.5, −2): viento frío y ramas secas.
    - Chile en (3.5, 1.5, −2): brisa, agua de acequia y aves (chincol y zorzal).
  - *Ducking* de la música de 0.35 a 0.14 en 400 ms mientras suena la locución.
  - Locución con subtítulos en un HUD accesible.
- **Gráficos 100 % procedurales:** las texturas se dibujan en canvas y los shaders GLSL generan el cielo y el suelo partidos. Las parras usan `InstancedMesh`. No hay pantallas negras aunque falle la red, y la tasa de cuadros se mantiene estable en GitHub Pages.

## Estructura del repositorio

```
/
├── index.html                 ← escena VR completa + lógica de audio
├── README.md
├── lib/
│   └── aframe-v1.5.0.min.js   ← copia local de A-Frame (respaldo sin internet)
└── assets/
    └── audio/                 ← tus pistas de música, ambientes y voces
```

La página intenta cargar A-Frame desde tres CDN y, si ninguno responde, usa la copia de `lib/`. Así funciona también sin internet, por ejemplo durante la presentación en el aula.

### Agregar música y audios propios

Sin archivos de audio, la música y los ambientes se generan en el navegador. Para usar tus pistas:

1. Copia los archivos `.mp3` en `assets/audio/`. Usa nombres sin espacios ni tildes.
2. Abre `index.html` y busca el objeto `AUDIO_FILES`, al inicio del segundo `<script>`.
3. Escribe la ruta de cada archivo entre las comillas. Por ejemplo:

```js
musica:          'assets/audio/musica_base.mp3',      // música de la cava (o de toda la experiencia)
musica_exterior: 'assets/audio/musica_exterior.mp3',  // opcional: música del viñedo, con fundido cruzado
```

| Clave | Uso |
|---|---|
| `musica` | Música de fondo. Si es la única pista, suena en loop durante toda la experiencia. |
| `musica_exterior` | Opcional. Al salir de la cava hace un fundido cruzado desde `musica`. |
| `amb_cava`, `amb_europa`, `amb_chile` | Reemplazan los ambientes generados. Siguen ubicados en el espacio 8D. |
| `voz_01` … `voz_05` | Locuciones de los nodos 1A, 1B, 2A, 2C y 2B. Con estos archivos la voz orbita en 8D alrededor del oyente. Los textos están en el objeto `NARR`. |

La música baja de volumen (*ducking*) mientras habla el narrador. Una clave vacía (`''`) usa el audio generado.

> ⚠️ Los audios **no cargan si abres `index.html` con doble clic** (`file://`), porque el navegador lo bloquea. Pruébalo con **Live Server** en VS Code o directamente en GitHub Pages.

### Música incluida

| Acto | Archivo | Pista original (Pixabay) | Por qué |
|---|---|---|---|
| Portada | `musica_intro.mp3` | *Dunes*, de **freesound_community** | Empieza casi en silencio y crece poco a poco, como una obertura. Está en **Si♭ menor**, tonalidad vecina del Fa menor de la cava, así que el paso a la primera escena suena natural. |
| 1 · Cava | `musica_cava.mp3` | *Ambient Piano & Pad*, de **juliush** | Piano y colchón cálido en **Fa menor**, oscuro e íntimo: acompaña la investigación sin tapar la voz. |
| 2 · Viñedo | `musica_vinedo.mp3` | *Solstice – Ambient Soundscape*, de **odennehy** | Más luminoso y abierto, en **Fa mayor**: la misma tónica que la cava, pero en modo mayor, refuerza el paso del error histórico al redescubrimiento. |

Las tres pistas están recortadas para hacer loop sin cortes y normalizadas al mismo volumen (−18 LUFS). La música de la portada suena con el primer clic (los navegadores bloquean el audio antes de cualquier interacción) o con el botón «♪ Activar música», y se desvanece al pulsar «Iniciar». Su ruta está en la constante `INTRO_MUSIC`, en el primer `<script>`. Al cruzar el portal, la música del viñedo empieza desde su inicio con un fundido cruzado de 2 s. Música bajo la [Licencia de contenido de Pixabay](https://pixabay.com/service/license-summary/).

## Solución de problemas

| Síntoma | Causa y solución |
|---|---|
| `AFRAME is not defined` | La librería no alcanzó a cargar. Esta versión ya espera a A-Frame antes de arrancar. Sube también la carpeta `lib/`. La vista previa de archivos de algunas apps (por ejemplo, la de Claude) bloquea scripts externos, así que pruébala en Chrome o Edge. |
| Los nodos no suenan o no hay música | Haz clic en «Iniciar» (el navegador exige una interacción para activar el audio) y revisa las rutas en `AUDIO_FILES`. |
| Las pistas mp3 no cargan | Revisa que el nombre coincida exactamente (mayúsculas incluidas) y no abras la página como `file://`. |

## Publicar en GitHub Pages

1. Sube `index.html`, `README.md` y las carpetas `lib/` y `assets/` a la raíz del repositorio.
2. Ve a **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
3. En uno o dos minutos el sitio queda disponible en `https://<usuario>.github.io/<repo>/`.

## Fuentes del relato

- *Hecho en Chile. 50 ideas, descubrimientos e innovaciones* (marco temático del concurso).
- Identificación de J.-M. Boursiquot en 1994 y reconocimiento oficial en Chile en 1998.
- Crisis de la filoxera (*Daktulosphaira vitifoliae*) en Francia desde 1863.
