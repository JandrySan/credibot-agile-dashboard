# CrediBot Agile Board

Dashboard web estático para presentar el Entregable 1 del Proyecto Integrador: Planificación y gestión ágil de CrediBot.

## Incluye
- Dashboard inicial
- Product Backlog con filtros
- Sprint Board tipo Kanban
- Sprint Planning
- Historias de usuario detalladas
- Cambio de requisito
- Riesgos y evidencias
- Botón para descargar Word
- Propuesta de base de datos PostgreSQL

## Ejecutar
Opción simple: abrir `index.html` en el navegador.

Opción recomendada:
```bash
python -m http.server 8000
```
Luego abrir: `http://localhost:8000`

## Siguiente versión
Conectar el dashboard a FastAPI + PostgreSQL para crear, editar y guardar historias, sprints, criterios, responsables y estados.
