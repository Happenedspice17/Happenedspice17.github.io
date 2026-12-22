<div align="center">

<img src="docs/assets/banner.svg" alt="Carlos Emiliano · página personal" width="100%">

### Landing page personal estilo Apple, minimalista: ingeniería mecatrónica, mentoría FRC y proyectos

![Estado](https://img.shields.io/badge/estado-publicado_mar_2026-2ea44f?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML_·_CSS_·_JS-vanilla-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Pages](https://img.shields.io/badge/GitHub_Pages-happenedspice17.github.io-222?style=for-the-badge&logo=github)
![Idioma](https://img.shields.io/badge/sitio-en_inglés-0ea5e9?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Inicio rápido](#-inicio-rápido)
- [Ramas](#-ramas)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Sitio personal en **https://happenedspice17.github.io/**, hecho con HTML, CSS y JS sin frameworks (animaciones al hacer scroll y navegación suave). El contenido sale del CV (`CV.md`) y está en inglés.

```mermaid
flowchart LR
  CV[CV.md] --> H[index.html]
  H --- C[style.css<br/>diseño Apple Cozy]
  H --- J[script.js<br/>scroll y reveal]
  H -- push --> P[GitHub Pages]
```

| Sección | Tema |
|---|---|
| Hero | presentación |
| About | *Engineering with Action* |
| Experience | mentoría en FRC Panteras |
| Projects | conversión CAN Bus de impresoras 3D |
| Skills | competencias técnicas e idiomas |

## 🚀 Inicio rápido
```bash
git clone https://github.com/Happenedspice17/Happenedspice17.github.io
cd Happenedspice17.github.io
python3 -m http.server 8000     # http://localhost:8000
```

## 🌿 Ramas
| Rama | Qué tiene |
|---|---|
| `main` | sitio (versión del 6 mar 2026) y archivos del repo |
| `gh-pages` | versión más nueva del sitio (7 commits adelante de `main`); ahí empuja `npm run deploy` |

## 🗂️ Estructura
```
index.html · style.css · script.js   el sitio
CV.md                                CV fuente del contenido
Memory.md · Changes.md               notas y bitácora del proyecto
package.json                         script deploy (git push --force a gh-pages)
docs/assets/ · tools/                README y mapa para Claude (no los usa el sitio)
```

## 🤖 Para Claude y otras IAs
Lee [`MAPA.md`](MAPA.md) y [`CLAUDE.md`](CLAUDE.md). No cambies el contenido del sitio ni el CV sin que Charles lo pida.

## 📄 Licencia
Sin licencia publicada. © 2026 Carlos Emiliano Escamilla Garibay.
