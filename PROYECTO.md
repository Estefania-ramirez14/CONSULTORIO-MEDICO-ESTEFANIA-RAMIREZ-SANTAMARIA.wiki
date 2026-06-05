# Proyecto

## Descripción general

El Sistema de Administración de Citas Médicas es una aplicación desarrollada en Java utilizando programación orientada a objetos. El sistema permite administrar la información básica de un consultorio médico mediante el registro de doctores, pacientes y citas médicas.

El proyecto fue desarrollado utilizando:

* Java JDK 23
* IntelliJ IDEA
* Git
* GitHub

La aplicación utiliza almacenamiento mediante archivos CSV y cuenta con control de acceso para administradores.

---

# Diagrama de flujo

El sistema inicia solicitando usuario y contraseña para validar el acceso al menú principal. Una vez autenticado el administrador, el usuario puede:

* Dar de alta doctores.
* Dar de alta pacientes.
* Crear citas médicas.
* Consultar información.
* Salir del sistema.

Las citas se relacionan con un doctor y un paciente registrados previamente.

El sistema valida errores y muestra mensajes en caso de información inválida o inexistente.

---

# Descripción de clases

## Clase Doctor

### Propósito

Representa a los doctores registrados dentro del consultorio médico.

### Variables

* `idDoctor`
* `nombreCompleto`
* `especialidad`

### Métodos

* `getIdDoctor()`
* `getNombreCompleto()`
* `getEspecialidad()`
* `getDatos()`

---

## Clase Paciente

### Propósito

Representa a los pacientes registrados en el sistema.

### Variables

* `idPaciente`
* `nombreCompleto`

### Métodos

* `getIdPaciente()`
* `getNombreCompleto()`
* `getDatos()`

---

## Clase Cita

### Propósito

Representa las citas médicas creadas dentro del sistema.

### Variables

* `idCita`
* `fecha`
* `hora`
* `motivo`
* `doctor`
* `paciente`

### Métodos

* `asignarDoctor()`
* `asignarPaciente()`
* `confirmarCita()`
* `getDatos()`

---

## Clase Administrador

### Propósito

Permite controlar el acceso al sistema mediante autenticación de usuario y contraseña.

### Variables

* `idAdmin`
* `usuario`
* `password`

### Métodos

* `iniciarSesion()`
* `cerrarSesion()`
* `getIdAdmin()`
* `getUsuario()`

---

## Clase SistemaConsultorio

### Propósito

Administra toda la lógica principal del sistema.

### Variables

* Lista de doctores.
* Lista de pacientes.
* Lista de citas.
* Lista de administradores.

### Métodos

* `agregarDoctor()`
* `agregarPaciente()`
* `crearCita()`
* `agregarAdministrador()`
* `consultarDoctores()`
* `consultarPacientes()`
* `consultarCitas()`
* `buscarDoctor()`
* `buscarPaciente()`
* `validarAdministrador()`

---

## Clase GestorArchivos

### Propósito

Permite guardar la información del sistema en archivos CSV.

### Métodos

* `guardarDoctores()`
* `guardarPacientes()`
* `guardarCitas()`

---

## Clase ManejadorExcepciones

### Propósito

Controla y muestra errores producidos durante la ejecución del sistema.

### Variables

* `ultimoError`

### Métodos

* `mostrarError()`
* `registrarError()`
* `getUltimoError()`

---

## Clase Main

### Propósito

Contiene el método principal de ejecución del sistema y el menú principal de opciones.

### Funciones principales

* Inicio de sesión.
* Menú principal.
* Registro de doctores.
* Registro de pacientes.
* Creación de citas.
* Consulta de información.

---

# Persistencia de datos

El sistema almacena la información utilizando archivos CSV dentro de la carpeta:

```text
db/
```

Los archivos generados son:

* doctores.csv
* pacientes.csv
* citas.csv

La carpeta cuenta con un archivo `.gitignore` para evitar subir los archivos generados al repositorio.

---

# Control de versiones

El proyecto utiliza Git y GitHub para el control de versiones.

Se implementaron las siguientes ramas:

* master
* develop
* alta_doctores
* alta_pacientes
* crear_citas
* login_administrador
* persistencia_cvs
* manejo_excepciones
* consultar_información

La versión final estable fue etiquetada como:

```text
v1.0
```
