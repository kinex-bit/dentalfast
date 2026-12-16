# DentalFast – Sistema de turnos o reservas para un Consultorio Odontológico

Aplicación que permite a los pacientes de un consultorio odontológico reservar y gestionar sus citas, y al odontólogo o recepcionista administrar la agenda sin cruces de horario.

## 1. Contexto del problema

En muchos consultorios odontológicos pequeños, las citas se agendan por llamadas, WhatsApp o una libreta física. Esto provoca:

- Citas duplicadas o cruzadas en el mismo horario.
- Pacientes que olvidan su cita, lo que deja horarios vacíos y pérdida de ingresos.
- Tiempo perdido de la recepcionista o del odontólogo respondiendo mensajes.
- Duración mal calculada: un tratamiento largo (endodoncia, ortodoncia) ocupa más tiempo que una limpieza o una consulta.
- Falta de un historial ordenado de citas por paciente.

**DentalFast** centraliza las reservas: el paciente elige el tipo de atención, la fecha y un horario libre, y el consultorio controla su agenda considerando la duración de cada tratamiento.

## 2. Análisis de requerimientos

### Requerimientos funcionales

| ID   | Funcionalidad | Descripción |
|------|---------------|-------------|
| RF1  | Registro e inicio de sesión | Pacientes y personal del consultorio acceden con su cuenta. |
| RF2  | Gestión de pacientes | Registro de datos básicos de contacto (nombre, cédula, teléfono, correo). |
| RF3  | Gestión de tratamientos | El administrador crea y edita servicios (consulta, limpieza, extracción, ortodoncia, etc.) con duración y precio. |
| RF4  | Gestión de odontólogos y horarios | Definir profesionales, días y horas de atención. |
| RF5  | Consulta de disponibilidad | El paciente ve horarios libres según tratamiento, odontólogo y fecha. |
| RF6  | Reserva de cita | El paciente reserva; el sistema bloquea el tiempo según la duración del tratamiento y evita doble reserva. |
| RF7  | Reprogramación y cancelación | El paciente puede cambiar o cancelar su cita con anticipación. |
| RF8  | Gestión de agenda | El personal ve la agenda diaria, confirma, cancela o marca citas como atendidas o no asistidas. |
| RF9  | Notificaciones | Confirmación al reservar y recordatorio antes de la cita. |
| RF10 | Historial y reportes | Historial de citas por paciente y reportes de atenciones por periodo. |

### Requerimientos no funcionales

- **Usabilidad:** interfaz simple, usable desde celular por cualquier paciente.
- **Seguridad:** contraseñas protegidas y acceso por roles (paciente / personal).
- **Privacidad:** los datos de los pacientes solo son visibles para el personal autorizado.
- **Integridad de datos:** no se permiten dos citas en el mismo horario para un mismo odontólogo.
- **Disponibilidad:** acceso en cualquier momento.

### Actores

- **Paciente:** consulta disponibilidad y gestiona sus citas.
- **Recepcionista / Odontólogo (administrador):** configura tratamientos y horarios, y controla la agenda.

## 3. Diagrama de flujo de la aplicación
<img width="1842" height="2567" alt="diagrama_flujo" src="https://github.com/user-attachments/assets/772049fd-5751-4908-a13d-9259fcc7fd8b" />



## 4. Tecnologías

- Lenguaje: por definir
- Base de datos: por definir
- Herramientas: Git, GitHub

## 5. Autor
- Integrantes: Parra Andrade Emily, Espin Lino Domenica, Tenecora Araujo Mery
- Curso: 2do Info A
- Fecha: 15/12/2026

