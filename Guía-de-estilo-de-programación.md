# Convenciones de nombres (aplica en todo el repo)

- Clases: PascalCase (ej. BookingCreateView, ExternalPaymentOrder).

- Funciones, métodos y variables: snake_case (ej. create_reservation, total_price).

- Constantes: UPPER_SNAKE_CASE (ej. DEFAULT_PAGE_SIZE).

- Archivos y módulos: snake_case (ej. services.py, booking_rules.py).

- Ramas Git: main

## Rutas
Intentar que la mayoria de rutas esten asociadas a una View (a menos que la situación requiera otra cosa).

Nombrar todas las rutas con name= y usar reverse() / {% url %} .

Agrupar rutas por app en apps/<app>/urls.py y registrarlas en config/urls.py.

## Vistas (Controllers)

- Usar Class-Based Views por defecto (ListView, DetailView, CreateView, etc.).