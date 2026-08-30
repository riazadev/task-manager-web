# 📋 Task Manager Web

Cliente Angular (standalone components) para gestionar proyectos y tareas, consumiendo la [Task Manager API](https://github.com/riazadev/task-manager-api).

![Angular](https://img.shields.io/badge/Angular_18-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

## 🧱 Arquitectura

- **Standalone components** (sin `NgModule`), con *lazy loading* por ruta.
- **Signals** para el estado local de cada componente (`signal`, `computed`) en vez de RxJS puro para el estado de UI.
- **Interceptor HTTP** (`authInterceptor`) que añade el JWT a cada petición y desloguea automáticamente ante un 401.
- **Route guard** (`authGuard`) que protege `/projects` y `/projects/:id`.
- **Servicios** por dominio (`AuthService`, `ProjectService`, `TaskService`), cada uno hablando solo con su parte de la API.
