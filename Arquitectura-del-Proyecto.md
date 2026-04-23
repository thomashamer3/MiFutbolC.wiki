# Arquitectura del Proyecto

## Objetivo

Describir la arquitectura funcional y tecnica de MiFutbolC para facilitar mantenimiento y evolucion.

## Alcance

- Componentes base de aplicacion.
- Modulos de dominio.
- Persistencia y flujo de ejecucion.

## Componentes nucleares

- Inicio y ciclo principal: main.c
- Router de navegacion: menu.c
- Capa de persistencia y contexto: db.c
- Utilidades transversales: utils.c
- Configuracion: settings.c

## Modulos de dominio

- Gestion deportiva: camiseta.c, cancha.c, equipo.c, partido.c
- Salud y bienestar: lesion.c, bienestar.c, carrera.c
- Organizacion: torneo.c, temporada.c, recordatorios.c, calendario.c
- Analitica: estadisticas_*.c, analisis.c, records_rankings.c, entrenador_ia.c
- Finanzas y logros: financiamiento.c, logros.c
- Inventario: colecciones.c
- Audio: musica.c, musica_helpers.c, miniaudio.h

## Capa de datos

- SQLite embebido: sqlite3.c, sqlite3.h
- JSON para intercambio: cJSON.c, cJSON.h
- PDF de reportes: pdfgen.c, export_pdf.c

## Flujo de ejecucion

1. Inicializacion de aplicacion.
2. Resolucion de perfil y DB de usuario.
3. Carga de ajustes y estado.
4. Ejecucion de modulos funcionales.
5. Persistencia de transacciones y export/import.

## Convenciones de arquitectura

1. Preservar historial con estado activa/inactiva.
2. Mantener sincronia entre menu, Makefile y scripts.
3. Usar fallback ASCII cuando no exista soporte Unicode.

## Referencias cruzadas

- [Base de Datos y Rutas](Base-de-Datos-y-Rutas)
- [Compilacion para Desarrolladores](Compilacion-para-Desarrolladores)
- [Contribuir](Contribuir)
