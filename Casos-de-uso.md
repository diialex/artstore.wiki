## CU-01: Registro de usuario
**Actor:** Usuario
* **Descripción:** Permite a todos los usuarios crear su cuenta, leer los datos de ella, actualizarla y eliminarla.
* **Precondiciones:** Ninguna.
* **Flujo Principal:** 
> 1. El usuario pulsa en ‘Registrarse’.
> 2. El sistema muestra un formulario con los datos que se requiere para crear una cuenta.
> 3. El usuario rellena todos los campos obligatorios y pulsa en enviar.
> 4. El sistema guarda la información del usuario en la base de datos y le proporciona los permisos adecuados.
* **Postcondición:** El usuario ya puede acceder a las funciones de comprador.

## CU-02: Gestión de Carrito de Compras
**Actor:** Comprador
* **Descripción:** El usuario selecciona productos para una futura compra.
* **Precondiciones:** El usuario está navegando por el catálogo de productos.
* **Flujo Principal:**
> 1. El comprador selecciona "Añadir al carrito" en un producto específico.
> 2. El sistema, si el producto es una prenda, pide la talla de esta, si no, lo añade directamente al carrito.
> 3. El sistema crea un CartItem vinculado al producto y actualiza el precio total del carrito.
> 4. El comprador puede actualizarla cantidad de cada producto o eliminarlos según lo desee.
* **Postcondición:** El carrito contiene la lista de productos actualizada para el checkout.

## CU-03: Realización de Pedido
**Actor:** Comprador
* **Descripción:** Proceso de formalización de la compra y pago.
* **Precondiciones:** El comprador tiene al menos un artículo en el Cart y ha iniciado sesión.
* **Flujo Principal:**
> 1. El comprador solicita "Finalizar Compra".
> 2. El sistema transforma los CartItems en OrderItems.
> 3. Se genera un objeto Order con estado "Pendiente".
> 4. El sistema solicita la shippingAddress y el método de pago.
> 5. Se invoca processPayment() de la clase Payment.
> 6. Si el pago es exitoso, el sistema cambia el estado de la Order a "Pagado" y descuenta el stock en Product.
* **Flujo Alternativo:** Si el pago es rechazado, se notifica al usuario y el pedido permanece en estado "Cancelado" o "Pendiente de pago".


## CU-04: Pago de Producto
**Actor:** Comprador / Pasarela de Pago
* **Descripción:** Permite al usuario realizar el desembolso económico para completar su pedido.
* **Precondiciones:** El usuario tiene una `Order` con estado "Pendiente" y ha introducido sus datos de envío.
* **Flujo Principal:** > 1. El sistema muestra el resumen total a pagar y solicita los datos de la tarjeta o método de pago.
> 1.  El comprador introduce los datos y pulsa "Confirmar Pago".
> 2.  El sistema conecta con el proveedor de pagos (Stripe/PayPal) mediante `processPayment()`.
> 3.  El sistema recibe la confirmación de la transacción.
> 4.  El sistema genera un recibo digital y actualiza la orden a estado "Pagado".
-   **Postcondición:** El pedido queda registrado para su preparación y envío.

## CU-05: Inicio de Sesión (Login)
**Actor:** Usuario
* **Descripción:** Permite a un usuario registrado acceder a su perfil y funciones privadas.
* **Precondiciones:** El usuario debe tener una cuenta creada previamente.
* **Flujo Principal:** > 1. El usuario pulsa en 'Iniciar Sesión'.
> 1.  El sistema solicita el correo electrónico y la contraseña.
> 2.  El usuario introduce sus credenciales y envía el formulario.
> 3.  El sistema valida los datos contra la base de datos.
> 4.  El sistema inicia la sesión y redirige al usuario a la página de inicio o a su perfil.

-   **Flujo Alternativo:** Si las credenciales son incorrectas, el sistema muestra un mensaje de error y permite reintentar o recuperar contraseña.
-   **Postcondición:** El usuario tiene acceso a su carrito personal y gestión de pedidos.


## CU-06: Recuperación de Contraseña
**Actor:** Usuario
* **Descripción:** Permite al usuario volver a acceder a su cuenta en caso de haber olvidado su clave.
* **Precondiciones:** El usuario debe conocer el correo electrónico vinculado a su cuenta.
* **Flujo Principal:** 
> 1. El usuario pulsa en '¿Olvidaste tu contraseña?'.
> 2.  El sistema solicita el correo electrónico.
> 3.  El sistema genera un token temporal de seguridad y envía un enlace por email.
> 4.  El usuario pulsa el enlace del email y es redirigido a una página de cambio de clave.
> 5.  El usuario introduce la nueva contraseña y confirma.
> 6.  El sistema actualiza la contraseña en la base de datos e invalida el token.

-   **Postcondición:** El usuario ya puede hacer Login con su nueva contraseña.