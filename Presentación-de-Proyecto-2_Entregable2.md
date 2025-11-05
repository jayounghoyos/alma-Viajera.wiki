# Alma viajera
![509207995-74f57fca-ef04-4dc4-a535-ac9040763c7a](https://github.com/user-attachments/assets/7335705c-7632-4142-ad21-f9c115ed750a)

## Aspectos de usabilidad
* Se mantiene un estilo de colores bastante balanceado entre el blanco, negro y azul
* Los camps de los formularios mantienen verfificaciones robustas para que el usuario los llene correctamente
* Todos los botones y páginas mantienen facilidad de acceso
* No es perfecto pero la página mantiene una excelente visualización desde el celular y la UI de la selección de mapas cambia dependiendo de si es en pc o movil
 
<img width="450" height="883" alt="image" src="https://github.com/user-attachments/assets/e5797833-7446-4d63-bc91-66cca4712bc6" />
<img width="450" height="883" alt="image" src="https://github.com/user-attachments/assets/8b14d07d-ede9-4987-9b8f-bff8322b6ce3" />

## Se implentó el feedback que nos dió el profe frente a los colores del logo (ya mantiene un azul más acorde a la web)

## Diagrama de clases
<img width="1920" height="940" alt="clases" src="https://github.com/user-attachments/assets/713fef8c-d3f6-4939-a486-8485c2cbb2c0" />

## Diagrama de Arquitectura
Ahora actualizado para que se vea la conexión a las APIs aliadas y al bucket para las imágenes (si la imagen no se ve tan bien, puede hacer click derecho "abrir imagen en nueva pestaña" para que se vea mejor el diagrama)
<img width="4903" height="900" alt="Mermaid Chart - Create complex, visual diagrams with text -2025-11-05-034401" src="https://github.com/user-attachments/assets/7e9199af-3209-4289-8280-0718942809f5" />

## sistema LANG
Tenemos inglés y español manteniendo el sistema de traducciones sin quemar texto directemente.
<img width="1300" height="567" alt="image" src="https://github.com/user-attachments/assets/3981566a-6c7b-41d1-b8af-fd056461f766" />
<img width="1300" height="567" alt="image" src="https://github.com/user-attachments/assets/c6c5c532-b79e-413d-8763-b2bf95d93188" />

## Pruebas unitarias
Las pruebas unitarias incluidas cubren dos pilares del funcionamiento de Alma Viajera:
* **Calificaciones de productos (apps/catalog/tests.py)**
    Se validan los métodos del modelo Item que calculan el promedio de calificaciones y la distribución de estrellas. Las pruebas crean categorías, vendedores
    y usuarios de ejemplo, registran diferentes combinaciones de calificaciones y comprueban los resultados esperados cuando no hay reseñas, cuando solo
    existe una y cuando existen varias (incluyendo promedios con medias estrellas). Así garantizamos que la información mostrada al usuario ,promedios y
    visualización de estrellas, sea coherente con los datos almacenados.
* **Cálculo del carrito de compras (apps/cart/tests.py)**
    Se comprueban los métodos Carrito.calcular_total() y la propiedad CarritoItem.subtotal. Las pruebas levantan un carrito con distintos escenarios (vacío,
    un solo ítem, múltiples ítems, cantidades mayores a uno) y verifican que el total y los subtotales se actualicen correctamente tanto en memoria como en la
    base de datos. Esto asegura que el resumen de compra, el precio final y los subtotales que ve el cliente reflejen con precisión los servicios agregados.

### Comando para testear 
```bash
python3 manage.py test apps.catalog.tests apps.cart.tests
```
<img width="621" height="127" alt="image" src="https://github.com/user-attachments/assets/64ad877c-949e-427b-9937-8c88a1a5ab31" />

## Exponer nuestro servicio a otro equipo
Nuestro servicio aliado vive en la app de catálogo, específicamente en la vista items_list_api (apps/catalog/views.py). Esa función toma los items de la base de datos, permite filtros opcionales (categoría, país, disponibilidad, búsqueda, orden) y responde en JSON.
En apps/catalog/urls.py se registran las rutas, así que el equipo que consume puede llamar directamente a nuestra app

```bash
  - https://alma-viajera-190826772076.us-central1.run.app/es/catalog/api/items/
    → lista completa de productos.
  - https://alma-viajera-190826772076.us-central1.run.app/es/catalog/api/items/?categoria=tour&ubicacion=Colombia
    → mismos datos filtrados por categoría y país.
  - https://alma-viajera-190826772076.us-central1.run.app/es/catalog/api/item/42/
    → detalle JSON del item con ID 42.
```

Equipo que consumió nuestra API

<img width="870" height="523" alt="image" src="https://github.com/user-attachments/assets/c6affe90-5b6b-4823-bbff-ab54df412aee" />

## API que debemos consumir
Para consumir la API del equipo aliado usamos la vista allied_products_view (apps/catalog/views.py). Esa vista hace un requests.get al servicio externo, valida la respuesta y renderiza sus productos en nuestra página.

La API aliada está en:
```bash
http://136.112.74.116/producto/api/productos/
```
Ahí obtenemos el JSON con todos los productos, y luego los mostramos en nuestra ruta interna:
<img width="1171" height="447" alt="image" src="https://github.com/user-attachments/assets/3d143386-3369-4470-b10e-b9e840c5edf1" />

```bash
https://alma-viajera-190826772076.us-central1.run.app/productos-aliados/
```
<img width="1101" height="441" alt="image" src="https://github.com/user-attachments/assets/736b3a65-9750-482b-ac25-68f3c9bda4a1" />

## API externa generadora de nuestros QR
La app core consume la API pública de códigos QR para mostrar o exportar el código de cada reserva. En apps/core/views.py, la función build_qr_context() arma la URL:
https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=
Ese endpoint genera la imagen del QR que se muestra en qr_reservation y que exportamos a PDF.Solo enviamos el payload (carrito o reserva) como parámetro data, la API devuelve la imagen y nosotros la incrustamos en la vista

<img width="678" height="522" alt="image" src="https://github.com/user-attachments/assets/2846c072-e2fe-4f7c-bf10-74bc953ce98f" />

## Inversión de dependencias
* La inversión de dependencias está en el módulo apps/core/services/exporters.py. Allí definimos una interfaz abstracta QRExporter con el método export(). Luego implementamos varias clases concretas (PDFExporter, HTMLExporter, QRViewExporter) que generan la salida de la reserva de distintas maneras (PDF, HTML listo para imprimi).

* La vista export_qr (apps/core/views.py) depende de la interfaz, no de una clase específica: recibe cualquier objeto que cumpla QRExporter (por defecto usa PDFExporter). Gracias a eso podemos cambiar o inyectar otro exportador sin tocar la lógica de la vista, cumpliendo el principio de inversión de dependencias.

<img width="479" height="126" alt="image" src="https://github.com/user-attachments/assets/96f20885-7179-48cf-a04b-2378cfcff4d2" />
