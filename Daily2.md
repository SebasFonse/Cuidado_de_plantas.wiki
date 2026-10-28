**Daily9 Fecha:** 26/10/2026 - **Hora:** 8:00 p.m.
 
**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña y Paula Valeria Caballero Velandia
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Despliegue en Vercel de la historia integrada en develop. Vercel generó la vista previa de la rama feature/HU04-listado-plantas y de test (PR #18), y al fusionar el PR #19 en develop se publicó en producción el frontend Flutter web (https://cuidadodeplantas-frontend.vercel.app) y la API Quarkus (https://plantacert-api.vercel.app/api), ambos en estado Ready. Verificación en línea del endpoint de listado de plantas del usuario (respuesta correcta y error 404 contextual para usuario inexistente) y de la pantalla "Mis plantas" con tarjetas, imagen por defecto, indicador de carga y mensaje de catálogo vacío. | Ninguno. | Apoyar la revisión final de HU04 y HU08 en producción y preparar el cierre del Sprint 2 (revisión y retrospectiva). |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Despliegue de la aplicación en Vercel con lo integrado en develop (HU01, HU02 y HU08). Backend Quarkus publicado como contenedor (Dockerfile) en https://plantacert-api.vercel.app/api, conectado a la base de datos en Neon mediante variables de entorno, con el puerto y los dominios permitidos (CORS) configurables. Frontend Flutter web publicado en https://cuidadodeplantas-frontend.vercel.app. La rama develop quedó como producción en ambos proyectos. Se agregó al CI la construcción y verificación de la imagen Docker y la compilación de Flutter web (PR #16 a test y #17 a develop). Verificación en línea del listado de plantas y del registro de cuidados. | Vercel construyó inicialmente el proyecto como sitio estático y no como contenedor; se resolvió cambiando el Framework Preset a Container. Swagger en producción quedó en /swagger-ui/ fuera de /api. | Generar el APK de la aplicación móvil apuntando a la API publicada en Vercel. |
 
***
 
**Daily8 Fecha:** 24/10/2026 - **Hora:** 4:45 p.m.
 
**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Implementación completa de la historia. Backend: listado de plantas del usuario ordenado de la más reciente a la más antigua (desempate por id), documentación en Swagger y pruebas automáticas de orden, datos de la tarjeta, aislamiento entre usuarios, catálogo vacío y usuario inexistente. Frontend en Flutter: tarjetas con imagen, nombre, especie y ubicación; imagen por defecto cuando no hay foto o el enlace no carga; indicador de carga; mensaje de catálogo vacío; mensajes de error contextuales con opción de reintentar; y actualización automática del listado al agregar una planta. Integración por PR a test (#18) y a develop (#19) con el CI en verde y despliegue en Vercel. | Ninguno. | Verificar el listado en la versión desplegada y apoyar el cierre del Sprint 2. |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Implementación completa de la historia. Backend: entidad Cuidado asociada a Planta, endpoint para registrar y listar cuidados con validaciones (tipo de la lista, frecuencia de 1 a 365 días, fecha no futura, notas de máximo 500 caracteres) y control para que solo se agreguen cuidados a plantas del usuario, con sus pruebas automáticas. Frontend en Flutter: pantalla de información de la planta con sus cuidados y formulario para agregar cuidado con calendario, mensaje de confirmación y mensajes de error. Integración por PR a test (#14) y a develop (#15) con el CI en verde. | Ninguno. | Apoyar la integración de HU04 en develop y preparar el cierre del Sprint 2. |
 
***
 
 
**Daily7 Fecha:** 19/10/2026 - **Hora:** 8:00 p.m.
 
**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Creación de la rama de la historia desde develop. Revisión del endpoint que consulta las plantas del usuario y de la pantalla "Mis plantas" en Flutter para identificar los ajustes del listado. | Ninguno. | Apoyar la verificación del despliegue en Vercel. Ajustar el listado para mostrar nombre, especie, ubicación e imagen de cada planta, y un mensaje cuando el catálogo esté vacío. |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Creación de la rama de la historia desde develop. Diseño de la entidad Cuidado asociada a Planta: tipo (riego, fertilización, poda, exposición a la luz, trasplante u otro), frecuencia en días, fecha del último cuidado y notas opcionales. | Ninguno. | Desplegar la aplicación en Vercel con lo integrado en develop (HU01 y HU02): publicar el frontend en Flutter web, configurar las variables de entorno de la base de datos en Neon y verificar el registro de usuario y de plantas en la versión desplegada. Luego implementar el endpoint para registrar un cuidado en una planta, con validaciones (frecuencia mayor a 0, fecha no futura) y sus pruebas automáticas. |
 
***
 
**Daily6 Fecha:** 15/10/2026 - **Hora:** 8:30 p.m.
 
**Asistentes:** (Developers) Paula Valeria Caballero Velandia / Sebastian Andres Fonseca Acuña
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Planeación del Sprint 2. Revisión de la historia de usuario y de lo entregado en el Sprint 1 con el catálogo "Mis plantas", para definir qué falta en el listado. | Ninguno. | Crear la rama de la historia y revisar el endpoint de consulta de plantas y la pantalla del catálogo en Flutter. |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Planeación del Sprint 2. Revisión de la historia de usuario y análisis de los campos del cuidado periódico (tipo, frecuencia en días, última fecha y notas). | Ninguno. | Crear la rama de la historia y diseñar la entidad Cuidado con su relación a Planta. |
 
 