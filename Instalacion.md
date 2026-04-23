# Instalacion

## Objetivo

Definir el procedimiento de instalacion y compilacion de MiFutbolC en Windows, Linux y macOS.

## Alcance

- Instalacion por script.
- Compilacion con Makefile.
- Verificacion de salida funcional.

## Prerrequisitos

- Compilador C compatible con C11 (GCC o MinGW).
- Herramienta make.
- Dependencias de enlace: hpdf, zlib, libpng, math.

## Procedimiento

### Windows

1. Ejecutar instalacion por consola:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

2. Opciones operativas:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -BuildType Debug
powershell -ExecutionPolicy Bypass -File .\install.ps1 -SkipBuild
```

3. Alternativa con Makefile:

```powershell
mingw32-make
mingw32-make BUILD_TYPE=Debug
```

### Linux y macOS

1. Ejecutar script del proyecto:

```bash
chmod +x Instalador-Linux.sh
./Instalador-Linux.sh
```

2. Modos operativos:

```bash
./Instalador-Linux.sh --debug
./Instalador-Linux.sh run
```

3. Alternativa con Makefile:

```bash
make
make BUILD_TYPE=Debug
make run
```

## Verificacion

1. Validar generacion del ejecutable MiFutbolC (o MiFutbolC.exe).
2. Confirmar apertura del flujo de login multiusuario.
3. Ejecutar una navegacion basica por menu principal sin errores.

## Referencias cruzadas

- [Primeros Pasos](Primeros-Pasos)
- [Compilacion para Desarrolladores](Compilacion-para-Desarrolladores)
- [FAQ y Solucion de Problemas](FAQ-y-Solucion-de-Problemas)
