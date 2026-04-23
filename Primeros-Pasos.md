# Primeros Pasos

## Objetivo

Establecer el flujo operativo minimo para dejar un perfil funcional en MiFutbolC.

## Alcance

- Primer inicio y perfil local.
- Configuracion inicial.
- Carga de datos base y validacion.

## Procedimiento

### Inicio de perfil

1. Ejecutar MiFutbolC.
2. Crear o seleccionar perfil local.
3. Confirmar apertura de DB asociada al perfil.

### Rutas de datos por sistema

Windows:

- %LOCALAPPDATA%\MiFutbolC\data\mifutbol_<usuario>.db
- %LOCALAPPDATA%\MiFutbolC\data\users.db
- %LOCALAPPDATA%\MiFutbolC\data\mifutbol_<usuario>.log

Linux y macOS:

- ./data/mifutbol_<usuario>.db
- ./data/users.db
- ./data/mifutbol_<usuario>.log

### Configuracion inicial

1. Ajustar idioma y tema en Ajustes.
2. Confirmar carpeta de exportaciones e importaciones.
3. Crear primera camiseta y primera cancha.
4. Crear equipo base.
5. Registrar partido de prueba.

## Checklist de aceptacion

1. Perfil local activo.
2. DB y log creados para el usuario.
3. Al menos una camiseta y una cancha registradas.
4. Al menos un equipo y un partido cargados.
5. Exportacion de respaldo ejecutada.

## Marcadores de captura (opcional)

- CAPTURA: Login multiusuario.
- CAPTURA: Menu principal.
- CAPTURA: Alta de camiseta.
- CAPTURA: Registro de partido.
- CAPTURA: Exportacion de respaldo.

## Referencias cruzadas

- [Guia del Menu Principal](Guia-del-Menu-Principal)
- [Base de Datos y Rutas](Base-de-Datos-y-Rutas)
- [Exportacion e Importacion](Exportacion-e-Importacion)
