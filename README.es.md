<div align="center">

<img src="assets/loading_purpura.svg" alt="Pantalla de carga de PurpuleIDE" width="240">

# PurpuleIDE

**Un mini IDE de bloques hecho con PenguinMod. Funciona en cualquier navegador, sin instalar nada.**

[English](README.md) · [Español](README.es.md)

</div>

---

## Acerca de

PurpuleIDE es un mini editor de bloques: eliges bloques de la paleta, los apilas debajo de `when start` y el programa se guarda como una lista de bloques en texto. Puedes exportar tu programa como texto e importarlo después.

## Características

- Paleta de bloques por categoría: **control**, **looks**, **movement**, **pen**
- Bloques de movimiento: `move () steps`, `rotate ↻ / ↺ ()`, `jump`, `go to x: y:`, `set x to`, `set y to`
- Bloques de lápiz: `pen up`, `pen down`, `stamp`, `clear`
- `move () steps` y `rotate ↻ / ↺` son editables (puedes cambiar los números)
- Carga rápida de proyectos
- Botón `delete last block` para borrar el último bloque
- **Exportar / Importar** programas como texto (al importar se valida cada bloque y te dice cuál no es oficial)
- Un solo archivo: abre `index.html` y listo

## Cómo usarlo

**En línea (GitHub Pages)**

1. Ve a **Settings → Pages**
2. Source: *Deploy from a branch* → `main` / `(root)`
3. Abre `https://X-Center-Officia.github.io/PurpuleIDE/`

**En local**

```bash
git clone https://github.com/X-Center-Officia/PurpuleIDE.git
cd PurpuleIDE
# abre index.html en tu navegador, o:
python3 -m http.server 8000   # y visita http://localhost:8000
```

## Importar / Exportar

1. Presiona **export** para obtener tu programa como texto (bloques separados por `|`).
2. Presiona **import**, pega el texto y confirma.
3. Deja el campo vacío para cancelar.

Si el texto trae un bloque que no existe en PurpuleIDE, la importación se cancela y se muestra el bloque no oficial.

## Estructura

```
PurpuleIDE/
├── index.html            # toda la app (build de PenguinMod Packager)
├── assets/
│   ├── import_purpura.svg    # botón "import" morado
│   └── loading_purpura.svg   # pantalla de carga morada
├── README.md
├── README.es.md
├── LICENSE
└── .nojekyll
```

## Historial de versiones

**V1.0**
- Primera versión

**V1.1**
- Se agregaron los bloques `go to x, y`, `set x to` y `set y to`
- Se arregló que importar no aceptaba `rotate 15 right`

**V1.2**
- Se arregló que al cancelar la importación se borraba todo tu código
- Se agregó la categoría **pen** con los bloques `pen up`, `pen down`, `stamp` y `clear`

**V1.3**
- Los proyectos cargan más rápido
- ¡`move 10 steps`, `rotate left` y `rotate right` ahora son editables!

## Créditos

Hecho por [X-Center-Officia](https://github.com/X-Center-Officia) (smallpig582 en PenguinMod). Hecho con [PenguinMod](https://penguinmod.com/) y PenguinMod Packager (basado en [Scratch](https://scratch.mit.edu/)).

## Licencia

MIT para el proyecto PurpuleIDE, ver [LICENSE](LICENSE). El código de terceros incluido en `index.html` conserva sus propias licencias.
