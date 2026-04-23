# Compilacion para Desarrolladores

## Objetivo

Definir el procedimiento tecnico de compilacion, ejecucion y verificacion para desarrollo local.

## Alcance

- Build con Makefile en modos Release y Debug.
- Ejecucion local.
- Verificacion funcional minima.

## Procedimiento con Makefile

1. Build Release:

```bash
make
```

2. Build Debug:

```bash
make BUILD_TYPE=Debug
```

3. Build Release con optimizacion nativa:

```bash
make ENABLE_NATIVE=1
```

4. Ejecucion:

```bash
make run
```

## Parametros de build

- CC: compilador objetivo.
- BUILD_TYPE: Release o Debug.
- ENABLE_NATIVE: habilita optimizacion nativa en Release.

## Dependencias de enlace

- Base: hpdf, zlib, libpng, math.
- Audio Linux: pthread, dl.
- Audio macOS: CoreAudio, AudioToolbox, CoreFoundation.

## Build en Windows

```powershell
mingw32-make
```

Si aparece error de bloqueo del ejecutable, cerrar proceso y recompilar.

## Build en IDE (CodeBlocks)

1. Abrir MiFutbolC.cbp.
2. Compilar con Ctrl+F9.
3. Ejecutar con F9.

## Checklist post-build

1. Inicio correcto del binario.
2. Login multiusuario operativo.
3. Recorrido basico del menu principal.
4. Exportacion minima para validar IO.

## Referencias cruzadas

- [Instalacion](Instalacion)
- [FAQ y Solucion de Problemas](FAQ-y-Solucion-de-Problemas)
- [Arquitectura del Proyecto](Arquitectura-del-Proyecto)
