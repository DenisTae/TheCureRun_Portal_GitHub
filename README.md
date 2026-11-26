# YOU SEEM PRETTY SAD GAMES

**Videojuegos hechos en Unity 6, jugables en el navegador (WebGL) y publicados con GitHub Pages.** Proyecto de Game Development.

- **Portal unificado:** https://denistae.github.io/TheCureRun_Portal_GitHub/
- **YOU SEEM PRETTY SAD (página propia):** https://denistae.github.io/TheCureRun_Portal_GitHub/ysps/

## Videojuegos

| Videojuego | Género | Controles principales |
|---|---|---|
| YOU SEEM PRETTY SAD | Aventura narrativa 3D con minijuegos | WASD mover, E interactuar, J recuerdos, Esc pausa (cada nivel tiene sus controles) |
| The Cure Run | Endless runner 3D | ↑ saltar, ↓ agacharse, Esc pausa |
| Pretty Dead Girl: Olivia's Nightmare | Laberinto 3D | WASD/flechas mover, Shift correr, C cámara, Esc pausa |

Los juegos se integran **en secciones de la misma página**, sin redirecciones. Cada sección dispone de un botón **START** propio y no crea su reproductor WebGL hasta que se presiona.

---

## 🎀 YOU SEEM PRETTY SAD

Videojuego 3D narrativo con toques de terror psicológico. **Arivelle** siente que su habitación se ha vuelto más pequeña: hay demasiadas cosas que no consigue ordenar, y no son solo objetos. Una noche abre su diario y cada recuerdo se convierte en un capítulo jugable. Su reflejo, **El Eco**, la acompaña (y la persigue) en todos.

| Capítulo | Nombre | Género | Qué se hace |
|---|---|---|---|
| Prólogo / epílogo | La habitación | Exploración | Explorar el cuarto, abrir el diario y encontrar notas. |
| 1 | LESS | Tablero de casillas | Carrera contra El Eco sobre un tablero flotante con dados, bifurcaciones, portales y un minijuego de rompecabezas de 40 s. |
| 2 | THE CURE | Exploración y sigilo | Atravesar un hospital con linterna, ahuyentar fantasmas y abrir puertas. |
| 3 | STUPID SONG | Corredor infinito | Correr por una Nueva York nocturna en tres carriles: saltar, agacharse y cambiar de carril. |
| 4 | CIGARETTE SMOKE | Carrera de autos | Pista con forma de corazón: esquivar obstáculos, derrapar y llegar a la meta. |

### Controles

| Contexto | Teclas |
|---|---|
| Exploración (prólogo, nivel 2) | `WASD` mover · mouse mirar · `E` interactuar · `F` linterna · `Shift` correr |
| Nivel 1 (tablero) | clic en el dado o `Espacio` · `←` `→` + `Enter` elegir camino · `V` mapa |
| Nivel 3 (corredor) | `A`/`D` carril · `Espacio` saltar · `Ctrl` agacharse |
| Nivel 4 (carrera) | `W` acelerar · `S` frenar · `A`/`D` girar · `Espacio` derrapar |
| Siempre | `J` registro de recuerdos · `Esc` pausa y ajustes |

### Mecánicas principales

1. **Tres vidas por capítulo.** Al perderlas, el capítulo se reinicia.
2. **Registro de recuerdos.** Las notas halladas se guardan y completan la historia.
3. **El Eco como rival.** Cambia de comportamiento en cada nivel (rival en el tablero, fantasma en el hospital, sombra en la carretera).
4. **Minijuego de rompecabezas** con límite de tiempo en las casillas de recuerdo.

El juego es **100 % procedural**: modelos, escenarios, texturas y efectos se generan por código C#, sin importar modelos externos.

## Estructura del repositorio

```
.
├── index.html            Portal con The Cure Run y Pretty Dead Girl
├── css/ js/ fonts/ img/  Recursos del portal
├── juego/                Compilación WebGL de The Cure Run
└── ysps/                 Página propia de YOU SEEM PRETTY SAD
    ├── index.html        Página: historia, niveles, personajes, galería, tráiler y autores
    ├── juego/            Compilación WebGL del juego (Unity 6)
    ├── img/              Capturas e ilustraciones de los escenarios
    ├── trailer/          Tráiler del juego (MP4)
    └── docs/             Documento de diseño actualizado
```

## Cómo se exportó a la web

1. Unity 6 (6000.6.1f1) con URP, plataforma **WebGL**.
2. Menú `YSPS ▸ Exportar Web (WebGL)` (script `YSPSWebBuild.cs`): compresión **Gzip** con `decompressionFallback`, porque GitHub Pages no envía la cabecera `Content-Encoding` para los archivos comprimidos.
3. La compilación se copia a `ysps/juego/` y se carga desde un `index.html` propio con el cargador de Unity.
4. La página `ysps/index.html` crea el reproductor solo cuando se pulsa **START**, para que cargue rápido.

## Probar en local

Los archivos WebGL no funcionan con `file://`. Desde la raíz del repositorio:

```bash
python -m http.server 8000
# abrir http://localhost:8000/ysps/
```

## Integración técnica del portal

- `index.html`: portal único, diseño, menú, secciones y botones START.
- `juego/`: compilación WebGL de The Cure Run alojada en este repositorio.
- La sección Pretty Dead Girl utiliza su compilación WebGL publicada en `https://denistae.github.io/PrettyDeadGirl_Portal_GitHub/game/`, embebida en un iframe dentro del portal.
- Los iframes se crean al pulsar el START correspondiente, no al cargar el portal.

**Importante:** el segundo juego aún depende de su repositorio original para servir sus archivos WebGL. No hay que eliminar `PrettyDeadGirl_Portal_GitHub` hasta haber trasladado su carpeta `game/` a este repositorio.

## Autores

- **Denis Medrano Carrasco** — [github.com/DenisTae](https://github.com/DenisTae)
- **Ariana Patzi Gonzales** — [github.com/aritozs673-maker](https://github.com/aritozs673-maker)

Tecnologías: **Unity 6, C#, URP, WebGL, HTML, CSS, JavaScript y GitHub Pages**.

> La tipografía manuscrita de la página de YOU SEEM PRETTY SAD proviene de Google Fonts (licencia OFL).
