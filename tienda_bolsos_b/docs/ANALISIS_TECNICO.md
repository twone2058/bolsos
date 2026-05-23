# Documento de Analisis Tecnico
## TaskFlow - Panel de Gestion de Tareas Personal

## 1. Definicion del Problema
Las personas enfrentan dificultades para organizar sus tareas diarias de manera efectiva. El 86% de los estudiantes y usuarios personales reportan problemas con la gestion del tiempo. La falta de un sistema visual claro genera olvidos, acumulacion de pendientes y sensacion de descontrol. Las herramientas existentes son complejas, requieren registro o tienen curvas de aprendizaje altas.

## 2. Solucion Propuesta
TaskFlow es un panel Kanban de uso personal que permite organizar tareas en tres estados: Pendiente, En Progreso y Completado. Funciona directamente en el navegador sin registro ni instalacion.

## 3. Usuarios
- Personas con multiples responsabilidades personales
- Estudiantes con tareas y proyectos
- Cualquier persona que quiera organizar su dia

## 4. Justificacion Tecnica

### Por que HTML/CSS/JavaScript vanilla?
- Sin dependencias externas ni costos
- Funciona en cualquier navegador
- Facil de mantener y escalar
- Carga instantanea

### Por que localStorage?
- Persiste datos sin necesidad de servidor
- Funciona completamente offline
- Sin costos de base de datos

## 5. Requisitos Funcionales
- RF-01: Crear tareas con titulo y descripcion
- RF-02: Tres columnas Kanban siempre visibles
- RF-03: Mover tareas entre columnas con un click
- RF-04: Eliminar tareas
- RF-05: Persistencia de datos al recargar

## 6. Requisitos No Funcionales
- RNF-01: Tiempo de respuesta menor a 1 segundo
- RNF-02: Interfaz responsive movil y desktop
- RNF-03: Funcionar completamente offline
- RNF-04: Sin registro ni autenticacion

## 7. Analisis de Impacto
- Reduccion de tareas olvidadas
- Mayor claridad visual de pendientes
- Reduccion de estres por desorganizacion
- Aumento de productividad personal

## 8. Limitaciones
- Sin colaboracion multiusuario
- Sin fechas limite ni recordatorios
- Sin sincronizacion entre dispositivos

## 9. Reflexion sobre uso de IA
Claude fue usado para definir la problematica, estructurar el proyecto, generar el codigo base y los documentos. Se realizaron ajustes en colores, logica de avance de tareas y persistencia con localStorage.
