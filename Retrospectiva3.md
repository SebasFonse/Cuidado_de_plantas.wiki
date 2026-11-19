# 🔄 Retrospectiva Scrum: Sprint 3 – Plantacert AI (migración a Quarkus + Flutter)
 
**Fecha:** 18 de Noviembre, 2026  
**Facilitador:** Sebastian Andres Fonseca Acuña  
**Equipo:** Grupo #5 – Plantacert AI (Paula Valeria Caballero Velandia, Sebastian Andres Fonseca Acuña)  
**Periodo del sprint:** 09/11/2026 al 17/11/2026 (Daily10 a Daily12)
 
---
 
## 📊 Resumen del Sprint
*   **Objetivo del Sprint (Sprint Goal):** Atender las mejoras pedidas por el profesor sobre lo entregado: barra de búsqueda de plantas, base de datos de especies, ajuste del primer y último día del cuidado y un diseño más llamativo, integrando todo en develop con pruebas automáticas y CI en verde.
*   **Métricas Clave:**
    *   **Mejoras comprometidas:** 4 (búsqueda, especies, ajuste de días y diseño)
    *   **Mejoras terminadas:** 4 (búsqueda, especies y ajuste de días en develop; el diseño de la foto de la planta integrado en test y main, pendiente de pasar a develop)
    *   **Velocidad del equipo:** 4 mejoras por sprint (100 % desarrollado, 75 % en develop al cierre)
*   **Entregables:** Búsqueda, base de datos de especies (tabla especies en Neon y GET /api/especies), periodo del cuidado y rediseño por PR #22 (test) y #23 (develop). Foto de la planta en todos los módulos, ícono según el tipo de planta y corrección de fotos en la web por PR #24 (test) y #25 (main).
 
---
 
## 🔁 Seguimiento del Plan de Acción del Sprint 2
 
