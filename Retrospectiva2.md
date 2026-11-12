# 🔄 Retrospectiva Scrum: Sprint 2 – Plantacert AI (migración a Quarkus + Flutter)
 
**Fecha:** 27 de Octubre, 2026  
**Facilitador:** Sebastian Andres Fonseca Acuña  
**Equipo:** Grupo #5 – Plantacert AI (Paula Valeria Caballero Velandia, Sebastian Andres Fonseca Acuña)  
**Periodo del sprint:** 15/10/2026 al 26/10/2026 (Daily6 a Daily9)
 
---
 
## 📊 Resumen del Sprint
*   **Objetivo del Sprint (Sprint Goal):** Entregar en develop las historias HU04 (listado de plantas del usuario) y HU08 (registro de cuidados periódicos), con pruebas automáticas y CI en verde, y publicar la aplicación en línea (Vercel + Neon) para dejar lista la generación del APK.
*   **Métricas Clave:**
    *   **Historias comprometidas:** 2 (HU04 y HU08)
    *   **Historias terminadas:** 2 (integradas en develop y desplegadas en producción)
    *   **Velocidad del equipo:** 2 HU por sprint (100 % de lo comprometido)
*   **Entregables:** HU08 integrada por PR #14 (test) y #15 (develop); HU04 por PR #18 (test) y #19 (develop); CI con imagen Docker y Flutter web por PR #16 y #17. Frontend publicado en https://cuidadodeplantas-frontend.vercel.app y API en https://plantacert-api.vercel.app/api.
---
 
## 🧩 Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### ⛵ 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
*Acciones, procesos o herramientas que funcionaron muy bien y nos ayudaron a lograr los objetivos.*
*   **Pruebas automáticas y CI:** Cada HU llegó con sus pruebas (orden del listado, aislamiento entre usuarios, catálogo vacío, validaciones de cuidados) y el CI las ejecutó en cada PR. Así se cumplió la acción del Sprint 1 de no hacer merge sin pruebas.
*   **Integración por historia:** HU08 y HU04 se integraron a develop apenas se terminaron, por PR a test y luego a develop, sin dejar todo para el último día.
*   **Reparto claro del trabajo:** Cada integrante tuvo su propia historia (Paula HU04, Sebastian HU08), con backend y frontend en la misma rama, lo que evitó pisarse el código.
*   **Despliegue en la nube:** Publicar en Vercel con la base de datos en Neon permitió verificar las historias en línea, no solo en local, y dejar develop como producción.
*   **Variables de entorno:** La conexión a Neon, el puerto y los dominios permitidos (CORS) quedaron configurados fuera del código, sin credenciales en el repositorio público.
### ⚓ 2. ¿Qué nos frenó o detuvo? (Anclas)
*Bloqueos, cuellos de botella o inconvenientes que ralentizaron el ritmo de trabajo.*
*   **Configuración de Vercel:** Vercel construyó el backend como sitio estático en lugar de contenedor; hubo que cambiar el Framework Preset a Container.
*   **Rutas en producción:** Swagger quedó en /swagger-ui/ fuera de /api, distinto a lo esperado en local.
*   **Asistencia a los dailies:** En el Daily8 solo asistió un integrante; parte del avance se registró sin la presencia de ambos.
*   **Trabajo concentrado al final:** La implementación completa de las dos historias y el despliegue se concentraron entre el 19 y el 26 de octubre.
### 🦈 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
*Riesgos latentes que podrían convertirse en problemas graves en los próximos sprints si no los atendemos.*
*   **Bus factor en el despliegue:** La configuración de Vercel, Docker y Neon la conoce sobre todo una persona; si falta, nadie más puede publicar o corregir producción.
*   **develop es producción:** Cualquier merge a develop se publica de inmediato; un error que pase el CI quedaría en línea para el profesor.
*   **APK pendiente:** La aplicación móvil aún no se ha generado ni probado en un celular contra la API publicada.
*   **Módulos de IA pendientes:** Diagnóstico por imagen, consejos y predicción de germinación (RQ-12 a RQ-15) siguen sin migrar y son los más complejos.
*   **Planes gratuitos:** Vercel y Neon en plan gratuito pueden tener arranques lentos o límites de uso justo durante una revisión.
---
 
