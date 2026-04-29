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
## Integración y personalización de Bootstrap 5 mediante SASS:
En lugar de utilizar el archivo CSS genérico de Bootstrap mediante CDN o aplicar estilos en línea, hemos optado por instalar el código fuente vía NPM. Mediante el uso de Vite y un preprocesador (app.scss), hemos compilado SASS puro para sobrescribir las variables core ($primary, $secondary, etc.), logrando una paleta de colores profesional y adaptada a la identidad de la marca.
## Arquitectura de Componentes (Blade):
Para evitar la repetición de código y la estructura monolítica típica de las plantillas descargadas de internet, hemos troceado la interfaz utilizando el sistema de componentes de Laravel (<x-layout>), aislando elementos globales como el navbar y el footer para hacer el proyecto más escalable.
## Autenticación "Offcanvas" (UX Avanzada):
Hemos diseñado una experiencia de usuario personalizada inyectando el sistema de inicio de sesión y registro de Laravel (Fortify) dentro de un menú lateral dinámico (Offcanvas). Gracias a las directivas de Blade (@guest y @auth), el menú detecta y adapta su contenido según el estado de la sesión, una integración a medida que no proporciona ninguna plantilla base.
## Efectos UI Customizados:
Para la vista principal (/), se ha desarrollado un sistema de cuadrícula (grid) donde las categorías no son simples imágenes estáticas, sino contenedores interactivos que reproducen vídeos en bucle (muted loop playsinline) y responden al cursor con efectos de oscurecimiento (opacity-25), aportando un mayor dinamismo a la interfaz.
