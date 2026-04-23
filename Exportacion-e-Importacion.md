# Exportacion e Importacion

## Objetivo

Definir procedimientos de respaldo y restauracion con enfoque de integridad y recuperacion.

## Alcance

- Exportaciones por modulo y completas.
- Importaciones multiformato y restauracion controlada.
- Validacion posterior a la restauracion.

## Matriz de formatos

- CSV: intercambio tabular.
- JSON: respaldo estructurado y portable.
- HTML: reporte legible.
- TXT: salida textual.
- PDF: informe consolidado.

## Procedimiento de backup semanal

1. Abrir Ajustes y entrar en Exportacion.
2. Ejecutar exportacion completa.
3. Exportar Partidos y Estadisticas en JSON.
4. Confirmar existencia de archivos en destino.
5. Etiquetar respaldo con fecha.

## Procedimiento de restauracion segura

1. Crear copia del estado actual.
2. Importar en orden: maestros, partidos, lesiones, estadisticas.
3. Validar dashboard y totales globales.
4. Verificar ultimos partidos y metricas clave.
5. Revertir a copia previa si la validacion falla.

## Checklist de control

1. Mantener al menos tres backups historicos.
2. Confirmar estructura de archivos antes de importar.
3. Registrar fecha y alcance de cada restauracion.

## Marcadores de captura (opcional)

- CAPTURA: Menu de exportacion.
- CAPTURA: Resultado de exportacion completada.
- CAPTURA: Menu de importacion.
- CAPTURA: Verificacion post-restauracion en dashboard.

## Referencias cruzadas

- [Base de Datos y Rutas](Base-de-Datos-y-Rutas)
- [FAQ y Solucion de Problemas](FAQ-y-Solucion-de-Problemas)
- [Glosario](Glosario)
