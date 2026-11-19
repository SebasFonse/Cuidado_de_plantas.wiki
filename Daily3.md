**Daily12 Fecha:** 17/11/2026 - **Hora:** 1:00 p.m.
 
**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña y Paula Valeria Caballero Velandia
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Limpieza del diseño de la app (rama feature/diseno-foto-planta): la foto de la planta ahora acompaña todos los módulos con animación (inicio con la fila "Tus plantas", catálogo, página de la planta con portada y formulario de nuevo cuidado), y el formulario de agregar planta quedó dividido en secciones con vista previa de la foto. Ajuste pedido por el profesor: cuando la planta no tiene foto, el ícono corresponde a su tipo según la especie o el nombre (🌵 cactus, 🌸 orquídea, 🌹 rosa, 🌳 árbol, 🌿 aromática, etc.). También se corrigió que en la versión web no cargaban algunas fotos de internet. Pruebas automáticas nuevas y CI en verde. PR [#24](https://github.com/SebasFonse/Cuidado_de_plantas/pull/24) abierto hacia test. | Ninguno. | Revisar el PR #24 con el equipo, mostrar los cambios al profesor e integrar a test y develop. |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Ajuste de días del cuidado terminado: primer día y último día del periodo (último opcional) con calendario, atajos de duración y validación para que el último día no quede antes del primero; cada cuidado muestra su periodo, la próxima fecha y su estado. Integrado junto con el filtro y la base de datos de especies por PR [#22](https://github.com/SebasFonse/Cuidado_de_plantas/pull/22) a test y [#23](https://github.com/SebasFonse/Cuidado_de_plantas/pull/23) a develop, con las pruebas de Quarkus y Flutter pasando y desplegado en Vercel. | Ninguno. | Revisar el PR #24 de Paula e integrarlo a test y develop. Preparar la revisión del Sprint 3 con el profesor. |
 
***
 
**Daily11 Fecha:** 11/11/2026 - **Hora:** 3:15 p.m.
 
**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña y Paula Valeria Caballero Velandia
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | | | |
| [HU08](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU08) | Sebastian Andres Fonseca Acuña | Barra de búsqueda del catálogo terminada y subida a la rama feature/mejoras-profesor con el CI en verde. Creación de la base de datos de especies: tabla especies en Neon que se llena al arrancar la API con especies comunes (nombre científico y común) y endpoint GET /api/especies con búsqueda; al registrar una planta el campo Especie sugiere las especies mientras se escribe. | Ninguno. | Ajuste de días del cuidado: agregar el primer día y el último día del periodo (por ejemplo, desde cuándo y hasta cuándo se riega), con calendario, atajos de duración (sin fin, 1 semana, 1 mes, 3 meses) y validación para que el último día no quede antes del primero. Mostrar en cada cuidado su periodo, la próxima fecha y su estado (en N días, toca hoy, atrasado o periodo terminado). Integrar por PR a test y a develop. |
 
***
 
**Daily10 Fecha:** 09/11/2026 - **Hora:** 7:00 p.m.
 
**Asistentes:** (Developers) Sebastian Andres Fonseca Acuña y Paula Valeria Caballero Velandia
 
| HU | Developer | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--|:--:|:--|
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Paula Valeria Caballero Velandia | Revisión de las mejoras indicadas por el profesor (barra de búsqueda de plantas, ajuste del primer y último día del cuidado y diseño más llamativo). Planificación con Sebastián: reparto de las mejoras y orden de trabajo del sprint 3. | Ninguno. | Revisar el diseño actual de la app frente a la versión web y definir qué mejorar visualmente. |
| [HU04](https://github.com/SebasFonse/Cuidado_de_plantas/wiki/HU04) | Sebastian Andres Fonseca Acuña | Revisión de las mejoras pedidas por el profesor y creación de la rama feature/mejoras-profesor desde develop. Implementación del filtro del catálogo "Mis plantas": barra de búsqueda por una parte del nombre de la planta (también por especie), sin importar mayúsculas ni tildes, con contador de resultados, mensaje cuando ninguna planta coincide y botón para limpiar la búsqueda. Rediseño de la aplicación basado en la versión web (paleta verde, tarjetas redondeadas y catálogo en cuadrícula). Pruebas automáticas del filtro. | Ninguno. | Terminar el filtro y crear la base de datos de especies para elegir la especie al registrar una planta. |
 