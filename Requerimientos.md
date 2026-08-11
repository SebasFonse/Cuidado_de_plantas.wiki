Código | Descripción | Rol | Usuario Funcional
-- | -- | -- | --
RQ-01 | Valeria quiere poder crear una cuenta   en el sistema ingresando su nombre, correo electrónico y una contraseña de   mínimo 8 caracteres. Una vez registrada, el sistema debe redirigirla al   inicio de sesión con un mensaje de confirmación. | @Grupo5 | Valeria
RQ-02 | Valeria debe poder iniciar sesión con   su correo y contraseña. El sistema debe autenticarla mediante un token JWT   que le permita acceder a todas las funcionalidades protegidas de la   aplicación. | @Grupo5 | Valeria
RQ-03 | Valeria quiere poder activar desde su   perfil una capa de seguridad adicional mediante autenticación en dos pasos   (2FA). Al activarla, el sistema debe mostrarle un código QR para escanear con   su aplicación autenticadora y pedirle un código de confirmación. Una vez   activado, cada inicio de sesión requerirá un código de 6 dígitos generado en   su teléfono. En cualquier momento puede desactivar esta opción. | @Grupo5 | Valeria
RQ-04 | Valeria quiere registrar una planta en   su catálogo indicando su nombre, especie, ubicación, descripción y una URL de   imagen. El sistema debe guardar esta información y asociarla únicamente a su   cuenta. | @Grupo5 | Valeria
RQ-05 | Cuando Valeria selecciona una planta de   su catálogo, debe poder ver toda su información y editarla en cualquier   momento si comete un error o si desea actualizarla. | @Grupo5 | Valeria
RQ-06 | Valeria debe poder eliminar una planta   de su catálogo. Al hacerlo, el sistema debe eliminar también todos los   cuidados, germinaciones y diagnósticos asociados a esa planta. | @Grupo5 | Valeria
RQ-07 | Valeria quiere agregar cuidados   periódicos a cada planta indicando el tipo de cuidado (riego, fertilización,   poda, exposición a la luz, trasplante u otro), la frecuencia en días con que   debe realizarse, la última fecha en que lo hizo y notas opcionales. El   sistema debe calcular automáticamente cuántos días faltan para el próximo   cuidado. | @Grupo5 | Valeria
RQ-08 | Valeria debe poder editar cualquier   cuidado registrado si cambia la frecuencia, las notas u otro dato, y también   eliminarlo si ya no aplica para esa planta. | @Grupo5 | Valeria
RQ-09 | Cuando Valeria realiza un cuidado,   quiere marcarlo como completado. Al hacerlo, el sistema debe actualizar   automáticamente la fecha del último cuidado y recalcular los días restantes   para el próximo. | @Grupo5 | Valeria
RQ-10 | Valeria quiere iniciar un proceso de   seguimiento de germinación para cualquiera de sus plantas, indicando la fecha   de inicio y observaciones iniciales. El sistema debe permitirle registrar   este proceso en cualquier momento. | @Grupo5 | Valeria
RQ-11 | Durante el proceso de germinación,   Valeria quiere registrar las etapas que va alcanzando su planta (semilla,   germinación, plántula, crecimiento, maduro), indicando la fecha en que llegó   a cada etapa y las observaciones que tenga. El sistema debe mostrar estas   etapas como una línea de tiempo visual. | @Grupo5 | Valeria
RQ-12 | Cuando Valeria nota que una de sus   plantas no se ve bien, quiere subir una foto al sistema para que la   inteligencia artificial analice la imagen y le entregue: el diagnóstico del   problema detectado, el nivel de confianza (alto, medio o bajo) y los pasos concretos   para tratar la planta. El sistema debe guardar este diagnóstico en el   historial de la planta. | @Grupo5 | Valeria
RQ-13 | Al seleccionar una planta en el módulo   de diagnóstico, el sistema debe cargar automáticamente la imagen registrada   de esa planta en el área de subida, permitiéndole a Valeria usarla   directamente o reemplazarla con una foto nueva. | @Grupo5 | Valeria
RQ-14 | Valeria quiere poder solicitar consejos   de cuidado personalizados para cualquiera de sus plantas. Puede agregar un   contexto adicional sobre lo que está observando (por ejemplo, hojas amarillas   o tallo débil). El sistema debe usar el perfil de la planta y el contexto   para generar recomendaciones específicas sobre riego, nutrición, luz y   problemas comunes. | @Grupo5 | Valeria
RQ-15 | Cuando Valeria tiene una planta en   proceso de germinación, quiere pedirle al sistema una predicción basada en el   historial de etapas registradas. La IA debe indicarle el tiempo estimado para   la siguiente etapa, la probabilidad de éxito y los cuidados recomendados para   ese momento. | @Grupo5 | Valeria
RQ-16 | Al ingresar a la aplicación, Valeria   debe ver un panel de inicio con un resumen que muestre el total de plantas   registradas, la cantidad de cuidados pendientes y cuántos de ellos son   urgentes (ya superaron la fecha en que debían realizarse). | @Grupo5 | Valeria
RQ-17 | Valeria quiere poder buscar plantas en   su catálogo utilizando una parte del nombre o de la especie, para encontrar   rápidamente la planta que necesita sin tener que recorrer toda la lista. | @Grupo5 | Valeria
RQ-18 | Valeria quiere ver sus cuidados   pendientes organizados por urgencia, mostrando primero los que ya superaron   su fecha y luego los próximos ordenados por los que tienen menos días   restantes. | @Grupo5 | Valeria
RQ-19 | Valeria quiere ver el historial   completo de diagnósticos realizados sobre una planta específica, ordenado del   más reciente al más antiguo, para comparar cómo ha evolucionado el estado de   esa planta con el tiempo. | @Grupo5 | Valeria



<!--EndFragment-->
</body>

</html>
