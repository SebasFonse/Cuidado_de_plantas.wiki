# 🔄 Retrospectiva Scrum: Sprint [N°] – Plantacert AI (migración a Quarkus + Flutter)

**Fecha:** 4 de Octubre, 2026  
**Facilitador:** [Nombre del Facilitador]  
**Equipo:** Grupo #5 – Plantacert AI (Paula Valeria Caballero Velandia, Sebastian Andres Fonseca Acuña)  

---

## 📊 Resumen del Sprint
*   **Objetivo del Sprint (Sprint Goal):** Entregar en la rama develop las historias de usuario comprometidas de Plantacert AI sobre la nueva arquitectura (backend en Quarkus y frontend en Flutter), cada una en su propia rama con backend y frontend juntos, dejando evidencia de los dailies en la Wiki de GitHub.
*   **Métricas Clave:**
    *   **Puntos de historia comprometidos:** [XX]
    *   **Puntos de historia terminados:** [XX]
    *   **Velocidad del equipo:** [XX]

---

## 🧩 Dinámica de la Retrospectiva: El Barco Velero (Sailboat)

### ⛵ 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
*Acciones, procesos o herramientas que funcionaron muy bien y nos ayudaron a lograr los objetivos.*
*   **Requerimientos claros:** Tener los 19 requerimientos (RQ-01 a RQ-19) y sus historias de usuario con criterios Dado/Cuando/Entonces ya escritos permitió empezar a desarrollar sin discutir el alcance.
*   **Conocimiento previo del dominio:** La versión anterior (FastAPI + React) sirvió de referencia funcional; ya sabíamos cómo debía comportarse cada módulo (catálogo, cuidados, germinación, IA, 2FA).
*   **Una rama por historia de usuario:** Subir cada HU en su propia rama, con backend y frontend juntos, mantuvo los cambios pequeños y fáciles de revisar antes de pasar a develop.
*   **Dailies en la Wiki de GitHub:** Dejar los dailies por escrito dio visibilidad del avance de los dos integrantes y de los bloqueos.

### ⚓ 2. ¿Qué nos frenó o detuvo? (Anclas)
*Bloqueos, cuellos de botella o inconvenientes que ralentizaron el ritmo de trabajo.*
*   **Cambio de tecnología:** Rehacer el proyecto en Quarkus (Java) y Flutter obligó a reescribir funcionalidades que ya estaban terminadas, en lugar de avanzar en nuevas.
*   **Curva de aprendizaje:** El equipo tenía poca experiencia con Quarkus y Flutter; buena parte del sprint se fue en configurar el entorno (IntelliJ, dependencias, conexión a la base de datos) y en aprender el framework.
*   **Integración de ramas:** Al unir las ramas de las HU en develop aparecieron conflictos y diferencias entre lo que cada uno tenía en local.
*   **Disponibilidad de tiempo:** Los horarios de trabajo y de otras materias hicieron que varias tareas se concentraran en los últimos días del sprint.

### 🦈 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
*Riesgos latentes que podrían convertirse en problemas graves en los próximos sprints si no los atendemos.*
*   **Bus factor:** El conocimiento de la configuración de Quarkus y del repositorio está concentrado en una sola persona; al ser un equipo de dos, la ausencia de cualquiera detiene el avance.
*   **Módulos de IA pendientes:** El diagnóstico por imagen, los consejos y la predicción de germinación (RQ-12 a RQ-15) son los más complejos de migrar y dependen de una API externa de pago; la clave nunca debe quedar expuesta en el repositorio público ni en el frontend.
*   **Falta de pruebas automatizadas:** Sin pruebas, cada merge a develop puede dañar una HU ya entregada sin que nos demos cuenta antes de la revisión del profesor.
*   **Acumulación de trabajo:** Si la velocidad no mejora, las HU de los últimos requerimientos quedarán comprimidas al final del semestre.

---

## 💡 Ideas de Mejora (Brainstorming)
*Lista de propuestas e ideas sugeridas por el equipo para solucionar las anclas o mitigar los tiburones.*
*   Sesión corta de trabajo en pareja sobre Quarkus y Flutter -> mitiga la curva de aprendizaje y el bus factor.
*   Guía de instalación y arranque en la Wiki (README de entorno) -> mitiga los problemas de configuración.
*   Integrar a develop apenas se termina cada HU y no al final del sprint -> mitiga los conflictos de integración.
*   Definir un Definition of Done común (backend + frontend + probado + daily registrado) -> mejora la dinámica diaria.
*   Estimar las HU en el Planning con puntos de historia y repartirlas de forma equilibrada -> mitiga la acumulación de trabajo.
*   Guardar la clave de la API de IA en variables de entorno desde el inicio -> mitiga el riesgo de seguridad.

---

## 🎯 Plan de Acción (Action Items)

Para que la retrospectiva sea efectiva, estas son las acciones concretas e inmediatas que se implementarán en el siguiente sprint:

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :-: | :--- | :--- | :--- |
| 1 | Documentar en la Wiki la guía de instalación y ejecución del proyecto (Quarkus + Flutter) | @[Responsable] | Cualquier integrante levanta el proyecto en local siguiendo solo la guía |
| 2 | Definir y publicar el Definition of Done antes del Planning | @[Responsable] | DoD visible en la Wiki y aplicado a todas las HU del sprint |
| 3 | Hacer merge a develop al terminar cada HU, con revisión de un compañero | @Todo el equipo | Ninguna HU llega a develop el último día; cada Pull Request tiene al menos una revisión |
| 4 | Agregar pruebas básicas a los endpoints de registro e inicio de sesión | @[Responsable] | Las pruebas se ejecutan y pasan antes de cada merge a develop |
| 5 | Registrar el daily en la Wiki cada día de trabajo | @Todo el equipo | 100 % de los dailies del sprint registrados por los dos integrantes |

---

## 💬 Notas y Conclusiones del Equipo
> **Cierre:** "La retrospectiva es un espacio seguro para inspeccionar y adaptar. El enfoque siempre está en mejorar el sistema y el proceso, no en buscar culpables."

El sprint estuvo marcado por el cambio de arquitectura. Aunque el avance funcional fue menor al esperado, el equipo quedó con el entorno configurado, un flujo de ramas definido y una base sobre la cual migrar las historias restantes con mayor velocidad.

---

## PREGUNTAS OBLIGATORIAS A RESPONDER

**¿Qué hicimos bien?**
Partimos de requerimientos e historias de usuario bien definidos, trabajamos cada HU en su propia rama con backend y frontend juntos, y dejamos los dailies registrados en la Wiki de GitHub. Además aprovechamos la versión anterior del proyecto como referencia funcional.

**¿Qué no hicimos tan bien?**
Subestimamos el tiempo de aprendizaje de Quarkus y Flutter, integramos las ramas a develop demasiado tarde, no escribimos pruebas automatizadas y concentramos el trabajo en los últimos días del sprint.

**¿Qué debemos mantener?**
Una rama por historia de usuario, los dailies en la Wiki, los criterios de aceptación Dado/Cuando/Entonces como guía de desarrollo y la comunicación constante del equipo sobre los bloqueos.

**¿Qué debemos evitar?**
Dejar los merges y las pruebas para el final, comprometer historias sin estimarlas, depender de una sola persona para la configuración del proyecto y subir claves o credenciales al repositorio.