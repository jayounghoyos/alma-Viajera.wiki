# Usuario
Attributes
* id
* nombre
* email
* contraseña
* telefono
* ubicación

Methods
* registrarse()
* iniciarSesion()
* cerrarSesion()
* editarPerfil()

# Usuario final (hereda de usuario)
Attributes
* direccion
* historial

Methods
* agregarAlCarrito(item)
* realizarReserva(reserva)
* verHistorial()

# Usuario vendedor
Attributes
* itemsPublicados (lista de Items)
* descripción

Methods
* registrarse()
* iniciarSesion()
* publicarItem(item)
* editarItem(item)
* eliminarItem(item)
* gestionarReservas()

# Carrito
Attributes
* id
* usuarioFinal
* items (lista de Items + cantidad)
* total

Methods
* agregarItem(item, cantidad)
* eliminarItem(item)
* calcularTotal()
* vaciarCarrito()
* confirmarCompra()

# Item (lugar, tour, souvenir, comida, actividad)
Attribute
* id
* nombre
* descripcion
* precio
* categoria (FK → Categoría)
* ubicacion
* imagenes
* disponibilidad (para tours/actividades)
* stock (para souvenirs)
* reviews

Methods
* actualizarInfo()
* cambiarPrecio(nuevoPrecio)
* verReviews()
* esDisponible(fecha)

# Categoría
Attribute
* id
* nombre (Lugar, Tour, Comida, Souvenir, Actividad)
* descripcion

Methods
* listarItems()

# Factura
Attribute
* id
* usuarioFinal
* fechaEmision
* reserva (FK → Reserva)
* montoTotal
* detalles (lista de items)

Methods
* generarPDF()
* enviarPorEmail()

# Review
Attribute
* id
* usuarioFinal
* item
* puntuacion (1–5)
* comentario
* fecha

Methods
* editarReview()
* eliminarReview()

# Reserva
Attribute
* id
* usuarioFinal
* item
* fechaReserva
* cantidad
* estado (pendiente, confirmada, cancelada)
* pago

Methods
* confirmar()
* cancelar()
* asociarPago(pago)

# Pago
Attribute
* id
* monto
* metodo (tarjeta, PayPal, etc.)
* fechaPago
* estado (pendiente, completado, fallido)
* transaccionId

Methods
* procesarPago()
* reembolsar()

# Ubicación
Attribute
* id
* direccion
* ciudad
* pais
* latitud
* longitud

Methods
* mostrarMapa()
* calcularDistancia(otraUbicacion)