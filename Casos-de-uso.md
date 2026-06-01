CU-01: Registro de usuario
Actor: Usuario

Descripción: Permite a todos los usuarios crear su cuenta, leer los datos de ella, actualizarla y eliminarla.

Precondiciones: Ninguna.

Flujo Principal:

El usuario pulsa en ‘Registrarse’.

El sistema muestra un formulario con los datos que se requiere para crear una cuenta.

El usuario rellena todos los campos obligatorios y pulsa en enviar.

El sistema guarda la información del usuario en la base de datos y le proporciona los permisos adecuados.

Postcondición: El usuario ya puede acceder a las funciones de comprador.

CU-02: Gestión de Carrito de Compras
Actor: Comprador

Descripción: El usuario selecciona productos para una futura compra.

Precondiciones: El usuario está navegando por el catálogo de productos.

Flujo Principal:

El comprador selecciona "Añadir al carrito" en un producto específico.

El sistema, si el producto es una prenda, pide la talla de esta, si no, lo añade directamente al carrito.

El sistema crea un CartItem vinculado al producto y actualiza el precio total del carrito.

El comprador puede actualizar la cantidad de cada producto o eliminarlos según lo desee.

Postcondición: El carrito contiene la lista de productos actualizada para el checkout.

CU-03: Realización de Pedido
Actor: Comprador

Descripción: Proceso de formalización de la compra y pago.

Precondiciones: El comprador tiene al menos un artículo en el Cart y ha iniciado sesión.

Flujo Principal:

El comprador solicita "Finalizar Compra".

El sistema transforma los CartItems en OrderItems.

Se genera un objeto Order con estado "Pendiente".

El sistema solicita la dirección de envío y el método de pago.

Se invoca processPayment() de la clase Payment.

Si el pago es exitoso, el sistema cambia el estado de la Order a "Pagado" y descuenta el stock en Product.

Flujo Alternativo: Si el pago es rechazado, se notifica al usuario y el pedido permanece en estado "Cancelado" o "Pendiente de pago".

Postcondición: El pedido queda registrado para su preparación y envío.

CU-04: Pago de Producto
Actor: Comprador / Pasarela de Pago

Descripción: Permite al usuario realizar el desembolso económico para completar su pedido.

Precondiciones: El usuario tiene una Order con estado "Pendiente" y ha introducido sus datos de envío.

Flujo Principal:

El sistema muestra el resumen total a pagar y solicita los datos de la tarjeta o método de pago.

El comprador introduce los datos y pulsa "Confirmar Pago".

El sistema conecta con el proveedor de pagos (Stripe/PayPal) mediante processPayment().

El sistema recibe la confirmación de la transacción.

El sistema genera un recibo digital y actualiza la orden a estado "Pagado".

Postcondición: El pedido queda registrado para su preparación y envío.

CU-05: Inicio de Sesión (Login)
Actor: Usuario

Descripción: Permite a un usuario registrado acceder a su perfil y funciones privadas.

Precondiciones: El usuario debe tener una cuenta creada previamente.

Flujo Principal:

El usuario pulsa en 'Iniciar Sesión'.

El sistema solicita el correo electrónico y la contraseña.

El usuario introduce sus credenciales y envía el formulario.

El sistema valida los datos contra la base de datos.

El sistema inicia la sesión y redirige al usuario a la página de inicio o a su perfil.

Flujo Alternativo: Si las credenciales son incorrectas, el sistema muestra un mensaje de error y permite reintentar o recuperar contraseña.

Postcondición: El usuario tiene acceso a su carrito personal y gestión de pedidos.

CU-06: Recuperación de Contraseña
Actor: Usuario

Descripción: Permite al usuario volver a acceder a su cuenta en caso de haber olvidado su clave.

Precondiciones: El usuario debe conocer el correo electrónico vinculado a su cuenta.

Flujo Principal:

El usuario pulsa en '¿Olvidaste tu contraseña?'.

El sistema solicita el correo electrónico.

El sistema genera un token temporal de seguridad y envía un enlace por email.

El usuario pulsa el enlace del email y es redirigido a una página de cambio de clave.

El usuario introduce la nueva contraseña y confirma.

El sistema actualiza la contraseña en la base de datos e invalida el token.

Postcondición: El usuario ya puede hacer Login con su nueva contraseña.

CU-07: Gestión de Direcciones de Envío
Actor: Comprador / Administrador

Descripción: Permite al usuario crear, leer, actualizar y eliminar (CRUD) sus direcciones de envío. El administrador puede gestionar las direcciones de cualquier usuario.

Precondiciones: El usuario debe estar autenticado.

Flujo Principal:

El usuario accede a la sección de "Mis Direcciones".

El sistema muestra las direcciones vinculadas a su ID.

El usuario selecciona "Crear Dirección" y rellena el formulario.

El sistema guarda los datos a través del controlador y servicio correspondientes.

El sistema redirige al usuario con un mensaje de éxito.

Flujo Alternativo: Si un Administrador edita una dirección, el sistema verifica sus roles y le permite guardar cambios a nombre de otro ID.

Postcondición: La dirección queda disponible para ser seleccionada durante el proceso de Checkout.

CU-08: Gestión del Catálogo y Atributos (Categorías y Tallas)
Actor: Administrador

Descripción: Permite estructurar la tienda creando categorías y tallas para asignarlas a los productos.

Precondiciones: El usuario debe tener rol de Administrador.

Flujo Principal:

El administrador accede al panel de control.

Navega a la sección de Categorías o Tallas.

