# Estado del trabajo (para retomar en una sesión nueva)

Última actualización: 12 de diciembre de 2026. Léelo al empezar, después de
`CLAUDE.md`, y actualízalo al terminar algo importante. **No pongas aquí datos de
estudiantes** (nombres, correos, identificaciones, notas): el repositorio es público.

## Repositorios del curso

| Repositorio | Qué es |
|---|---|
| `restrepo/calificador-examenes` (este, público) | Skills del calificador, banco de problemas y una carpeta por examen. |
| `restrepo/Fundamentacion_en_Fisica_Parcial_1` | Parcial 1 (preliminares y relatividad especial), xsim, etiqueta `parcial1`. Sincronizado con Overleaf. |
| `restrepo/Fundamentacion_en_Fisica_Parcial_2_2025-2` | Parcial 2 (dinámica newtoniana), xsim, `parcial2`. |
| `restrepo/FF_examen3` | Parcial 3 (electromagnetismo), xsim, `parcial3`. |
| `restrepo/exam_template` | Plantilla de examen en xsim; es el proyecto de Overleaf «Plantilla de examen (xsim)». Igual a `plantilla/examen.tex`. |
| `restrepo/aprendizaje-activo-con-ia` | Presentación y capacitación en metodologías activas; su `capacitacion/registro.json` dice qué metodologías están aprobadas. |
| `restrepo/fundamentacion_en_fisica` | Lecciones interactivas (GitHub Pages) y copia de respaldo de la skill `calificador-parcial` en `claude-kit/skills/`. |
| `restrepo/Derivaci-n-de-las-transformaciones-de-Lorentz` | Notas de clase (`main.tex`, sincronizado con Overleaf). |

`examenes/<examen>/examen.tex` es una copia del `main.tex` del repositorio de ese
examen: si el profesor cambia el examen en Overleaf, trae primero la versión nueva.

## Artefactos publicados

| Artefacto | Enlace | Visibilidad |
|---|---|---|
| Calificador Parcial 2 | https://claude.ai/artifact/8KsdGx1KRHBtw24Gysxzm3 | compartido; `#estudiante` para estudiantes |
| Calificador Parcial 3 | https://claude.ai/artifact/FeRKRs6K1XcyxhQRbPHddu | compartido con quien tenga el enlace |
| Calificaciones Parcial 2 | https://claude.ai/artifact/U4V365GWj6bn41MGrMYuTS | privado (datos de estudiantes) |
| Calificaciones Parcial 3 | https://claude.ai/artifact/Bm9hNwsgPNRp5NLg57GAAY | privado (datos de estudiantes) |

Las notas de calificación por estudiante del Parcial 3 (`notas-parcial-3.txt`, en
el formato de la sección 7 de la skill `calificador-parcial`) están en la carpeta
«Calificaciones Parcial 3 (Claude)» del Drive del curso:
https://drive.google.com/drive/folders/1mVeStsnBD0PLjIgPMtDJDuDoZXXEzoEU
Para regenerar la página, separa ese archivo en `notas_eN.txt`, descarga de nuevo
las fotos del formulario y corre `calificaciones.py`.

## Decisiones del profesor

- Formato de los exámenes: **xsim** (skill `banco-examenes`). Exámenes nuevos: copiar
  el proyecto de Overleaf de la plantilla.
- El repositorio es **público**: los problemas y soluciones no son reservados.
- La sincronización de problemas y soluciones con las notas de clase se hace **solo
  cuando el profesor lo pida explícitamente**.
- Calificación: las unidades solo se exigen en la respuesta final; antes de evaluar,
  se transcribe la respuesta del estudiante en LaTeX lo más literal posible.
- Parcial 3, problema 1 b): se aceptan 1591 o 1592 vueltas.
- Parcial 3, problema 4 a): se pide la expresión analítica sin reemplazar valores
  numéricos (aclaración añadida después de imprimir; las copias impresas del 26 de
  noviembre tenían el enunciado anterior).
- Los exámenes se reciben con el formulario de Google del curso:
  https://bit.ly/fundamentacionenfisica20 (las fotos quedan en Drive).
