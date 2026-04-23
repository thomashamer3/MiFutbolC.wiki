# Contribuir

## Objetivo

Definir el flujo estandar para contribuciones tecnicas con trazabilidad y bajo riesgo de regresion.

## Alcance

- Cambios funcionales y de mantenimiento.
- Ajustes de build y documentacion.

## Flujo de contribucion

1. Crear rama por feature o fix.
2. Implementar cambios acotados por modulo.
3. Compilar en Debug y Release.
4. Validar flujo funcional afectado.
5. Actualizar wiki y changelog.

## Criterios de aceptacion

1. Build sin errores.
2. Menu principal sin regresiones.
3. Persistencia por usuario consistente.
4. Validaciones de entrada en nuevas rutas.
5. Caso de prueba manual cuando se modifique export/import.

## Criterios de mantenimiento

1. Nombres y responsabilidades claras por archivo.
2. Evitar duplicacion de logica.
3. Centralizar helpers transversales en utils cuando aplique.
4. Preferir cambios incrementales sobre refactors masivos.

## Sincronizacion obligatoria

Si se agrega un modulo nuevo:

1. Actualizar menu.
2. Actualizar Makefile.
3. Actualizar scripts de instalacion.
4. Actualizar documentacion funcional y tecnica.

## Referencias cruzadas

- [Compilacion para Desarrolladores](Compilacion-para-Desarrolladores)
- [Arquitectura del Proyecto](Arquitectura-del-Proyecto)
- [Changelog](Changelog)