## 💡 Ideas de Mejora (Brainstorming)
*Lista de propuestas e ideas sugeridas por el equipo para solucionar las anclas o mitigar los tiburones.*
*   Documentar en la Wiki la guía de despliegue (Vercel, Docker, variables de Neon) -> mitiga el bus factor y los errores de configuración.
*   Exigir el CI en verde y una revisión del compañero antes de fusionar a develop -> mitiga el riesgo de que develop sea producción.
*   Generar el APK desde el CI y probarlo en un celular real -> mitiga el riesgo del APK pendiente.
*   Acordar una hora fija para el daily y registrarlo aunque sea corto -> mejora la asistencia.
*   Dividir cada HU en tareas pequeñas desde el Planning -> evita concentrar el trabajo al final del sprint.
*   Revisar el servicio en producción antes de cada entrega al profesor -> mitiga los arranques lentos de los planes gratuitos.
---
 
## 🎯 Plan de Acción (Action Items)
 
Para que la retrospectiva sea efectiva, estas son las acciones concretas e inmediatas que se implementarán en el siguiente sprint:
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :-: | :--- | :--- | :--- |
| 1 | Generar el APK apuntando a la API publicada en Vercel | @Sebastian Andres Fonseca Acuña | El APK se descarga del CI, se instala en un celular y permite registrarse, ver plantas y agregar cuidados |
| 2 | Documentar en la Wiki la guía de despliegue en Vercel y Neon | @Sebastian Andres Fonseca Acuña | Paula puede desplegar o revisar un despliegue siguiendo solo la guía |
| 3 | Proteger develop: CI en verde y una revisión obligatoria antes del merge | @Todo el equipo | Ningún PR a develop se fusiona con el CI en rojo o sin revisión |
| 4 | Fijar una hora para el daily y registrarlo con los dos integrantes | @Todo el equipo | 100 % de los dailies del sprint con ambos integrantes |
| 5 | Dividir las HU del Sprint 3 en tareas y estimarlas en el Planning | @Paula Valeria Caballero Velandia | Cada HU tiene tareas y estimación antes de empezar a desarrollar |
 
---
 
## 💬 Notas y Conclusiones del Equipo
> **Cierre:** "La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."
 
El Sprint 2 cumplió su objetivo: las dos historias comprometidas quedaron integradas en develop con pruebas automáticas y la aplicación quedó publicada en línea. Respecto al Sprint 1, se cumplieron las acciones de integrar cada HU apenas se termina y de agregar pruebas antes del merge. Para el Sprint 3 el foco está en el APK, en repartir el conocimiento del despliegue y en mantener la constancia de los dailies.
 
---
 
## PREGUNTAS OBLIGATORIAS A RESPONDER
 
**¿Qué hicimos bien?**
Terminamos las dos historias comprometidas con pruebas automáticas y CI en verde, integramos cada una apenas estuvo lista (PR a test y luego a develop) y publicamos la aplicación en Vercel con la base de datos en Neon, sin credenciales en el repositorio.
 
**¿Qué no hicimos tan bien?**
Concentramos la implementación y el despliegue en la última semana, no estuvimos los dos en todos los dailies y perdimos tiempo resolviendo la configuración de Vercel por no conocerla de antemano.
 
**¿Qué debemos mantener?**
Una rama por historia con backend y frontend juntos, las pruebas automáticas en cada HU, el CI en cada PR, la integración temprana a develop y los dailies en la Wiki.
 
**¿Qué debemos evitar?**
Fusionar a develop sin revisión ahora que es producción, depender de una sola persona para el despliegue y dejar el APK y las tareas grandes para los últimos días.
 