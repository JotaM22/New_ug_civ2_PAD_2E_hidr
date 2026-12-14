# Contrato semántico v8

Contenido: main.tex, datos.tex y archivos incluidos. Estructura: estructura.sty. Presentación: estilos.sty y tablas.sty.

| Elemento | Comando |
|---|---|
| Carátula | portadaInforme, encabezadoInstitucional |
| Grado y título | gradoPortada, bloqueTituloPortada |
| Preliminar | preliminar |
| Hoja reservada | hojaReservada |
| Capítulo, sección, apartado | capituloInforme, seccionInforme, apartadoInforme |
| Plan: niveles 1, 2, 3 | tituloPlan, subtituloPlan, apartadoPlan |
| Subtítulo seguido de tabla | subtituloPlanConTabla |
| Lista tras título, normal, recursos | listaTrasTitulo, listaNormal, listaRecursos |
| Leyendas automáticas | leyendaTabla, leyendaFigura, caption |
| Fuente y referencia | fuenteTabla, referencia |
| Índices | indiceContenido, indiceTablas, indiceFiguras |

Los argumentos de títulos contienen solo etiquetas sin números manuales. Capítulos romanos y secciones arábigas compuestas; los contadores del plan son independientes. Las listas aportan su propio espacio. No añadir vspace al encabezado. Las leyendas alimentan los índices. Tablas a linewidth, matrices con bordes y agrupaciones e indicadores individuales mediante celdaIndicadores. La presentación de portada y firmas reside en estilos.sty.
