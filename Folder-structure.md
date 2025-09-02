# Link
https://tree.nathanfriend.com/

# Raw
```
Alma Viajera
  apps
    __init__.py
    core (landing page, about)
      models.py 
    user (login, sign-up)
      models.py (Usuario, UsuarioFinal, UsuarioVendedor)
    catalog
      models.py (Item, Categoría)
    cart
      models.py (Carrito, CarritoItem)
    order
      models.py (Reserva, Factura)
    payment
      models.py (Pago)
    review
      models.py (Review)
  config (inner project package)
    __init__.py
    asgi.py
    settings.py
    urls.py
    wsgy.py
  static
  templates
  manage.py
  db.sqlite3
```

# Result
```
.
└── Alma Viajera
    ├── apps
    │   ├── __init__.py
    │   ├── core (landing page, about)
    │   │   └── models.py 
    │   ├── user (login, sign-up)
    │   │   └── models.py (Usuario, UsuarioFinal, UsuarioVendedor)
    │   ├── catalog
    │   │   └── models.py (Item, Categoría)
    │   ├── cart
    │   │   └── models.py (Carrito)
    │   ├── order
    │   │   └── models.py (Reserva, Factura)
    │   ├── payment
    │   │   └── models.py (Pago)
    │   └── review
    │       └── models.py (Review)
    ├── config (inner project package)
    │   ├── __init__.py
    │   ├── asgi.py
    │   ├── settings.py
    │   ├── urls.py
    │   └── wsgy.py
    ├── static
    ├── templates
    ├── manage.py
    └── db.sqlite3
```
