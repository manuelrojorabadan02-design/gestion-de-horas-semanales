# Trabajo_Springboot

Aplicacion Spring Boot para registrar, consultar, modificar, enviar, revisar, aprobar y rechazar horas semanales de usuarios de una empresa.

## Tecnologias

- Java 17+
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- Thymeleaf
- Bootstrap
- Maven
- MySQL

## Base de datos

La aplicacion espera una base de datos MySQL ya creada con este nombre:

```sql
CREATE DATABASE Trabajo_Springboot CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Configuracion usada en `src/main/resources/application.properties`:

```properties
spring.application.name=Trabajo_Springboot
server.port=8082

spring.datasource.url=jdbc:mysql://localhost:3306/Trabajo_Springboot?serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## Ejecucion

```bash
mvn spring-boot:run
```

Despues entra en:

```text
http://localhost:8082
```

Usuarios iniciales:

| Email | Password | Rol | Debe cambiar password |
| --- | --- | --- | --- |
| superadmin@gmail.com | 1234 | SUPERADMIN | No |
| usuario@gmail.com | 1234 | USUARIO | Si |

## Diagrama E-R

La base de datos queda organizada en tres entidades principales:

- `usuario`: contiene las cuentas corporativas, rol, estado activo y si debe cambiar contraseña.
- `registro_horas`: representa una semana de trabajo. Pertenece a un usuario, tiene fechas de inicio/fin, total calculado, descripcion y estado.
- `dia_horas`: contiene el detalle por dia de cada registro semanal: dia, horas y tarea realizada.

Relaciones:

- Un `Usuario` tiene muchos `RegistroHoras`.
- Un `RegistroHoras` pertenece a un `Usuario`.
- Un `RegistroHoras` tiene muchos `DiaHoras`.
- Un `DiaHoras` pertenece a un `RegistroHoras`.

Los enums usados son:

- `Rol`: `SUPERADMIN`, `ADMIN`, `USUARIO`
- `EstadoRegistro`: `BORRADOR`, `ENVIADO`, `APROBADO`, `RECHAZADO`
- `DiaSemana`: `LUNES`, `MARTES`, `MIERCOLES`, `JUEVES`, `VIERNES`, `SABADO`, `DOMINGO`

## Rutas principales

Autenticacion:

- `GET /login`
- `GET /cambiar-password`
- `POST /cambiar-password`
- `POST /logout`

Dashboard:

- `GET /dashboard`
- `GET /dashboard/superadmin`
- `GET /dashboard/admin`
- `GET /dashboard/usuario`

Usuarios:

- `GET /usuarios`
- `GET /usuarios/nuevo`
- `POST /usuarios`
- `GET /usuarios/editar/{id}`
- `POST /usuarios/editar/{id}`
- `POST /usuarios/desactivar/{id}`

Horas de usuario:

- `GET /mis-horas`
- `GET /mis-horas/nuevo`
- `POST /mis-horas`
- `GET /mis-horas/editar/{id}`
- `POST /mis-horas/editar/{id}`
- `POST /mis-horas/eliminar/{id}`
- `POST /mis-horas/enviar/{id}`

Revision admin/superadmin:

- `GET /admin/horas`
- `GET /admin/horas/{id}`
- `GET /admin/horas/editar/{id}`
- `POST /admin/horas/editar/{id}`
- `POST /admin/horas/aprobar/{id}`
- `POST /admin/horas/rechazar/{id}`
- `POST /admin/horas/eliminar/{id}`

## Estructura de carpetas

```text
src/main/java/com/example/Trabajo_Springboot
|-- TrabajoSpringbootApplication.java
|-- config
|   |-- SecurityConfig.java
|   |-- PasswordChangeFilter.java
|   `-- DataLoader.java
|-- controlador
|   |-- AuthController.java
|   |-- DashboardController.java
|   |-- UsuarioController.java
|   `-- RegistroHorasController.java
|-- dominio
|   |-- Usuario.java
|   |-- RegistroHoras.java
|   |-- DiaHoras.java
|   |-- Rol.java
|   |-- EstadoRegistro.java
|   `-- DiaSemana.java
|-- repositorio
|   |-- UsuarioRepository.java
|   |-- RegistroHorasRepository.java
|   `-- DiaHorasRepository.java
|-- servicio
|   |-- UsuarioService.java
|   |-- RegistroHorasService.java
|   |-- DiaHorasService.java
|   `-- CustomUserDetailsService.java
`-- dto
    |-- UsuarioDTO.java
    `-- RegistroHorasDTO.java
```

## Reglas implementadas

- Las contraseñas se guardan cifradas con BCrypt.
- `DataLoader` crea el SuperAdmin inicial si no existe.
- Los usuarios con `debeCambiarPassword=true` son redirigidos a `/cambiar-password`.
- El total semanal se calcula sumando las horas de lunes a domingo.
- El usuario solo puede editar registros en `BORRADOR` o `RECHAZADO`.
- El usuario solo puede eliminar registros en `BORRADOR`.
- Admin y SuperAdmin pueden aprobar, rechazar, modificar y eliminar registros.
- Admin solo puede gestionar usuarios normales, no modificar ni desactivar SuperAdmin.
