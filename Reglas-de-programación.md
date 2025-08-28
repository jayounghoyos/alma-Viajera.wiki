# reglas esenciales de programación 

## Rutas (URLs)

- Toda ruta está asociada a una View (nada de endpoints sueltos).

- Nombre obligatorio en cada ruta (name="...") y uso de {% url %} / reverse().

## Controladores (Views)

- Usar Class-Based Views por defecto (ListView, DetailView, CreateView, etc.).


## Modelos
- related_name: explícito en todas las relaciones (p. ej. vendor.services).