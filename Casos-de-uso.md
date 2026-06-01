## CU-01: Registro de usuario

**Actor:** Usuario

**Descripción:** Permite a todos los usuarios crear su cuenta, leer los datos de ella, actualizarla y eliminarla.

**Precondiciones:** Ninguna.

**Flujo Principal:**

1. El usuario pulsa en ‘Registrarse’.
2. El sistema muestra un formulario con los datos que se requiere para crear una cuenta.
3. El usuario rellena todos los campos obligatorios y pulsa en enviar.
4. El sistema guarda la información del usuario en la base de datos y le proporciona los permisos adecuados.

**Postcondición:** El usuario ya puede acceder a las funciones de comprador.

## CU-02: Gestión de Carrito de Compras

**Actor:** Comprador

**Descripción:** El usuario selecciona productos para una futura compra.

**Precondiciones:** El usuario está navegando por el catálogo de productos.

**Flujo Principal:**

1. El comprador selecciona "Añadir al carrito" en un producto específico.
2. El sistema, si el producto es una prenda, pide la talla de esta, si no, lo añade directamente al carrito.
3. El sistema crea un CartItem vinculado al producto y actualiza el precio total del carrito.
4. El comprador puede actualizar la cantidad de cada producto o eliminarlos según lo desee.

**Postcondición:** El carrito contiene la lista de productos actualizada para el checkout.

## CU-03: Realización de Pedido

**Actor:** Comprador

**Descripción:** Proceso de formalización de la compra y pago.

**Precondiciones:** El comprador tiene al menos un artículo en el Cart y ha iniciado sesión.

**Flujo Principal:**

1. El comprador solicita "Finalizar Compra".
2. El sistema transforma los CartItems en OrderItems.
3. Se genera un objeto Order con estado "Pendiente".
4. El sistema solicita la dirección de envío y el método de pago.
5. Se invoca processPayment() de la clase Payment.
6. Si el pago es exitoso, el sistema cambia el estado de la Order a "Pagado" y descuenta el stock en Product.

**Flujo Alternativo:** Si el pago es rechazado, se notifica al usuario y el pedido permanece en estado "Cancelado" o "Pendiente de pago".

**Postcondición:** El pedido queda registrado para su preparación y envío.

## CU-04: Pago de Producto

**Actor:** Comprador / Pasarela de Pago

**Descripción:** Permite al usuario realizar el desembolso económico para completar su pedido.

**Precondiciones:** El usuario tiene una Order con estado "Pendiente" y ha introducido sus datos de envío.

**Flujo Principal:**

1. El sistema muestra el resumen total a pagar y solicita los datos de la tarjeta o método de pago.
2. El comprador introduce los datos y pulsa "Confirmar Pago".
3. El sistema conecta con el proveedor de pagos (Stripe/PayPal) mediante `processPayment()`.
4. El sistema recibe la confirmación de la transacción.
5. El sistema genera un recibo digital y actualiza la orden a estado "Pagado".

**Postcondición:** El pedido queda registrado para su preparación y envío.

## CU-05: Inicio de Sesión (Login)

**Actor:** Usuario

**Descripción:** Permite a un usuario registrado acceder a su perfil y funciones privadas.

**Precondiciones:** El usuario debe tener una cuenta creada previamente.

**Flujo Principal:**

1. El usuario pulsa en 'Iniciar Sesión'.
2. El sistema solicita el correo electrónico y la contraseña.
3. El usuario introduce sus credenciales y envía el formulario.
4. El sistema valida los datos contra la base de datos.
5. El sistema inicia la sesión y redirige al usuario a la página de inicio o a su perfil.

**Flujo Alternativo:** Si las credenciales son incorrectas, el sistema muestra un mensaje de error y permite reintentar o recuperar contraseña.

**Postcondición:** El usuario tiene acceso a su carrito personal y gestión de pedidos.

## CU-06: Recuperación de Contraseña

**Actor:** Usuario