Añade una nueva categoría o talla en el sistema.

El sistema actualiza la base de datos y borra la caché para que los clientes vean los cambios inmediatamente.

Postcondición: La nueva categoría/talla está disponible para asociarse a productos nuevos o existentes.

CU-09: Navegación, Filtrado y Caché del Catálogo
Actor: Visitante / Comprador

Descripción: Permite al usuario visualizar productos en el home, filtrarlos por categoría y ordenarlos por precio o novedad, cargando la información a alta velocidad.

Precondiciones: Ninguna.

Flujo Principal:

El usuario entra a la página principal.

Selecciona un filtro (ej. "Vestidos") y un orden ("Precio: Menor a Mayor").

El sistema busca en Caché si esa consulta ya existe; si existe, la devuelve instantáneamente.

Si no existe, consulta la base de datos, la guarda en Caché y se la muestra al usuario.

Postcondición: El usuario visualiza la lista de productos deseada con un tiempo de carga mínimo.

CU-10: Gestión de Roles y Permisos
Actor: Administrador

Descripción: Asignación de niveles de acceso a los usuarios registrados.

Precondiciones: Ser Administrador del sistema.

Flujo Principal:

El admin accede a la gestión de usuarios.

Selecciona un usuario estándar y le otorga el rol de "Administrador".

El sistema guarda la relación en la base de datos.

Postcondición: El usuario modificado ahora tiene acceso a rutas protegidas por el panel de administración.

CU-11: Gestión de Productos (CRUD de Inventario)
Actor: Administrador

Descripción: Permite al administrador añadir nuevos artículos de ropa, subir sus imágenes, actualizar sus precios/stock y eliminarlos del catálogo.

Precondiciones: El usuario debe estar autenticado y tener el rol de Administrador.

Flujo Principal:

El administrador accede a la sección de productos en el panel de control.

Selecciona "Añadir Producto" y rellena el formulario (nombre, precio, categoría, imagen, stock).

El sistema valida los datos (a través de CreateProductRequest).

El sistema guarda la imagen en el servidor, registra el producto en la base de datos y borra la caché de Redis (RedisService::flushProducts()).

El sistema redirige al listado de productos con un mensaje de éxito.

Postcondición: El nuevo producto es visible en la tienda para todos los clientes.

CU-12: Gestión y Actualización de Pedidos
Actor: Administrador

Descripción: Permite al personal de la tienda visualizar todos los pedidos realizados por los clientes y actualizar su estado de envío (Ej: "En preparación", "Enviado", "Entregado").

Precondiciones: El usuario debe tener rol de Administrador.

Flujo Principal:

El administrador accede al panel de pedidos (OrderController).

El sistema muestra una lista con todos los pedidos, filtrables por estado o fecha.

El administrador selecciona un pedido específico para ver sus detalles (productos, dirección del cliente).

El administrador cambia el estado del pedido a "Enviado".

El sistema actualiza el estado en la base de datos.

Postcondición: El cliente puede ver el nuevo estado de su pedido en su perfil.

CU-13: Generación y Envío de Factura Automatizada
Actor: Sistema / Comprador

Descripción: Generación del recibo de compra a partir de la vista SQL y envío automático por correo electrónico al cliente tras un pago exitoso.

Precondiciones: El cliente debe haber completado el pago de un pedido (CU-03 / CU-04).

Flujo Principal:

La pasarela de pago confirma que la transacción ha sido exitosa.

El sistema consulta la vista SQL (order_invoice_lines) para recopilar todos los datos cruzados del pedido, cliente y productos.

El sistema inyecta estos datos en la clase OrderConfirmed (Mailable).

El sistema renderiza la vista HTML de la factura y la encola (Queue) para su envío en segundo plano.

El servidor de correo envía el email al comprador.

Postcondición: El comprador recibe un correo electrónico con el desglose exacto de su compra.

CU-14: Uso del Carrito como Invitado (Guest Cart)
Actor: Visitante (Usuario no registrado)

Descripción: Permite a un usuario que no ha iniciado sesión añadir productos al carrito temporalmente utilizando sesiones o cookies.

Precondiciones: El visitante está navegando por el catálogo.

Flujo Principal:

El visitante selecciona "Añadir al carrito" en una prenda.

El sistema identifica que no hay sesión iniciada e invoca al GuestCartService.

El artículo se guarda en el almacenamiento temporal (sesión/cookie) del navegador del visitante.

El visitante decide finalizar la compra.

El sistema le pide que inicie sesión o se registre (CU-01 / CU-05).

Tras autenticarse, el sistema fusiona el carrito de invitado con el carrito real de su cuenta en la base de datos.

Postcondición: Los artículos seleccionados como invitado no se pierden y pasan a formar parte del pedido oficial.

CU-15: Visualización del Historial de Compras
Actor: Comprador

Descripción: Permite a un cliente consultar todos los pedidos que ha realizado en el pasado, ver sus facturas y comprobar el estado actual de los envíos en curso.

Precondiciones: El usuario debe estar autenticado.

Flujo Principal:

El cliente accede a la sección "Mis Pedidos" desde su perfil.

El sistema consulta la base de datos buscando las órdenes vinculadas al ID del usuario.

El sistema muestra un listado ordenado cronológicamente con el número de pedido, fecha, estado y total.

El cliente hace clic en un pedido específico para ver el detalle de las prendas compradas y descargar su factura.

Postcondición: El cliente se mantiene informado sobre el estado de sus compras de forma autónoma.