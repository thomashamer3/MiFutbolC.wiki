# Base de Datos y Rutas

## Objetivo

Documentar el modelo de persistencia local y la ubicacion de artefactos por perfil de usuario.

## Alcance

- Bases SQLite por usuario.
- Registro de usuarios.
- Logs de actividad.

## Componentes de persistencia

- DB de usuario: mifutbol_<usuario>.db
- Registro de usuarios: users.db
- Log por usuario: mifutbol_<usuario>.log

## Ubicaciones por sistema operativo

Windows:

- %LOCALAPPDATA%\MiFutbolC\data\mifutbol_<usuario>.db
- %LOCALAPPDATA%\MiFutbolC\data\users.db
- %LOCALAPPDATA%\MiFutbolC\data\mifutbol_<usuario>.log

Linux y macOS:

- ./data/mifutbol_<usuario>.db
- ./data/users.db
- ./data/mifutbol_<usuario>.log

## Reglas de integridad

1. Priorizar estado activa/inactiva en entidades con historial.
2. Evitar borrado fisico cuando existan referencias de partidos.
3. Ejecutar backup previo a importaciones o cambios masivos.
4. Registrar maestros antes de eventos transaccionales.

## Verificacion y diagnostico

1. Confirmar perfil activo.
2. Confirmar archivo DB asociado.
3. Revisar log de usuario.
4. Ejecutar exportacion de control y comparar totales.

## Referencias cruzadas

- [Primeros Pasos](Primeros-Pasos)
- [Exportacion e Importacion](Exportacion-e-Importacion)
- [Glosario](Glosario)
