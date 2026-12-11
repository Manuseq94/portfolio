# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Portfolio público de Emanuel Sequeira: una vitrina en Markdown de sus proyectos, sin código, build, tests ni CI. Todo en español. Commits directos a `main`, estilo `docs: ...`.

## Estructura

- `README.md`: portada (stack y una ficha por proyecto con enlace a su README).
- `projects/<proyecto>/README.md`: documentación de vitrina de cada proyecto (qué es, funciones, stack, galería de capturas).
- Las capturas viven junto a cada README y **son copias** de las de cada proyecto; mantener los nombres de carpeta, que no son iguales:

| Proyecto | Repo de origen | Capturas en el origen | Capturas acá |
|---|---|---|---|
| ArboStock | `Manuseq94/ArboStock` | `imagenes/` (`scripts/capturas_readme.py`) | `projects/arbostock/imagenes/` |
| AUSEN | `Manuseq94/AUSEN` | `screenshots/` (`scripts/capturas_readme.py`) | `projects/ausen/screenshots/` |

## Actualizar capturas

Las capturas no se sincronizan solas. Se regeneran en el repo del proyecto (con datos ficticios, nunca de producción) y después se copian acá **solo los archivos que el README de este repo referencia**. El repo de origen puede tener imágenes viejas que acá no se usan; no copiarlas. Para ver cuáles se usan:

```bash
grep -o -E '(imagenes|screenshots)/[a-z_]+\.png' projects/<proyecto>/README.md | sort -u
```

Una imagen nueva en la galería implica agregarla también al README de acá.

## Al escribir o editar los READMEs

- Los READMEs de acá son versiones de vitrina escritas aparte, no copias de los del proyecto: no reemplazarlos por los del repo de origen.
- El código de los proyectos es privado (lo dice la portada). No enlazar a esos repos ni a sus badges de CI, ni a archivos internos (`docs/TECNICO.md`, `deploy/…`).
- No publicar datos operativos: URLs de servidores o bases, nombres de hosts, mails, credenciales, ni datos reales de la cooperativa o de empleados.
- Pueden quedar desfasados respecto de los proyectos (versiones en los badges, plataforma de despliegue, funciones nuevas). Antes de afirmar algo técnico, verificarlo en el repo del proyecto.
