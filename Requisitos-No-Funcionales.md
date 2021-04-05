# Atributos de calidad

En esta sección se detallan los atributos de calidad que se van a tener como prioridad durante el desarrollo del proyecto:

* __Seguridad__: Importante considerar mecanismos de autenticación. Autorización o derechos de los usuarios en el sistema. Integridad de los datos para que los datos no sean alterados.
* __Usabilidad__: Garantizar facilidad de uso y aprendizaje a los diferentes roles (estudiantes y tutores).
* __Portabilidad__: Se deberá garantizar que la aplicación funcione en diferentes plataformas.
* __Modificabilidad__: El sistema puede cambiar así que debería poderse adaptar a nuevos requerimientos funcionales y no funcionales.

# Especificación de Requisitos no funcionales

A continuación se pueden observar la especificación de los requisitos no funcionales mediante escenarios de calidad:

| Atributo de Calidad | Usabilidad |
|-----------------------------------------------|----------------|
| _Escenario_ | El sistema debe ser capaz de adaptarse al tamaño de pantalla de los diferentes dispositivos (Celular, pc, tablet), organizando la información para que sea fácil de entender para el usuario  |
| _Origen del evento_ | Usuarios |
| _Evento_ | Ingresar a la aplicación desde un dispositivo |
| _Artefacto_ | Sistema |
| _Entorno_ | Funcionalidades del sistema |
| _Respuesta_ | Organizar la información de acuerdo al tamaño de la pantalla del usuario |
| _Medida de Respuesta_ | 1 milisegundo |

| Atributo de Calidad | Modificabilidad |
|------------|----------------|
| _Escenario_ | El sistema debe estar abierto a la hora de realizar cambios en los algoritmos y métodos de los que se compone, sin perjudicar la funcionalidad que este ya posee. |
| _Origen del evento_ | Desarrolladores |
| _Evento_ | Adición o actualización de una funcionalidad. |
| _Artefacto_ | Sistema |
| _Entorno_ | Funcionalidades del sistema |
| _Respuesta_ | Adición o Actualización de una funcionalidad en el sistema |
| _Medida de Respuesta_ | Máximo 25 días dependiendo el número de cambios o funciones adicionadas. |

| Atributo de Calidad | Seguridad |
|------------|----------------|
| _Escenario_ | El sistema deberá actualizarse inmediatamente cuando un administrador cambie el rol de un empleado, de manera tal que no le permita acceder a las funcionalidades que este tenía cuando desempeñaba dicho rol. |
| _Origen del evento_ | Administrador |
| _Evento_ | Cambiar el rol de un empleado. |
| _Artefacto_ | Sistema. |
| _Entorno_ | En cualquier momento |
| _Respuesta_ | Los cambios se ven reflejados en el sistema, de manera que cuando el empleado quiera ingresar no se le permita acceder a las funcionalidades del rol en que se encontraba. |
| _Medida de Respuesta_ | Menor a 3 segundos después de efectuarse el cambio. |

| Atributo de Calidad | Portabilidad  |
|------------|----------------|
| _Escenario_ | El sistema debe funcionar bajo diferentes sistemas operativos (Windows, linux, macOS, iOS, Android) |
| _Origen del evento_ | Usuarios |
| _Evento_ | Ejecución de la aplicación |
| _Artefacto_ | Sistema |
| _Entorno_ | Funcionalidades del sistema |
| _Respuesta_ | El sistema ejecuta la aplicación. |
| _Medida de Respuesta_ | 1 milisegundo |