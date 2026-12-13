# banco-rutinas

- **Curso:** Fundamentación en Física (302133), Universidad de Antioquia
- **Qué es:** banco de problemas cortos para quices semanales y talleres, no un examen. Los problemas practican rutinas aprobadas en el registro de metodologías de [`restrepo/aprendizaje-activo-con-ia`](https://github.com/restrepo/aprendizaje-activo-con-ia/tree/main/capacitacion):
  - **E01 · Unidades SI y potencias de diez:** `si-energia-placas`, `si-foton`, `si-solenoide-ma`, `si-gota`.
  - **E02 · Justificación con principio, condición y conclusión:** `just-masa-campo`, `just-masa-rampa`.
  - **E04 · Tabla de interacciones antes de la ley general:** `inter-satelite`.
  - **E06 · Razonamiento de escala con la expresión simbólica:** `escala-coulomb`.
  - **G03 · Solución por pasos justificados** (sirve de ejemplo resuelto y, con `--solucion-parcial`, de taller): `pasos-rampa`.
- **Fuente:** `examen.tex` (xsim, etiqueta `rutinas`), escrito en este repositorio; no tiene repositorio de Overleaf.
- **Calificador:** no aplica.

Para armar un quiz con la skill `banco-examenes`:

```bash
B=.claude/skills/banco-examenes/scripts/banco.py
python3 -B $B armar --ids "si-energia-placas|just-masa-campo" --etiqueta quiz --titulo "Quiz semanal" -o /tmp/banco/quiz.tex
```
