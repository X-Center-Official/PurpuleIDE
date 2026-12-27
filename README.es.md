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

- Paleta de bloques por categoría: **control**, **looks**, **movement**
- Bloques de movimiento: `move () steps`, `rotate ↻ / ↺ 15`, `jump`, `go to x: y:`, `set x to`, `set y to`
- Botón `delete last block` para borrar el último bloque
- **Exportar / Importar** programas como texto (al importar se valida cada bloque y te dice cuál no es oficial)
- Un solo archivo: abre `index.html` y listo

## Cómo usarlo

**En línea (GitHub Pages)**

1. Ve a **Settings → Pages**
2. Source: *Deploy from a branch* → `main` / `(root)`
3. Abre `https://<tu-usuario>.github.io/PurpuleIDE/`

**En local**

```bash
git clone https://github.com/<tu-usuario>/PurpuleIDE.git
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

| Versión | Notas |
|---------|-------|
| 1.0 | Primera versión |
| 1.1 | Se agregaron `go to x,y`, `set x to` y `set y to`. Se arregló que importar no aceptaba `rotate 15 right` |

## Créditos

Hecho con [PenguinMod](https://penguinmod.com/) y PenguinMod Packager (basado en [Scratch](https://scratch.mit.edu/)).

## Licencia

MIT para el proyecto PurpuleIDE, ver [LICENSE](LICENSE). El código de terceros incluido en `index.html` conserva sus propias licencias.
