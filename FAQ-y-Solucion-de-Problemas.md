# FAQ y Solucion de Problemas

## Objetivo

Concentrar incidencias frecuentes y procedimientos de resolucion verificables.

## Alcance

- Fallos de compilacion.
- Fallos de enlace.
- Diferencias de comportamiento entre entornos.

## Matriz de incidencias

### Error: cannot open output file Permission denied

1. Cerrar ejecutable y debugger.
2. Reintentar build.

### Error de enlace en dialogos nativos de archivo (Windows)

1. Agregar enlace a comdlg32 en el build.

### Error con sscanf_s en MinGW

1. Sustituir por parseo manual o sscanf portable fuera de _MSC_VER.

### Unicode no renderiza correctamente

1. Confirmar code page UTF-8 cuando aplique.
2. Usar fallback ASCII.

### Task de build invalido

1. Validar que el task apunte a script existente.
2. Usar Makefile como ruta de contingencia.

### Menu y documentacion desalineados

1. Verificar numeracion vigente en menu.c.
2. Actualizar README, manual y wiki.

## Protocolo de diagnostico rapido

1. Confirmar compilador y entorno.
2. Recompilar en limpio.
3. Verificar binario ejecutado.
4. Validar DB y perfil activo.
5. Revisar logs de usuario.
6. Ejecutar exportacion de control.

## Protocolo de escalamiento

Abrir issue incluyendo:

1. Sistema operativo y compilador.
2. Pasos exactos de reproduccion.
3. Error completo.
4. Modulo afectado y resultado esperado.

## Referencias cruzadas

- [Compilacion para Desarrolladores](Compilacion-para-Desarrolladores)
- [Base de Datos y Rutas](Base-de-Datos-y-Rutas)
- [Glosario](Glosario)
