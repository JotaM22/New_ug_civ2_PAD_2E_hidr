# Directivas v8 — informe de pregrado

Leer NORMAS_FORMATO.md, SEMANTICA_DOCUMENTO.md y PROMPT_PRODUCCION_FINAL.md. Mantener un único main.tex. La guía PAD2E Norte determina el contenido técnico. El informe de Morales Rivas y Pintado López es referencia de preliminares, no fuente de datos.

Separación estricta: el chat contiene auditoría, dudas, ausencias y decisiones del investigador; los archivos de tesis contienen solo contenido académico sustentado y elementos institucionales. No crear archivos de observaciones ni incluir marcas editoriales incluso en comentarios TeX. No trasladar contenido de Last Planner System. No inventar datos, citas, resultados, firmas ni nombres. X% es el campo de similitud solicitado.

Verificar correspondencia entre problemas, objetivos, hipótesis técnicas, variables, dimensiones, indicadores, instrumentos, procedimiento, resultados y conclusiones. Aplicar las 17 preguntas del asesor riguroso. Unidad argumental, terminología estable, conectores pertinentes, economía de lenguaje y APA 7. Usar pasado para procedimientos ejecutados y presente para fundamentos. No presentar como obtenido lo que no se ha ejecutado. Registrar origen documental, adoptado, estimado o calculado de magnitudes relevantes.

El contenido se modifica en main.tex y sus archivos incluidos; datos institucionales en datos.tex. estructura.sty define tipos semánticos; estilos.sty y tablas.sty controlan su representación. No duplicar números ni simular jerarquías con espacios manuales. Usar gradoPortada y bloqueTituloPortada. No añadir vspace por caso; usar listaTrasTitulo inmediatamente después de título y listaNormal en el cuerpo.

Tablas: tabularx a linewidth, sin sangría, título semántico, fuente separada. Para matrices cerrar borde y división de variables con hline; cline solo dentro de bloque. Encabezado Indicador en singular, indicadores mediante celdaIndicadores. Cronograma semanal con meses agrupados, fechas documentadas. Presupuesto institucional de seis columnas: Clasificador MEF, Rubro, Cantidad, P. unitario (S/), Total (S/), Financia. Paisaje: thispagestyle{empty}, paginaHorizontalCentro, ancho útil. Referencias: iniciarReferencias y referencia, URL en fuente principal.

Mantener XeLaTeX y Times New Roman real. Revisar títulos consecutivos, listas, tablas, índices y desbordamientos. Compilar dos pasadas y verificar PDF real cuando se solicite compilación. No afirmar validación visual si no se efectuó. No versionar PDF compilado ni auxiliares. Un cambio lógico por commit.
