# Respuestas – GET, PUT y POST

## ¿Qué significa `@GeneratedValue(strategy = GenerationType.IDENTITY)`?

`@GeneratedValue` indica que el valor del `id` no lo asigna la aplicación, sino que se genera automáticamente al guardar el registro.

`strategy = GenerationType.IDENTITY` dice cómo se genera: se delega a la base de datos, que usa una columna autoincrementable (en PostgreSQL, una columna `identity`/`serial`). Por eso en el `POST` no se manda `id`: PostgreSQL asigna 1, 2, 3… y Hibernate lee el valor generado después del `INSERT`.

Otras estrategias posibles son `SEQUENCE` (usa una secuencia de la base de datos), `TABLE` (usa una tabla auxiliar), `UUID` (genera un identificador único) y `AUTO` (deja que el proveedor JPA elija).

## Métodos HTTP implementados

| Método | Ruta | Acción |
| --- | --- | --- |
| `GET` | `/productos` | Lista todos los productos |
| `POST` | `/producto` | Crea un producto |
| `GET` | `/producto/{id}` | Consulta un producto por id |
| `PUT` | `/producto/{id}` | Actualiza un producto (reemplaza todos sus campos) |
| `DELETE` | `/producto/{id}` | Elimina un producto |

En el `PUT`, `producto.setId(id)` asigna el id de la URL al objeto recibido; así `save()` actualiza el registro existente en lugar de crear uno nuevo.
