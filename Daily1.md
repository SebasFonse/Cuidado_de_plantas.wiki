## Daily 5

**Fecha:** 30/09/2026 - **Hora:** 10:30 p.m.

**Invitados:** -

**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña

| HU       | Developer                        | ¿Qué ha hecho?                                                                                                   | ¿Existe algún bloqueante? | ¿Qué voy a hacer?                                    |
|----------|----------------------------------|------------------------------------------------------------------------------------------------------------------|---------------------------|------------------------------------------------------|
|[RQ1-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ1%E2%80%90HU01) | Paula Valeria Caballero Velandia | HU terminada: registro de usuario en backend (Quarkus) y frontend (Flutter), integrada en `develop` con CI en verde. | Ninguno.                  | Cierre del Sprint 1 y planeación del Sprint 2.       |
| [RQ4-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ4%E2%80%90HU01) | Sebastian Andres Fonseca Acuña   | HU terminada: registro de plantas y catálogo "Mis plantas" en backend (Quarkus) y frontend (Flutter), integrada en `develop` (PR #8) con CI en verde. | Ninguno.                  | Cierre del Sprint 1 y planeación del Sprint 2.       |

***

**Daily4 Fecha:** 28/09/2026 - **Hora:** 11:30 p.m.

**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña. Paula Valeria Caballero Velandia no asistió por incapacidad.

| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [RQ1-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ1%E2%80%90HU01) | Paula Valeria Caballero Velandia | No reporta avance por encontrarse incapacitada. | Incapacidad. | Retomar sus actividades al finalizar la incapacidad: configurar su archivo .env para conectarse a la base de datos en Neon y verificar en su equipo el registro de usuario (RQ1-HU01). |
| [RQ4-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ4%E2%80%90HU01) | Sebastian Andres Fonseca Acuña | Creación de la base de datos PostgreSQL en Neon para guardar la información de las historias RQ1-HU01 y RQ4-HU01. Migración del backend Quarkus desde H2 en memoria a PostgreSQL, manteniendo H2 solo para las pruebas automáticas. Manejo de credenciales con archivo .env fuera del repositorio. Verificación con consultas SQL en Neon: usuarios registrados con contraseña cifrada (BCrypt) y plantas asociadas a su usuario, que se conservan al reiniciar la aplicación. Actualización de las historias RQ1-HU01 y RQ4-HU01 en la Wiki con la implementación real y sus criterios de aceptación. Integración en test y develop mediante Pull Request con el CI en verde. | Se presentaron y resolvieron: (1) la cadena de conexión de Neon no era compatible directamente con Java; se adaptó al formato JDBC y se usó la conexión directa en lugar del pooler. (2) Windows Smart App Control bloqueó la ejecución de Flutter en el PC personal; las pruebas de la base de datos se hicieron por Swagger mientras se resuelve. | Resolver el bloqueo de Flutter por Smart App Control para volver a probar el frontend en el PC personal. Tomar las evidencias finales de RQ1-HU01 y RQ4-HU01 (pantallas en Flutter, respuestas en Swagger y consultas en Neon) y marcar la persistencia como terminada en la Wiki. Cambiar la contraseña de la base de datos en Neon y compartir la conexión con Paula de forma privada. Iniciar el inicio de sesión con JWT (RQ-02) para reemplazar el acceso temporal por ID. |

****

**Daily3 Fecha:** 27/09/2026 - **Hora:** 8:47 p.m.

**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña

| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [RQ1-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ1%E2%80%90HU01) | Paula Valeria Caballero Velandia | Apoyo en el desarrollo del frontend en Flutter: elaboración del código de la estructura base (tema, login, pantalla de inicio y validadores), de la pantalla de registro de usuario (RQ1-HU01) y del formulario y catálogo de plantas (RQ4-HU01). Entrega del código a Sebastian para su carga e integración en el repositorio. | Ninguno. | Apoyar la revisión de las pruebas manuales y la siguiente historia de usuario del sprint. |
| [RQ4-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ4%E2%80%90HU01) | Sebastian Andres Fonseca Acuña | Instalación y configuración de Flutter en el entorno de desarrollo. Carga del código del frontend en el repositorio: estructura base y cada historia de usuario en su rama (RQ1-HU01 y RQ4-HU01), integradas en test y luego en develop mediante Pull Request. Pipeline de CI para Flutter en GitHub Actions con todas las pruebas en verde. Verificación del funcionamiento completo en Chrome, conectado al backend Quarkus. | Se presentaron y resolvieron: (1) Flutter no estaba instalado ni en el PATH; se instaló clonando el SDK y configurando la variable de entorno. (2) Fallos en pruebas del backend por la validación de la URL de imagen vacía; se ajustó la expresión regular. (3) Al integrar, la rama tomó una versión desactualizada de develop; se corrigió con merge desde origin/develop. (4) Un Pull Request quedó apuntando a main; se cerró y se rehízo hacia test. | Documentar las evidencias de las pruebas manuales. Iniciar el inicio de sesión real (RQ-02) para reemplazar el acceso temporal por ID. |

*******

**Daily2 Fecha:** 23/09/2026 - **Hora:** 9:00 p.m.

**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña

| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [RQ1-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ1%E2%80%90HU01) | Paula Valeria Caballero Velandia | Mi compañera esta incapacitada | Mi compañera esta incapacitada | Mi compañera esta incapacitada |
| [RQ4-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ4%E2%80%90HU01) | Sebastian Andres Fonseca Acuña | Configuración del entorno de desarrollo (IntelliJ IDEA, JDK 25 y Quarkus). Creación del proyecto backend en Quarkus con arquitectura por capas (dominio, aplicación, infraestructura). Creación del repositorio con las ramas main, develop, test y ramas por historia de usuario, y un pipeline de integración continua (GitHub Actions) que ejecuta las pruebas en cada push y Pull Request. Implementación del endpoint para registrar una planta (nombre, especie, ubicación, descripción y URL de imagen) asociada al usuario, con validaciones y 18 pruebas automáticas exitosas. HU integrada en test y develop mediante Pull Request. | Ninguno. | Completar las pruebas manuales en Swagger como evidencia (casos 400, 404 y 409). Configurar la protección de las ramas develop y main. Iniciar la siguiente historia de usuario del sprint. |

******

**Daily1** **Fecha:** 21/09/2026 - **Hora:** 9:05 p.m.


**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña

| HU       | Developer                        | ¿Qué ha hecho?                                                                                                   | ¿Existe algún bloqueante?                                                        | ¿Qué voy a hacer?                                                                                       |
|----------|----------------------------------|------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [RQ1-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ1%E2%80%90HU01) | Paula Valeria Caballero Velandia |  |  |  |
| [RQ4-HU01](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/RQ4%E2%80%90HU01) | Sebastian Andres Fonseca Acuña   | Revisión de la historia de usuario y análisis de los campos requeridos para registrar una planta (nombre, especie, ubicación, descripción). | Ninguno.                                                                         | Configurar el entorno de desarrollo y comenzar con la estructura del Frontend y backend .                   |