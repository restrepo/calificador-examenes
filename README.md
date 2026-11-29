# Calificador de exámenes · Fundamentación en Física

Sistema para preparar, calificar y retroalimentar los exámenes del curso
**Fundamentación en Física** (302133, Universidad de Antioquia) con Claude.

Para cada examen se construye una página **«Calificador»**, publicada como
artefacto de claude.ai, con dos modos:

- **Profesor:** se suben las fotos del examen resuelto; Claude lee las
  respuestas y propone los puntos de cada apartado según la rúbrica, con una
  justificación. El profesor corrige y la nota se recalcula. Las notas se
  copian como tabla para la hoja de notas.
- **Estudiante** (el mismo enlace con `#estudiante`): una guía para pedir
  retroalimentación a Claude, ChatGPT o Gemini con los enunciados, las
  soluciones, la rúbrica y las convenciones de LaTeX del curso. Funciona con
  cuentas gratuitas.

## Empezar desde un chat nuevo de Claude

Ver [`COMENZAR.md`](COMENZAR.md): instrucciones para Claude Code (en la web,
el escritorio o la terminal) y para un chat de claude.ai sin acceso al
repositorio.

La versión corta, en una sesión de Claude Code con este repositorio:

> Vamos a trabajar en el examen `parcial-3-2026-1` de electromagnetismo. Te
> paso el LaTeX con las soluciones. Prepara el calificador.

## Contenido

```
CLAUDE.md                         instrucciones que Claude lee al abrir el repositorio
COMENZAR.md                       cómo arrancar desde un chat nuevo
ESTADO.md                         estado actual: repositorios, artefactos y decisiones
.claude/skills/
  calificador-parcial/            plantilla del calificador, scripts y ejemplo
  imagen-a-latex-manuscrito/      foto de examen resuelto → LaTeX (manuscrito marcado)
  completar-documento-latex/      fragmento LaTeX → documento y PDF
  correo-estudiantes-curso/       correo a los estudiantes en CCO
  banco-examenes/                 banco de problemas (xsim): listar, PDF del banco, armar exámenes
plantilla/examen.tex              plantilla de examen en xsim: banco de problemas y soluciones conmutables
examenes/<examen>/                un examen: examen.tex, examen.json y su ficha README.md
  parcial-1-2025-2/               Parcial 1, preliminares y relatividad especial
  parcial-2-2025-2/               Parcial 2, dinámica newtoniana
  parcial-3-2025-2/               Parcial 3, electromagnetismo
scripts/nuevo_examen.py           crea la carpeta de un examen nuevo
scripts/empaquetar_skills.py      empaqueta las skills en dist/
dist/                             skills empaquetadas (.skill) para subir a claude.ai
```

## Banco de problemas

**Plantilla recomendada para exámenes nuevos:** el proyecto de Overleaf
[Plantilla de examen (xsim)](https://www.overleaf.com/project/6b0862db0a86c5748e890b7f/share#9b7bf43e27cdfb83fce83ef8612a49fe7169d6c17608c4f7)
sincronizado con el repositorio [`restrepo/exam_template`](https://github.com/restrepo/exam_template).
Haga una copia del proyecto para cada examen nuevo («Copy project» en Overleaf) y
escriba ahí los problemas en formato xsim. Es la misma plantilla que
`plantilla/examen.tex`.

Los exámenes están en formato [xsim](https://ctan.org/pkg/xsim): cada problema
es un entorno `exercise` con su solución, su `ID`, sus puntos y una etiqueta
(`tags`). El examen imprime solo los problemas con su etiqueta; los demás
(`tags={banco}`) quedan guardados. Con la skill `banco-examenes`:

```bash
B=.claude/skills/banco-examenes/scripts/banco.py
python3 -B $B listar                                   # todos los problemas
python3 -B $B banco -o /tmp/banco/banco.tex            # PDF del banco con soluciones
python3 -B $B armar --ids "caida,impulso|coulomb-nulo" --titulo "Quiz" -o /tmp/quiz/quiz.tex
python3 -B $B armar --ids "caida,impulso|coulomb-nulo" --soluciones -o /tmp/quiz/quiz-sol.tex
```

## Flujo de un examen

1. `python3 -B scripts/nuevo_examen.py parcial-3-2026-1 --tema electromagnetismo --paginas 4`
2. Poner el LaTeX del examen con soluciones en `examenes/parcial-3-2026-1/examen.tex`.
3. Claude escribe `examen.json` (problemas, apartados y puntos) y construye el
   calificador:
   ```bash
   KIT=.claude/skills/calificador-parcial
   python3 -B $KIT/scripts/construir.py examenes/parcial-3-2026-1/examen.json /tmp/calificador.html
   python3 -B $KIT/scripts/verificar.py /tmp/calificador.html /tmp/caps
   ```
4. Claude lo publica como artefacto y anota el enlace en la ficha del examen.

### Ejemplo: recibir los exámenes con un formulario de Google

Para el Parcial 2 (2025-2) los estudiantes subieron las fotos de las páginas de
su examen resuelto con el formulario de Google del curso:
<https://bit.ly/fundamentacionenfisica20>.
Las fotos de cada respuesta se calificaron con el calificador, en modo profesor,
y luego se reunieron en una página de calificaciones (para el Parcial 3, con
`calificaciones.py`; ver la sección 7 de la skill `calificador-parcial`). El mismo formulario sirve
para los exámenes siguientes. Las respuestas del formulario (fotos y correos) se
quedan en Google Drive y no se suben a este repositorio.

Requisitos para construir y verificar: Python 3, `npm` (descarga KaTeX
0.16.9) y `playwright` con Chromium. Para compilar los exámenes: TeX Live con
`texlive-lang-spanish`.

## Privacidad

Aquí no se suben fotos de exámenes resueltos, notas, nombres, correos ni
números de identificación de estudiantes. El repositorio es **público**: los
problemas y sus soluciones no son reservados, y con el tiempo se sincronizarán
con las notas de clase (`restrepo/Derivaci-n-de-las-transformaciones-de-Lorentz`).
Lo único que no se publica nunca son los datos de los estudiantes.

## Relacionado

- Lecciones interactivas del curso: <https://restrepo.github.io/fundamentacion_en_fisica/>
- Notas del curso (LaTeX): `restrepo/Derivaci-n-de-las-transformaciones-de-Lorentz`
- Ejemplos reales del modo estudiante: sección 6 de
  `.claude/skills/calificador-parcial/SKILL.md`.
