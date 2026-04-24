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


## CU-04: Seguimiento y Envío????
**Actor:**
