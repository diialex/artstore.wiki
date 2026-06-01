# Requisitos funcionales
ID | Módulo | Descripción
-- | -- | --
RF-01 | Gestión de Usuarios | El sistema debe permitir el registro, inicio de sesión y actualización de perfiles para compradores.
RF-02 | Catálogo de Productos | Los usuarios deben tener acceso a una lista de productos, que puedan filtrar por categorías para facilitar la búsqueda.
RF-03 | Gestión de Carrito | El usuario podrá añadir, eliminar y modificar la cantidad de artículos en su carrito antes de proceder al pago.
RF-04 | Gestión de Productos | El vendedor podrá añadir, actualizar y eliminar sus productos
RF-05 | Procesamiento de Pedidos | El sistema debe generar una orden vinculando los productos del carrito, calculando el total y asignando una dirección de envío.
RF-06 | Pasarela de Pagos | El sistema debe procesar transacciones financieras de forma segura y permitir la generación de recibos.
RF-07 | Seguimiento de Envío | El sistema debe permitir actualizar el estado del paquete y proporcionar un número de rastreo al comprador.
**RF-08****Libreta de Direcciones**El sistema permitirá a los usuarios almacenar múltiples direcciones de envío y facturación, permitiendo al administrador editarlas si el cliente lo solicita.**RF-09****Control de Acceso (RBAC)**El sistema restringirá el acceso a las funciones de gestión (CRUD de productos, categorías, tallas y roles) exclusivamente a los usuarios con permisos de Administrador.**RF-10****Atributos de Producto**El sistema requerirá que la ropa y productos puedan clasificarse por Categorías dinámicas y Tallas, gestionadas desde el panel de administración.**RF-11****Panel de Administración**El sistema proveerá una vista centralizada de administración (`ControlPanel`) para gestionar el negocio de forma unificada.**RF-12****Integración Stripe/Pagos**El sistema diferenciará la lógica del carrito (`PaymentController`) de la comunicación estricta con la API del banco (`StripeController`) para el manejo de webhooks y seguridad de tarjetas.

# Requisitos no funcionales
* **Rendimiento:** La plataforma debe cargar la galería de imágenes de productos en menos de 2 segundos para evitar el abandono del usuario.
* **Seguridad:** Todas las contraseñas de los usuarios deben estar encriptadas y las transacciones deben cumplir con estándares SSL.
* **Escalabilidad:** La arquitectura del sistema debe ser capaz de adaptarse a posibles aumentos de carga evitando pérdidas o errores.
* **Responsividad:** La interfaz debe ser completamente funcional en dispositivos móviles, dado que gran parte del tráfico de moda proviene de estos dispositivos.

