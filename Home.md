# 1.Definicion del problema 
Por lo menos en la actualidad , hay ciertos accesos a servicios medicos oportunos y de una calidad que puede representar un gran desafio , sobretodo en las zonas rurales o para ciertas personas que tengan limitacion en el tema de movibilidad.El tema de la falta de atencion medica inmediata puede perjudicar el estado de salud de los pacientes y podria generar bastante congestion en los servicios presenciales.

Tenemos como alternativa electronica la telemedicina lo cual nos permitiria conectar con los pacientes de forma remota con profesionales de la salud a traves de herramientas digitales, sin embargo varias soluciones existentes son bastante complejas o que eso requiere de recursos muy costosos.

Para todo esto se plantea que se pueda desarrollar una aplicacion basica de telemedicina ya que esto facilitaria la comunicacion entre paciente y medico mediante citas virtuales,esto puede garantizar un entorno sencillo , accesible y sobretodo seguro.

# 2.Objetivos 
## Ojetivo general

 Se desarrollara una aplicacion de telemedicina que permite a los usuarios poder agendar y realizar consultas medicas virtuales de forma rapida,accesible y segura. 

## Objetivos especificos
 
-Se permitira realizar registro y autenticacion de pacientes y medicos.
 
-Se facilitara la gestion de citas medicas virtuales mediante una interfaz intuitiva.
 
-Se podra integrar un modulo de videollamada basica para la atencion en linea.

-Puede garantizar la confidencialidad de la informacion medica y personal de los usuarios.

-Se podra proveer notificaciones y recordatorios de citas para optimizar la atencion.

# 3.Requerimientos funcionales

1.El sistema necesita facilitar la inscripción de nuevos usuarios, ya sean pacientes o médicos. 

2.El usuario necesita la capacidad de acceder con datos válidos. 

3.El sistema debe permitir que el paciente organise una cita con el médico. 

4.El médico debe tener acceso a las citas que se han fijado. 

5.El sistema debe enviar alertas de confirmación y recordatorios sobre las citas. 

6.El sistema deberá permitir realizar consultas a través de videollamadas o mensajes. 

7.El paciente debe poder revisar su historial de citas anteriores. 

8.El médico tiene que poder anotar observaciones simples tras cada cita. 

9.El sistema debe presentar información básica del perfil del usuario. 

10.El sistema debe ofrecer una manera segura de cerrar sesión.
    
# 4. Requerimientos no funcionales

La interfaz necesita ser simple, comprensible y accesible para cualquier usuario. 

La aplicación tiene que asegurar que la información sea confidencial utilizando medidas de seguridad adecuadas. 

El tiempo que tarda en cargar cada pantalla no puede exceder de 3 segundos. 

El sistema debe funcionar bien en dispositivos móviles y en navegadores web actuales. 

La base de datos debe facilitar copias de seguridad automáticas para prevenir la pérdida de información.

# 5.Historias de usuario 
| ID | Historia de usuario | Criterios de aceptacion | Prioridad |
| :---         |     :---:      |          :---: |           :---:|
| HU1   |  Como paciente, quiero registrarme en la aplicación para crear mi perfil. | El sistema debe guardar mis datos personales correctamente.    | Alta |
| HU2   |  Como médico, quiero registrarme para ofrecer mis servicios médicos en línea. | Debe verificarse mi identidad profesional antes de activar el perfil.      | Alta |
| HU3   |  Como paciente, quiero iniciar sesión para acceder a mis citas. | Se debe validar usuario y contraseña correctamente.      | Alta |
| HU4   |  Como médico, quiero iniciar sesión para revisar mis consultas programadas. | Se debe mostrar una lista de citas confirmadas.      | Alta |
| HU5   |  Como paciente, quiero agendar una cita médica con un especialista disponible. | El sistema debe mostrar disponibilidad y confirmar la cita.      | Alta |
| HU6   |  Como médico, quiero ver la lista de pacientes agendados para el día. | Debe mostrarse la fecha, hora y nombre del paciente      | Alta |
| HU7   |  Como paciente, quiero recibir notificaciones de recordatorio antes de mi cita. | Debe enviarse una notificación 1 hora antes.      | Media|
| HU8   |  Como paciente,quiero acceder a la videollamada con el medico desde la app | El sistema debe abrir la sala virtual con un enlace único      | Alta|
| HU9   |  Como médico, quiero escribir observaciones sobre la consulta realizada | Las notas deben guardarse junto al historial del paciente.      | Media|
| HU10   |  Como paciente, quiero revisar mi historial de citas médicas. | Se debe mostrar fecha, médico y motivo de cada cita.      | Media|
| HU11   |  Como usuario, quiero editar mi perfil personal | Los cambios deben guardarse correctamente en la base de datos.      | Media|
| HU12   |  Como usuario, quiero cerrar sesión para proteger mi privacidad. | La sesión debe finalizar completamente.      | Alta|
| HU13   |  Como paciente, quiero recibir un mensaje de confirmación al agendar una cita. | El sistema debe mostrar un mensaje y enviar notificación.      | Media|
| HU14   | Como médico, quiero actualizar mi disponibilidad de horarios. | Los pacientes deben ver los horarios actualizados al instante.      | Media|
| HU15   | Como usuario, quiero recuperar mi contraseña en caso de olvido |Se debe enviar un enlace de restablecimiento al correo.      | Media|