**Descripción:** Permite al usuario volver a acceder a su cuenta en caso de haber olvidado su clave.

**Precondiciones:** El usuario debe conocer el correo electrónico vinculado a su cuenta.

**Flujo Principal:**

1. El usuario pulsa en '¿Olvidaste tu contraseña?'.
2. El sistema solicita el correo electrónico.
3. El sistema genera un token temporal de seguridad y envía un enlace por email.
4. El usuario pulsa el enlace del email y es redirigido a una página de cambio de clave.
5. El usuario introduce la nueva contraseña y confirma.
6. El sistema actualiza la contraseña en la base de datos e invalida el token.

**Postcondición:** El usuario ya puede hacer Login con su nueva contraseña.

## CU-07: Gestión de Direcciones de Envío

**Actor:** Comprador / Administrador

**Descripción:** Permite al usuario crear, leer, actualizar y eliminar (CRUD) sus direcciones de envío. El administrador puede gestionar las direcciones de cualquier usuario.

**Precondiciones:** El usuario debe estar autenticado.

**Flujo Principal:**

1. El usuario accede a la sección de "Mis Direcciones".
2. El sistema muestra las direcciones vinculadas a su ID.
3. El usuario selecciona "Crear Dirección" y rellena el formulario.
4. El sistema guarda los datos a través del controlador y servicio correspondientes.
5. El sistema redirige al usuario con un mensaje de éxito.

**Flujo Alternativo:** Si un Administrador edita una dirección, el sistema verifica sus roles y le permite guardar cambios a nombre de otro ID.

**Postcondición:** La dirección queda disponible para ser seleccionada durante el proceso de Checkout.

## CU-08: Gestión del Catálogo y Atributos (Categorías y Tallas)

**Actor:** Administrador

**Descripción:** Permite estructurar la tienda creando categorías y tallas para asignarlas a los productos.

**Precondiciones:** El usuario debe tener rol de Administrador.

**Flujo Principal:**

1. El administrador accede al panel de control.
2. Navega a la sección de Categorías o Tallas.
3. Añade una nueva categoría o talla en el sistema.
4. El sistema actualiza la base de datos y borra la caché para que los clientes vean los cambios inmediatamente.

**Postcondición:** La nueva categoría/talla está disponible para asociarse a productos nuevos o existentes.

## CU-09: Navegación, Filtrado y Caché del Catálogo

**Actor:** Visitante / Comprador

**Descripción:** Permite al usuario visualizar productos en el home, filtrarlos por categoría y ordenarlos por precio o novedad, cargando la información a alta velocidad.

**Precondiciones:** Ninguna.

**Flujo Principal:**

1. El usuario entra a la página principal.
2. Selecciona un filtro (ej. "Vestidos") y un orden ("Precio: Menor a Mayor").
3. El sistema busca en Caché si esa consulta ya existe; si existe, la devuelve instantáneamente.
4. Si no existe, consulta la base de datos, la guarda en Caché y se la muestra al usuario.

**Postcondición:** El usuario visualiza la lista de productos deseada con un tiempo de carga mínimo.

## CU-10: Gestión de Roles y Permisos

**Actor:** Administrador

**Descripción:** Asignación de niveles de acceso a los usuarios registrados.

**Precondiciones:** Ser Administrador del sistema.

**Flujo Principal:**

1. El admin accede a la gestión de usuarios.
2. Selecciona un usuario estándar y le otorga el rol de "Administrador".
3. El sistema guarda la relación en la base de datos.

**Postcondición:** El usuario modificado ahora tiene acceso a rutas protegidas por el panel de administración.

## CU-11: Gestión de Productos (CRUD de Inventario)

**Actor:** Administrador

**Descripción:** Permite al administrador añadir nuevos artículos de ropa, subir sus imágenes, actualizar sus precios/stock y eliminarlos del catálogo.

**Precondiciones:** El usuario debe estar autenticado y tener el rol de Administrador.

**Flujo Principal:**

