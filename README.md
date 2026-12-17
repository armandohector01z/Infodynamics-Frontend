# InfoDynamics — Sistema de registro de horas

Sistema web para que los empleados de una empresa de desarrollo de software registren sus horas de trabajo por proyecto, y para que los administradores las revisen, corrijan y gestionen vacaciones y periodos de captura.

Lo desarrolló un grupo de 24 estudiantes del Instituto Tecnológico de Ciudad Juárez (enero–junio 2026), organizados como una empresa de software con roles reales: Project Manager, PMO, business analysts, arquitectos de backend y frontend, desarrolladores, testers y administrador de base de datos. El proyecto siguió una metodología en cascada.

## Funcionalidades

**Empleados**

* Inicio de sesión con contraseña y verificación por código de un solo uso (OTP).
* Captura de horas por día y por proyecto, con validación de horas y del periodo abierto.
* Consulta de horas acumuladas por semana.
* Solicitud de vacaciones.
* Perfil, cambio y recuperación de contraseña por correo.

**Administradores**

* Edición de las horas capturadas por los empleados.
* Alta y gestión de empleados, empresas y proyectos.
* Aprobación o rechazo de solicitudes de vacaciones.
* Generación y cierre de periodos de captura.
* Recordatorio automático por correo a quienes no han capturado sus horas antes del cierre del periodo.
* Registro de auditoría de los cambios.

## Tecnologías

|Capa|Tecnologías|
|-|-|
|Backend|C#, ASP.NET Core Web API, Entity Framework Core, SQL Server, MediatR, AutoMapper, Polly|
|Seguridad|JWT, contraseñas con HMAC e historial, OTP, CORS configurado por dominio|
|Correo|MailKit / SendGrid|
|Nube|Azure (Key Vault para la cadena de conexión y secretos)|
|Frontend|HTML, CSS y JavaScript|

## Arquitectura

Este repositorio contiene el backend, organizado en capas:

```
├── InfoDynamics.Dominio          # Entidades (Usuario, Registro, Proyecto, Periodo, Vacacion…) e interfaces
├── InfoDynamics.Aplicacion       # Servicios, DTOs, mapeos y reglas de negocio
├── InfoDynamics.Infraestructura  # DbContext, configuración de EF Core, repositorios, JWT y correo
└── InfoDynamics.API              # Controladores REST y configuración de la aplicación
```

El frontend (HTML, CSS y JavaScript) está en un repositorio aparte: \[enlace al repositorio del frontend].

## Cómo ejecutarlo

1. Instala el SDK de .NET y SQL Server.
2. Configura la cadena de conexión `DefaultConnection` y la sección `JwtOptions` (por ejemplo, con `dotnet user-secrets` o variables de entorno). Los secretos no se incluyen en este repositorio.
3. Desde la carpeta `InfoDynamics.API`, ejecuta `dotnet run`.
4. Abre el `Login.html` del repositorio del frontend en el navegador.

## Mi papel: Project Manager

Fui el Project Manager del proyecto y coordiné al equipo de 24 personas durante todo el ciclo de desarrollo:

* **Planificación:** elaboré el cronograma del proyecto y lo dividí en las fases del modelo en cascada: requerimientos, diseño, desarrollo, pruebas y entrega.
* **Asignación de tareas:** repartí el trabajo entre las áreas (análisis, arquitectura, desarrollo, pruebas y base de datos) y di seguimiento a su avance.
* **Seguimiento:** dirigí las juntas de avance para detectar retrasos y bloqueos a tiempo.
* **Comunicación con el cliente:** fui el enlace entre el equipo y el cliente para aclarar requerimientos y validar entregables.
* **Control de fases:** verifiqué que cada fase estuviera completa antes de pasar a la siguiente.
* **Presentación final:** coordiné la entrega y la presentación final del sistema.

El código de este repositorio es trabajo de todo el equipo;

