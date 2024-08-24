# Modelo conceptual consolidado

## UML

![Modelo Conceptual Consolidado - Cultura Gastronómica](https://github.com/user-attachments/assets/a7775939-b890-4ecc-b114-3579cb105b98)

## Catálogo

| **Clase**              | **Descripción**                                                                 |
| ---------------------- | ------------------------------------------------------------------------------- |
| **Product**            | Representa un producto específico, con sus características básicas.             |
| **GastronomicCulture** | Define la cultura asociada a un producto, receta o restaurante.                 |
| **Country**            | Contiene la información del país relacionado con la cultura o el restaurante.   |
| **Recipe**             | Describe una receta en detalle, incluyendo su nombre, preparación y multimedia. |
| **Restaurant**         | Define un restaurante, incluyendo su localización y reconocimientos Michelin.   |

### Clase: Product

| **Atributo**  | **Tipo** | **Descripción**           |
| ------------- | -------- | ------------------------- |
| `name`        | String   | Nombre del producto.      |
| `description` | String   | Descripción del producto. |
| `history`     | String   | Historia del producto.    |
| `category`    | String   | Categoría del producto.   |

### Clase: GastronomicCulture

| **Atributo**  | **Tipo** | **Descripción**            |
| ------------- | -------- | -------------------------- |
| `name`        | String   | Nombre de la cultura.      |
| `description` | String   | Descripción de la cultura. |

### Clase: Country

| **Atributo** | **Tipo** | **Descripción**  |
| ------------ | -------- | ---------------- |
| `name`       | String   | Nombre del país. |

### Clase: Recipe

| **Atributo**         | **Tipo** | **Descripción**                                                   |
| -------------------- | -------- | ----------------------------------------------------------------- |
| `name`               | String   | Nombre de la receta.                                              |
| `description`        | String   | Descripción de la receta.                                         |
| `photo`              | String   | Referencia a la foto de la receta.                                |
| `preparationProcess` | String   | Descripción del proceso de preparación de la receta.              |
| `video`              | String   | Referencia a un video de la preparación de la receta (si aplica). |

### Clase: Restaurant

| **Atributo**    | **Tipo** | **Descripción**                                               |
| --------------- | -------- | ------------------------------------------------------------- |
| `name`          | String   | Nombre del restaurante.                                       |
| `city`          | String   | Ciudad donde está ubicado el restaurante.                     |
| `michelinStars` | int      | Número de estrellas Michelin recibidas.                       |
| `awardDate`     | Date     | Fecha en que se otorgaron las estrellas Michelin (si aplica). |

## Relaciones

| **Relación**                                    | **Descripción**                                                                                                                                                                                           |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Restaurant` `*` —— `1` `Country`               | Un restaurante está ubicado en un país y un país puede tener múltiples restaurantes.                                                                                                                      |
| `Country` `1..*` —— `1..*` `GastronomicCulture` | Un país puede estar asociado a múltiples culturas gastronómicas, por lo menos a una para que esté presente, y una cultura gastronómica puede estar relacionada con múltiples países, como mínimo con uno. |
| `Restaurant` `*` —— `1..*` `GastronomicCulture` | Un restaurante representa una o más culturas gastronómicas, y una cultura gastronómica puede estar presente en múltiples restaurantes o no ser representada por ninguno.                                  |
| `GastronomicCulture` `1` —— `*` `Recipe`        | Una cultura gastronómica puede contar con múltiples recetas, mas cada receta está asociada a exclusivamente única cultura gastronómica.                                                                   |
| `GastronomicCulture` `1..*` —— `*` `Product`    | Una cultura gastronómica puede hacer uso de múltiples productos y a un producto le pueden dar uso múltiples culturas gastronómicas, al menos una para que esté presente.                                  |