1. El administrador accede a la sección de productos en el panel de control.
2. Selecciona "Añadir Producto" y rellena el formulario (nombre, precio, categoría, imagen, stock).
3. El sistema valida los datos (a través de `CreateProductRequest`).
4. El sistema guarda la imagen en el servidor, registra el producto en la base de datos y borra la caché de Redis (`RedisService::flushProducts()`).
5. El sistema redirige al listado de productos con un mensaje de éxito.

**Postcondición:** El nuevo producto es visible en la tienda para todos los clientes.

## CU-12: Gestión y Actualización de Pedidos

**Actor:** Administrador

**Descripción:** Permite al personal de la tienda visualizar todos los pedidos realizados por los clientes y actualizar su estado de envío (Ej: "En preparación", "Enviado", "Entregado").

**Precondiciones:** El usuario debe tener rol de Administrador.

**Flujo Principal:**

1. El administrador accede al panel de pedidos (`OrderController`).
2. El sistema muestra una lista con todos los pedidos, filtrables por estado o fecha.
3. El administrador selecciona un pedido específico para ver sus detalles (productos, dirección del cliente).
4. El administrador cambia el estado del pedido a "Enviado".
5. El sistema actualiza el estado en la base de datos.

**Postcondición:** El cliente puede ver el nuevo estado de su pedido en su perfil.

## CU-13: Generación y Envío de Factura Automatizada

**Actor:** Sistema / Comprador

**Descripción:** Generación del recibo de compra a partir de la vista SQL y envío automático por correo electrónico al cliente tras un pago exitoso.

**Precondiciones:** El cliente debe haber completado el pago de un pedido (CU-03 / CU-04).

**Flujo Principal:**

1. La pasarela de pago confirma que la transacción ha sido exitosa.
2. El sistema consulta la vista SQL (`order_invoice_lines`) para recopilar todos los datos cruzados del pedido, cliente y productos.
3. El sistema inyecta estos datos en la clase `OrderConfirmed` (Mailable).
4. El sistema renderiza la vista HTML de la factura y la encola (`Queue`) para su envío en segundo plano.
5. El servidor de correo envía el email al comprador.

**Postcondición:** El comprador recibe un correo electrónico con el desglose exacto de su compra.

## CU-14: Uso del Carrito como Invitado (Guest Cart)

**Actor:** Visitante (Usuario no registrado)

**Descripción:** Permite a un usuario que no ha iniciado sesión añadir productos al carrito temporalmente utilizando sesiones o cookies.

**Precondiciones:** El visitante está navegando por el catálogo.

**Flujo Principal:**

1. El visitante selecciona "Añadir al carrito" en una prenda.
2. El sistema identifica que no hay sesión iniciada e invoca al `GuestCartService`.
3. El artículo se guarda en el almacenamiento temporal (sesión/cookie) del navegador del visitante.
4. El visitante decide finalizar la compra.
5. El sistema le pide que inicie sesión o se registre (CU-01 / CU-05).
6. Tras autenticarse, el sistema fusiona el carrito de invitado con el carrito real de su cuenta en la base de datos.

**Postcondición:** Los artículos seleccionados como invitado no se pierden y pasan a formar parte del pedido oficial.

## CU-15: Visualización del Historial de Compras

**Actor:** Comprador

**Descripción:** Permite a un cliente consultar todos los pedidos que ha realizado en el pasado, ver sus facturas y comprobar el estado actual de los envíos en curso.

**Precondiciones:** El usuario debe estar autenticado.

**Flujo Principal:**

1. El cliente accede a la sección "Mis Pedidos" desde su perfil.
2. El sistema consulta la base de datos buscando las órdenes vinculadas al ID del usuario.
3. El sistema muestra un listado ordenado cronológicamente con el número de pedido, fecha, estado y total.
4. El cliente hace clic en un pedido específico para ver el detalle de las prendas compradas y descargar su factura.

**Postcondición:** El cliente se mantiene informado sobre el estado de sus compras de forma autónoma.