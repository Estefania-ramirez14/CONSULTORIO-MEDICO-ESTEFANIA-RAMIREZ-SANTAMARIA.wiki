# Guías

## Clonar el repositorio

Para descargar el proyecto desde GitHub se debe ejecutar el siguiente comando:

```bash
git clone https://github.com/Estefania-ramirez14/CONSULTORIO-MEDICO-ESTEFANIA-RAMIREZ-SANTAMARIA.git
```

---

## Abrir el proyecto en IntelliJ IDEA

1. Abrir IntelliJ IDEA.
2. Seleccionar la opción **Open**.
3. Buscar la carpeta del proyecto descargado.
4. Seleccionar la carpeta y abrir el proyecto.
5. Esperar a que IntelliJ cargue el proyecto correctamente.

---

## Configurar Java

El proyecto fue desarrollado utilizando:

```text
Java JDK 23
```

Para validar la instalación de Java se puede ejecutar el siguiente comando en la terminal:

```bash
java -version
```

---

## Ejecutar el sistema

1. Abrir el archivo:

```text
src/Main.java
```

2. Presionar el botón verde de ejecución en IntelliJ IDEA.
3. Ingresar las credenciales de acceso:

```text
Usuario: admin
Contraseña: 1234
```

4. Utilizar el menú principal para:

* Registrar doctores.
* Registrar pacientes.
* Crear citas.
* Consultar información.

---

## Generar el archivo JAR ejecutable

1. Abrir IntelliJ IDEA.
2. Ir al menú:

```text
File → Project Structure
```

3. Seleccionar:

```text
Artifacts
```

4. Crear un nuevo artifact tipo:

```text
JAR → From modules with dependencies
```

5. Seleccionar la clase principal:

```text
Main
```

6. Confirmar la configuración.
7. Ir al menú:

```text
Build → Build Artifacts
```

8. Seleccionar:

```text
Build
```

9. El archivo JAR se generará dentro de la carpeta:

```text
out/artifacts
```

---

## Ejecución del archivo JAR

Para ejecutar el sistema desde terminal se debe usar:

```bash
java -jar SistemaConsultorio.jar
```

El sistema iniciará mostrando el menú principal de administración del consultorio médico.
