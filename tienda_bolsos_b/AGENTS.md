# AGENTS.md

## Proposito
Este archivo define las reglas y parametros que debe seguir cualquier agente de IA que trabaje en este proyecto.

## Contexto del proyecto
- Nombre: TaskFlow
- Tipo: Panel de gestion de tareas personal tipo Kanban
- Publico: Usuarios de uso personal, global
- Tecnologia: HTML, CSS y JavaScript vanilla

## Reglas de codigo
- Usar solo HTML, CSS y JavaScript vanilla
- Sin frameworks externos (no React, no Vue, no Angular)
- Sin APIs externas ni dependencias de internet
- Comentarios y variables en español
- Identacion de 4 espacios
- Clases CSS en kebab-case

## Reglas del tablero Kanban
- Siempre mantener tres columnas: Pendiente, En progreso, Completado
- Las tareas solo avanzan en orden: Pendiente -> En progreso -> Completado
- No se puede retroceder una tarea
- Los datos deben persistir en localStorage

## Restricciones
- No conectar APIs externas
- No usar librerias de terceros
- No agregar autenticacion ni registro de usuarios
- No modificar la estructura de tres columnas
