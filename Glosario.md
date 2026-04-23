# Glosario

## Objetivo

Definir terminologia tecnica y operativa usada en MiFutbolC para reducir ambiguedad en uso y mantenimiento.

## Terminos

- Backup completo: exportacion integral del estado funcional del sistema para restauracion posterior.
- Build Debug: compilacion con simbolos y optimizaciones reducidas para diagnostico.
- Build Release: compilacion optimizada para ejecucion normal.
- DB de usuario: base SQLite aislada por perfil local.
- Entidad maestra: dato base que otras entidades referencian (camiseta, cancha, equipo).
- Exportacion por modulo: respaldo parcial centrado en un dominio funcional.
- Fallback ASCII: salida alternativa de caracteres para terminales sin soporte Unicode.
- Flujo de onboarding: secuencia minima de pasos para dejar operativo un perfil nuevo.
- Log de usuario: archivo de trazas asociado al perfil activo.
- Perfil local: identidad de usuario en modo multiusuario local.
- Registro de usuarios: base central con metadatos de perfiles locales.
- Restauracion segura: importacion controlada con copia previa y validacion posterior.
- Rotacion de backups: politica de conservar multiples copias historicas.
- Script de instalacion: automatizacion de build e instalacion por sistema operativo.
- Trazabilidad: capacidad de reconstruir acciones y errores a partir de logs y pasos reproducibles.

## Convenciones de uso en la wiki

- Los procedimientos usan pasos numerados.
- Los checklists representan criterios de aceptacion.
- Los marcadores CAPTURA son opcionales y no bloquean el flujo.

## Referencias cruzadas

- [Primeros Pasos](Primeros-Pasos)
- [Exportacion e Importacion](Exportacion-e-Importacion)
- [Compilacion para Desarrolladores](Compilacion-para-Desarrolladores)
- [FAQ y Solucion de Problemas](FAQ-y-Solucion-de-Problemas)
