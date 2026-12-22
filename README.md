# Visor de ausentismo · SG-SST

Aplicación web de un solo archivo para analizar las respuestas de un formulario de Google Forms sobre ausentismo laboral. Calcula el **indicador de ausentismo por causa médica** que exige la Resolución 0312 de 2019 (Colombia) y un conjunto de **indicadores internos**, y genera dos reportes separados: uno **externo para la ARL** y otro **interno** para la organización.

**[Ver demo en vivo →](https://francode8.github.io/visor-ausentismo/#demo)** (datos ficticios)

![Resumen del visor](docs/captura-resumen.png)

## El problema

Una ONG registraba las novedades de su equipo (permisos, incapacidades, trabajo en casa) con un formulario de Google Forms. Con las respuestas en una hoja de cálculo no era fácil:

- reportar a la ARL el indicador mensual y anual que pide la norma;
- comparar áreas de distinto tamaño o responder preguntas sobre una persona puntual;
- detectar errores de registro (duplicados, mes marcado distinto a la fecha, áreas inconsistentes).

## Qué hace

| Función | Detalle |
|---|---|
| Carga de datos | Arrastra el `.xlsx` o `.csv` exportado de Google Forms. El archivo se procesa en el navegador; nada se envía a internet. |
| Indicador externo (ARL) | `(días de incapacidad común o laboral ÷ días de trabajo programados) × 100`, mensual y anual. Los días programados se calculan con los días hábiles de cada mes y los festivos de Colombia (Ley 51 de 1983). Las incapacidades que cruzan de mes se reparten entre los meses. |
| Indicadores internos | Tasa general de ausentismo, ausentismo no médico, frecuencia, severidad, permisos por persona y análisis por área **proporcional al tamaño de cada equipo**. |
| Texto de análisis | Redacta automáticamente la lectura del periodo (áreas con más permisos por persona, personas con mayor participación, día y tipo más frecuentes). |
| Filtros | Año, meses, área, persona y tipo de novedad. Todos los indicadores se recalculan. |
| Consulta por persona | Historial, gráficas y ficha individual imprimible. |
| Calidad de datos | Marca posibles duplicados, fechas inconsistentes, áreas distintas a la habitual y duraciones por rango que requieren validación. |
| Validación | Permite registrar los días reales del certificado de incapacidad; se guardan en el navegador. |
| Exportación | Reporte externo (sin nombres), reporte interno, ficha por persona (PDF vía impresión) y CSV para Excel. |

<table>
<tr>
<td><img src="docs/captura-arl.png" alt="Indicador ARL"></td>
<td><img src="docs/captura-interno.png" alt="Indicadores internos"></td>
</tr>
<tr>
<td align="center">Indicador externo (Res. 0312 de 2019)</td>
<td align="center">Indicadores internos y análisis por área</td>
</tr>
</table>

## Decisiones técnicas

- **Un solo archivo HTML, sin servidor ni instalación.** El equipo usuario no es técnico: basta con abrirlo en el navegador en Windows o Mac. Funciona sin conexión.
- **Privacidad por diseño.** Los datos de salud nunca salen del equipo. La política de seguridad de contenido (CSP) bloquea cualquier conexión externa, y el reporte para la ARL no incluye nombres.
- **Sin frameworks.** JavaScript puro, gráficas en SVG generadas a mano (se imprimen nítidas en PDF) y [JSZip](https://stuk.github.io/jszip/) embebido para leer `.xlsx`.
- **Supuestos explícitos y editables.** El formulario pide la duración por rangos («de 3 a 7 días»), así que los días se estiman con una tabla que se puede ajustar, y cada estimación queda señalada hasta que se valida con el certificado.

## Uso

1. Abre `index.html` en el navegador (o la [demo](https://francode8.github.io/visor-ausentismo/#demo)).
2. Carga el archivo de respuestas, o pulsa **Probar con datos de ejemplo**.
3. En **Configuración**, revisa el área de cada persona y los días por duración.
4. En **Indicador ARL**, registra los días validados de cada incapacidad.
5. Exporta con **Reporte externo (ARL)** o **Reporte interno** → Imprimir → Guardar como PDF.

El formulario esperado tiene estas columnas: `Nombre del colaboradxr`, `Área o departamento`, `Tipo de ausencia médica`, `Tipo de permiso`, `Mes de la novedad`, `Fecha de la novedad` y `Duración de la ausencia`. Hay un ejemplo en [`demo/respuestas-ejemplo.csv`](demo/respuestas-ejemplo.csv).

## Datos

Todos los nombres, áreas y registros de este repositorio son **ficticios**. La herramienta se desarrolló para una organización real, pero sus datos no forman parte del proyecto.

## Licencia

MIT. JSZip se distribuye bajo licencia MIT (o GPLv3, a elección).