- Los correos al curso van en CCO con la skill `correo-estudiantes-curso`.

- **Registro de metodologías** (`restrepo/aprendizaje-activo-con-ia`, `capacitacion/registro.json`): solo se implementan las aprobadas. Aprobadas el 12 de diciembre de 2026 (Diego Restrepo, alcance general) e implementadas aquí:
  - E01, rutina de unidades SI: recuadro de indicaciones en `plantilla/examen.tex` (`\indicacionestrue`), criterio en el calificador y problemas en `examenes/banco-rutinas/`.
  - E02, justificación con principio, condición y conclusión: recuadro de indicaciones, criterio en el calificador y problemas `just-*` en `banco-rutinas`.
  - G06, corrección de exámenes: tipo de error por apartado en el calificador (`[tipo]` en las notas de la sección 7), hoja de corrección en las instrucciones del modo estudiante y `plantilla/hoja-correccion.tex`.
- Otras 10 fichas aprobadas el 12 de diciembre de 2026 (Diego Restrepo, alcance general) e implementadas aquí el 13 de diciembre:
  - E03, unidad de la respuesta final: indicación en la portada y criterio en el calificador.
  - E04, tabla «¿Quién empuja a quién?»: indicación en la portada, tabla de interacciones en la solución de `choque` de la plantilla, problema `inter-satelite` en `banco-rutinas` y criterio en el calificador.
  - E05, estrategia y entrega: recuadro `\ifestrategia` en la portada, propiedad `minutos` (se imprime junto a los puntos, `armar --minutos`) y aviso de páginas sin foto al calificar. Las preguntas de confirmación del formulario de Google de entrega las cambia el profesor.
  - E06, razonamiento de escala: problema `escala-coulomb` y criterio en el calificador.
  - G01, quiz semanal de recuperación: receta en la skill `banco-examenes` con `banco-rutinas`.
  - G02, práctica intercalada: línea `\ifacumulativo` en la portada, receta de taller intercalado y `"acumulativo"` en `examen.json`.
  - G03, solución por pasos: entornos `planteamiento` y `calculos` con `\solucionparcialtrue` (`armar --solucion-parcial`), solución por pasos de `caida` y problema `pasos-rampa`.
  - G07, examen en dos fases: colección `fase2`, `\hojafasegrupal` (`armar --fase2`) y `"fase2"` en `examen.json`, con la nota final máx(individual, 85 % individual + 15 % grupal) en el calificador.
  - G08, tutor de IA con salvaguardas: cuatro reglas en el chat de la página y en las instrucciones del estudiante, con `"gemelo"` en `examen.json`; `verificar.py` las comprueba.
  - G09, estructura del curso: criterios por tipo de apartado en la portada y `"tipo"` por apartado en `examen.json`, con el puntaje por tipo en el modo estudiante.
- Modo estudiante (12 de diciembre de 2026): las instrucciones ya no cierran con «quedo disponible para sus preguntas». El asistente invita a corregir juntos el examen desde el primer error, con una pregunta concreta, y acepta la corrección si la solución queda completa y sin errores (unidades, SI, aritmética, signos), sin exigir redacción exacta. Modelo: la autoevaluación real de un estudiante del Parcial 3.
- Modo profesor (12 de diciembre de 2026): «+ Agregar página» para respaldos y hojas adicionales (hasta 16). Si hay más fotos que el límite de imágenes por consulta de la cuenta (el del profesor parece ser 4), la página une hojas consecutivas lado a lado. Se puede calificar aunque falte una página impresa.

## Pendiente

- La plantilla cambió con las 10 fichas nuevas: hay que copiar `plantilla/examen.tex` al `main.tex` de `restrepo/exam_template` y al proyecto de Overleaf «Plantilla de examen (xsim)» para que sigan iguales.

- Parcial 3: el profesor revisa la calificación propuesta y decide los casos
  señalados en la página «Calificaciones Parcial 3» (páginas que no llegaron, un
  envío fuera de hora, una foto sin identificación).
