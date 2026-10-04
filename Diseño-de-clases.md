> **Descripción del Diseño de Clases:**
> * **`Persistente` (Interfaz):** Define los métodos `guardar()` y `cargar()` para la manipulación de archivos.
>* **`Persona` (Clase Abstracta):** Contiene los atributos base (`id`, `nombreCompleto`) compartidos por doctores y pacientes.
> * **`Doctor`:** Modela la información del médico e incluye el atributo `especialidad`.
> * **`Paciente`:** Almacena la información del paciente y su `historialMedico`.
> * **`Cita`:** Representa una cita médica, vinculando la fecha/hora (`LocalDateTime`), motivo, y referencias a un `Doctor` y un `Paciente`.
> * **`Administrador`:** Gestiona el control de acceso al sistema con `usuario` y `password`.
> * **`GestorCitas`:** Maneja la lógica de negocio y las colecciones (`Map`) para realizar las operaciones CRUD.
<img width="442" height="288" alt="image" src="https://github.com/user-attachments/assets/2bf5ab5f-a1b5-4f81-8f20-d8af2161f012" />

