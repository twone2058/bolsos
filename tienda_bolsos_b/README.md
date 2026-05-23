# TaskFlow - Panel de Gestion de Tareas Personal

## Descripcion
TaskFlow es un panel de gestion de tareas personal tipo Kanban. Permite organizar tareas en tres estados: Pendiente, En Progreso y Completado. Disenado para uso personal, sin registro ni instalacion.

## Problema que resuelve
El 86% de las personas tiene problemas con la gestion del tiempo. Sin una herramienta visual clara, las tareas se acumulan y generan estres. TaskFlow resuelve esto con un tablero simple, visual e intuitivo.

## Caracteristicas
- Crear tareas con titulo y descripcion
- Mover tareas entre columnas con un click
- Eliminar tareas
- Persistencia de datos con localStorage
- Interfaz responsive para movil y desktop
- Sin registro ni instalacion

## Tecnologias
- HTML5
- CSS3
- JavaScript Vanilla
- localStorage para persistencia

## Como ejecutar
1. Clona el repositorio
2. Ejecuta: python3 -m http.server 8000 --directory src
3. Abre el navegador en: http://localhost:8000

## Estructura
- src/index.html: Interfaz principal del tablero
- src/styles.css: Estilos del panel
- src/app.js: Logica del tablero Kanban
- AGENTS.md: Reglas para agentes IA
- docs/ANALISIS_TECNICO.md: Analisis tecnico del proyecto
- prompts/HISTORIAL_PROMPTS.md: Historial de prompts usados

## Autor
Pedro Diaz - Universidad Cooperativa de Colombia - 2026