| # | Acción | Estado |
| :-: | :--- | :--- |
| 1 | Generar el APK apuntando a la API publicada | ✅ Cumplida: el CI genera el APK en cada push (PR #21). |
| 2 | Guía de despliegue en Vercel y Neon en la Wiki | ❌ Pendiente: la Wiki todavía no tiene la guía. |
| 3 | Proteger develop (CI en verde y revisión antes del merge) | ⚠️ Parcial: hubo merges con el CI aún en ejecución y el PR #25 se fusionó a main en lugar de develop. |
| 4 | Daily con hora fija y los dos integrantes | ⚠️ Parcial: los dos aparecen como asistentes, pero algunas filas se llenaron días después. |
| 5 | Dividir y estimar las HU en el Planning | ❌ Pendiente: no se publicó el backlog del Sprint 3 con tareas y estimación. |
 
---
 
## 🧩 Dinámica de la Retrospectiva: El Barco Velero (Sailboat)
 
### ⛵ 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
*Acciones, procesos o herramientas que funcionaron muy bien y nos ayudaron a lograr los objetivos.*
*   **Retroalimentación concreta del profesor:** Las mejoras pedidas eran claras y acotadas, lo que permitió repartirlas desde el primer día (Daily10).
*   **Reparto del trabajo:** Sebastian tomó búsqueda, especies y ajuste de días; Paula tomó la mejora visual con la foto de la planta y los íconos por tipo. Cada uno trabajó en su propia rama.
*   **Pruebas automáticas y CI:** Cada mejora llegó con pruebas nuevas en Quarkus y Flutter, y el CI las ejecutó junto con la compilación web y del APK.
*   **Despliegue automático:** Al fusionar en develop, Vercel publicó la API y el frontend sin pasos manuales, y la tabla de especies se cargó sola en Neon al arrancar la API.
*   **Referencia visual:** La versión web anterior (React) sirvió de guía para el nuevo diseño.
 
### ⚓ 2. ¿Qué nos frenó o detuvo? (Anclas)
*Bloqueos, cuellos de botella o inconvenientes que ralentizaron el ritmo de trabajo.*
*   **Ediciones de la Wiki que se pisaron:** Al editar Daily3 se borró la fila de un integrante del Daily11 y quedó un encabezado duplicado; hubo que reconstruir la página.
*   **Dailies registrados tarde:** Parte del Daily10 y del Daily11 se escribió días después, lo que hizo que trabajo del 17/11 quedara bajo la fecha del 11/11.
*   **Integración a la rama equivocada:** El PR #25 llevó test a main en lugar de develop, así que develop (lo que revisa el profesor y publica Vercel) quedó sin el diseño de la foto de la planta.
*   **GitHub Actions lento:** Las verificaciones tardaron en reportar su estado y se fusionó sin esperar a que todas quedaran en verde.
*   **Dos cambios de diseño seguidos:** Primero un rediseño general y luego una limpieza del diseño en otra rama, sobre los mismos archivos, lo que aumenta el riesgo de conflictos.
 
### 🦈 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
*Riesgos latentes que podrían convertirse en problemas graves en los próximos sprints si no los atendemos.*
*   **Ramas desalineadas:** develop, test y main ya no tienen lo mismo; si no se corrige, el profesor revisa una versión incompleta y los próximos PR traerán conflictos.
*   **Evidencia de Scrum incompleta:** Sin backlog del Sprint 3 ni estimación, y con dailies corregidos a última hora, la evaluación del proceso puede verse afectada.
*   **Bus factor en el despliegue:** La guía de Vercel y Neon sigue sin escribirse.
*   **Módulos de IA pendientes:** Diagnóstico por imagen, consejos y predicción de germinación (RQ-12 a RQ-15) siguen sin migrar y quedan menos semanas de semestre.
 
---
 
## 💡 Ideas de Mejora (Brainstorming)
*Lista de propuestas e ideas sugeridas por el equipo para solucionar las anclas o mitigar los tiburones.*
*   Que cada integrante edite solo su fila del daily y revise el historial de la página antes de guardar -> evita borrar el trabajo del otro.
*   Escribir el daily el mismo día, aunque sea corto -> la evidencia queda con la fecha correcta.
*   Verificar la rama destino antes de crear cada PR (feature → test → develop; main solo si el equipo lo decide) -> evita ramas desalineadas.
*   Fusionar solo cuando todas las verificaciones estén en verde -> protege develop.
*   Publicar el backlog del sprint con tareas y responsables antes de empezar -> mejora la planeación y la evidencia.
 
---
 
## 🎯 Plan de Acción (Action Items)
 
Para que la retrospectiva sea efectiva, estas son las acciones concretas e inmediatas que se implementarán en el siguiente sprint:
 
| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :-: | :--- | :--- | :--- |
| 1 | Llevar a develop el diseño de la foto de la planta (PR de test a develop) y alinear test, develop y main | @Sebastian Andres Fonseca Acuña | develop contiene los PR #24 y #25 y la versión en Vercel muestra el nuevo diseño |
| 2 | Publicar en la Wiki el backlog del Sprint 4 con tareas, responsables y estimación | @Paula Valeria Caballero Velandia | Página sprint4 visible antes del primer daily |
| 3 | Registrar el daily el mismo día y que cada integrante edite solo su fila | @Todo el equipo | Ningún daily se completa después de su fecha ni borra filas de otro integrante |
| 4 | Fusionar a develop solo con todas las verificaciones en verde y revisión del compañero | @Todo el equipo | Ningún PR a develop se fusiona con verificaciones pendientes o en rojo |
| 5 | Escribir la guía de despliegue en Vercel y Neon (pendiente del Sprint 2) | @Sebastian Andres Fonseca Acuña | Paula puede revisar o repetir un despliegue siguiendo solo la guía |
 
---
 
## 💬 Notas y Conclusiones del Equipo
> **Cierre:** "La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."
 
El Sprint 3 cumplió en lo técnico: las cuatro mejoras pedidas por el profesor quedaron desarrolladas, con pruebas y desplegadas. Lo que falló fue el proceso: los dailies se registraron tarde y se pisaron, una integración llegó a la rama equivocada y quedaron pendientes acciones del sprint anterior. Para el Sprint 4 el foco es alinear las ramas, cuidar la evidencia en la Wiki y avanzar hacia los módulos de IA.
 
---
 
## PREGUNTAS OBLIGATORIAS A RESPONDER
 
**¿Qué hicimos bien?**
Repartimos desde el primer día las mejoras pedidas por el profesor, cada uno trabajó en su propia rama, todas las mejoras llegaron con pruebas automáticas y el despliegue en Vercel funcionó sin pasos manuales.
 
**¿Qué no hicimos tan bien?**
Registramos los dailies tarde y al editarlos se borró información, fusionamos un PR a main en lugar de develop y dejamos sin cumplir la guía de despliegue y la estimación del sprint.
 
**¿Qué debemos mantener?**
Una rama por mejora o historia, las pruebas automáticas en cada cambio, el flujo de PR feature → test → develop y el reparto claro del trabajo.
 
**¿Qué debemos evitar?**
Editar la fila del compañero en los dailies, escribirlos días después, fusionar sin revisar la rama destino ni esperar el CI, y arrastrar acciones pendientes de un sprint a otro.
 