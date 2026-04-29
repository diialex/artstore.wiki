# Decisiones en la base de datos
## Roles:
Para establecer el sistema de roles, se ha definido una tabla roles que esté unida mediante una relación N a M con la tabla de los usuarios, para así poder asignar permisos a cada usuario rápidamente.
## Address:
Para las direcciones donde recibirán los usuarios sus productos hemos decidido hacer una relación 1 a N permitiendo que un usuario tenga varias direcciones.
## Estructura de pagos:
Para los pedidos(tabla order) se han decidido tratarlos como carritos, que sean completados cuando su pago(tabla payment) sea completado, cada order almacenará varios order_item que son los que determinará la compra del usuario, así todo lo finalizado se guardará en payments sin modificar el valor de los productos que se compraron en esa fecha.
# Decisiones en el código
## Pasarela de pago:
Para implementar los pagos hemos usado [stripe](https://stripe.com/es) y sus vistas para que este procese las sesiones de pago y una vez estas estén pagadas actualizar el objeto de payment (Al cual se le han asignado los datos que nos interesa de la sesión de stripe) a pagado.
## Validadores de roles:
A parte de insertar condicionales en la vista para que no aparezcan botones que no pertenezcan a los roles del usuario que haya iniciado sesión, para ello se ha hecho uso de las Policies donde definiremos si tienen permiso para cada operación CRUD, después, se usa la función can en la Route donde le pasamos la Policie del modelo al que pertenece y la acción a realizar.
## Loggin y autentificación:
Hemos implementado lo que está explicando en las prácticas a cerca de Fortify.
## Gestor de mails:
Hemos implementado lo que se ha visto en clase a cerca de MailTramp.