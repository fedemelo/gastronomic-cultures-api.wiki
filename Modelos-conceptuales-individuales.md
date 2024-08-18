# Modelos conceptuales individuales

En esta entrada de la wiki se presentan los modelos conceptuales individuales de cada uno de los integrantes del equipo Don't worry, be API.

- [Modelos conceptuales individuales](#modelos-conceptuales-individuales)
  - [Modelo conceptual individual - David Burgos](#modelo-conceptual-individual---david-burgos)
  - [Modelo conceptual individual - Nicolás Carvajal](#modelo-conceptual-individual---nicolás-carvajal)
  - [Modelo conceptual individual - Paula Daza](#modelo-conceptual-individual---paula-daza)
  - [Modelo conceptual individual - Federico Melo](#modelo-conceptual-individual---federico-melo)

## Modelo conceptual individual - David Burgos

Screenshot del modelo conceptual individual:

![APIs DBM 3 drawio](https://github.com/user-attachments/assets/ecab8541-3369-4adb-b264-39c252a91985)

## Entidades, Atributos y Relaciones

### Cultura gastronómica 
Clase que representa la cultura gastronómica
- Nombre(String): Nombre de la cultura gastronómica 
- Descripción(String): Descripción de la cultura gastronómica 

Relaciones:

- Restaurante: Una cultura gastronómica esta asociada con varios restaurantes
- Receta: Una cultura gastronómica esta asociada con varias recetas
- Producto: Una cultura gastronómica esta asociada con varios productos
- País: Una cultura gastronómica esta asociada con uno o mas países

### Restaurante
Clase que representa un restaurante
- Nombre(String): Nombre del restaurante
- Ciudad(String): Ciudad donde se encuentra el restaurante
- Estrellas(Integer): Número de estrellas Michelin del restaurante
- Consecución(Date): Fecha de consecución de las estrellas Michelin

Relaciones:

- Cultura gastronómica: Un restaurante esta asociado con una o varias culturas gastronómicas
- País: Un restaurante esta asociado con un país

### Receta
Clase que representa una receta culinaria
- Nombre(String): Nombre de la receta
- Descripción(String): Descripción de la receta
- Foto(String): URL de la foto de la receta
- Preparación(String): Descripción de la preparación de la receta
- Video(String): URL del video de la receta

Relaciones:

- Cultura gastronómica: Una receta esta asociada con una cultura gastronómica

### Producto
Clase que representa un producto
- Nombre(String): Nombre del producto
- Descripción(String): Descripción del producto
- Historia(String): Historia del producto
- Categoría(String): Categoría del producto

Relaciones:

- Cultura gastronómica: Un producto esta asociado con una o mas culturas gastronómicas

### País
Clase que representa un país
- Nombre(String): Nombre del país

Relaciones:

- Cultura gastronómica: Un país esta asociado con varias culturas gastronómicas
- Restaurante: Un país esta asociado con varios restaurantes




## Modelo conceptual individual - Nicolás Carvajal

Screenshot del modelo conceptual individual:

![Diagrama Mermaid](https://github.com/user-attachments/assets/ea9b7319-914c-4fc2-ba02-5ed6fae4557b)

### Catálogo

| **Clase**     | **Descripción**                                                                 |
|---------------|---------------------------------------------------------------------------------|
| **Product**   | Representa un producto específico, con sus características básicas.             |
| **Culture**   | Define la cultura asociada a un producto, receta o restaurante.                 |
| **Country**   | Contiene la información del país relacionado con la cultura o el restaurante.   |
| **Recipe**    | Describe una receta en detalle, incluyendo su nombre, preparación y multimedia. |
| **Restaurant**| Define un restaurante, incluyendo su localización y reconocimientos Michelin.   |

#### Clase: Product

| **Atributo**      | **Tipo** | **Descripción**                                               |
|-------------------|----------|---------------------------------------------------------------|
| `name`            | String   | Nombre del producto.                                          |
| `description`     | String   | Descripción del producto.                                     |
| `history`         | String   | Historia del producto.                                        |
| `category`        | String   | Categoría del producto.                                       |

#### Clase: Culture

| **Atributo**      | **Tipo** | **Descripción**                                               |
|-------------------|----------|---------------------------------------------------------------|
| `name`            | String   | Nombre de la cultura.                                         |
| `description`     | String   | Descripción de la cultura.                                    |

#### Clase: Country

| **Atributo**      | **Tipo** | **Descripción**                                               |
|-------------------|----------|---------------------------------------------------------------|
| `name`            | String   | Nombre del país.                                              |

#### Clase: Recipe

| **Atributo**          | **Tipo** | **Descripción**                                                     |
|-----------------------|----------|---------------------------------------------------------------------|
| `name`                | String   | Nombre de la receta.                                                |
| `description`         | String   | Descripción de la receta.                                           |
| `photo`               | String   | Referencia a la foto de la receta.                                  |
| `preparationProcess`  | String   | Descripción del proceso de preparación de la receta.                |
| `video`               | String   | Referencia a un video de la preparación de la receta (si aplica).   |

#### Clase: Restaurant

| **Atributo**      | **Tipo** | **Descripción**                                               |
|-------------------|----------|---------------------------------------------------------------|
| `name`            | String   | Nombre del restaurante.                                       |
| `city`            | String   | Ciudad donde está ubicado el restaurante.                     |
| `michelinStars`   | int      | Número de estrellas Michelin recibidas.                       |
| `awardDate`       | Date     | Fecha en que se otorgaron las estrellas Michelin (si aplica). |

### Relaciones

| **Relación**                  | **Descripción**                                                               |
|-------------------------------|-------------------------------------------------------------------------------|
| `Product 1..* Culture`        | Un producto puede estar asociado con múltiples culturas, y una cultura puede tener múltiples productos. |
| `Culture 1..* Country`        | Una cultura puede estar asociada con múltiples países, y un país puede tener múltiples culturas.          |
| `Recipe *..1 Culture`         | Una receta está asociada a una cultura, y una cultura puede tener múltiples recetas.                      |
| `Culture 1..* Restaurant`     | Una cultura puede estar asociada con múltiples restaurantes, y un restaurante puede estar relacionado con una cultura. |
| `Restaurant *..1 Country`     | Un restaurante está ubicado en un país, y un país puede tener múltiples restaurantes.                     |

## Modelo conceptual individual - Paula Daza

Screenshot del modelo conceptual individual:

![UML_Cultura_Individual](https://github.com/user-attachments/assets/a1c1f94a-a3bd-4a55-a4c9-d1738aae2f5a)

## Entidades, Atributos y Relaciones

### 1. **Entidad: `Cultura`**
   - **Atributos:**
     - `nombre`: *String* - Representa el nombre de la cultura gastronómica.
     - `descripcion`: *String* - Describe en detalle las características y peculiaridades de la cultura gastronómica.
   - **Relaciones:**
     - `1..*:*` con **Producto**: Una cultura gastronómica puede tener múltiples productos asociados.
     - `1:*` con **Receta**: Una cultura gastronómica puede tener múltiples recetas asociadas.
     - `1..*:*` con **Restaurante**: Una cultura gastronómica puede estar asociada con múltiples restaurantes y un restaurante puede tener una o varias culturas gastronómicas.
     - `N:M` con **País**: Una cultura gastronómica puede involucrar a múltiples países, y un país puede pertenecer a múltiples culturas gastronómicas.

### 2. **Entidad: `Producto`**
   - **Atributos:**
     - `nombre`: *String* - Nombre del producto característico de una cultura gastronómica.
     - `descripcion`: *String* - Descripción del producto, incluyendo sus usos y relevancia en la cultura.
     - `historia`: *String* - Información histórica sobre el origen y evolución del producto.
     - `categoria`: *String* - Categoría a la que pertenece el producto (ej. condimentos, ingredientes).
   - **Relaciones:**
     - `*:1..*` con **Cultura**: Un producto pertenece a una o varias culturas gastronómicas.

### 3. **Entidad: `Receta`**
   - **Atributos:**
     - `nombre`: *String* - Nombre de la receta.
     - `descripcion`: *String* - Descripción general de la receta.
     - `foto`: *String* - URL o ruta a la imagen del plato.
     - `proceso`: *String* - Instrucciones básicas para la preparación de la receta.
     - `video`: *String* - URL a un video opcional que muestra la preparación.
   - **Relaciones:**
     - `* : 1` con **Cultura**: Una receta pertenece a una única cultura gastronómica.

### 4. **Entidad: `Restaurante`**
   - **Atributos:**
     - `nombre`: *String* - Nombre del restaurante.
     - `ciudad`: *String* - Ciudad donde se encuentra el restaurante.
     - `pais`: *String* - País donde se ubica el restaurante.
     - `estrellas`: *Integer* - Número de estrellas Michelin que posee el restaurante (si aplica).
     - `fecha_consecucion`: *Date* - Fecha en la que el restaurante obtuvo las estrellas Michelin.
   - **Relaciones:**
     - `* : 1..*` con **Cultura**: Un restaurante puede estar relacionado con una o varias culturas gastronómicas.
     - `*:1` con **País**: Un restaurante se encuentra en un país específico, y un país puede tener múltiples restaurantes.

### 5. **Entidad: `País`**
   - **Atributos:**
     - `nombre`: *String* - Nombre del país.
   - **Relaciones:**
     - `N:M` con **Cultura**: Un país puede tener múltiples culturas gastronómicas y viceversa.
     - `1:*` con **Restaurante**: Un país puede albergar múltiples restaurantes.


## Modelo conceptual individual - Federico Melo

Screenshot del modelo conceptual individual:

![Modelo Conceptual Individual - Cultura Gastronómica](https://github.com/user-attachments/assets/64d09ec6-0d2b-406a-b406-6e1fb865062f)

### **`Country`**:
Clase que representa un país.
- **`name: string`**: Cadena de caracteres con el nombre del país. E.g., "Francia".

### **`Restaurant`**:
Clase que representa un restaurante especializado en un tipo de cocina.
- **`name: string`**: Cadena de caracteres con el nombre del restaurante. E.g., "El Celler de Can Roca".
- **`city: string`**: Cadena de caracteres con el nombre de la ciudad en la que se encuentra el restaurante. E.g., "Barcelona".
- **`michelinStars: number`**: Número entero que indica la cantidad de estrellas Michelin que tiene el restaurante. `0` si no tiene.
- **`starDate: Date`**: Fecha en la que el restaurante recibió las estrellas Michelin.

### **`GastronomicCulture`**:
Clase que representa una cultura gastronómica.
- **`name: string`**: Cadena de caracteres con el nombre de la cultura gastronómica. E.g., "Cultura Gastronómica Francesa".
- **`description: string`**: Cadena de caracteres que proporciona una descripción detallada de la cultura gastronómica.

### **`Product`**:
Clase que representa un producto característico de una cultura gastronómica.
- **`name: string`**: Cadena de caracteres con el nombre del producto. E.g., "Wasabi".
- **`description: string`**: Cadena de caracteres que proporciona una descripción detallada del producto.
- **`history: string`**: Cadena de caracteres que describe la historia y el origen del producto.
- **`category: string`**: Cadena de caracteres que indica la categoría del producto. E.g., "Condimento".

### **`Recipe`**:
Clase que representa una receta culinaria perteneciente a una cultura gastronómica específica.
- **`name: string`**: Cadena de caracteres con el nombre de la receta.
- **`description: string`**: Cadena de caracteres que proporciona una descripción detallada de la receta.
- **`platePicture: string`**: Cadena de caracteres que contiene la URL o la ruta de la imagen del plato.
- **`preparationProcess: string`**: Cadena de caracteres que describe el proceso básico de preparación de la receta.
- **`preparationVideo?: string`**: Cadena de caracteres opcional que contiene la URL o la ruta de un video que muestra la preparación del plato.

### **Relaciones**:

- **Relación de uno a muchos entre `Country` y `Restaurant`**: En un país pueden haber muchos restaurantes, pero cada restaurante está ubicado en un solo país.
- **Relación de muchos (al menos uno) a muchos entre `Country` y `GastronomicCulture`**: Una cultura gastronómica, como la Mediterránea, puede involucrar múltiples países y debe involucrar al menos uno. Un país puede estar asociado con una o varias culturas gastronómicas. 
- **Relación de uno a muchos entre `GastronomicCulture` y `Product`**: Una cultura gastronómica puede tener muchos productos característicos. Por ejemplo, la cultura gastronómica japonesa puede tener productos como el wasabi, el miso, entre otros. Cada producto está asociado con exactamente una cultura gastronómica.
- **Relación de uno a muchos entre `GastronomicCulture` y `Recipe`**: Una cultura gastronómica puede tener muchas recetas representativas. Por ejemplo, la cultura italiana puede incluir recetas como la pasta carbonara, la pizza napolitana, etc. Cada receta representa exactamente una cultura gastronómica.
- **Relación de muchos a muchos entre `GastronomicCulture` y `Restaurant`**: Un restaurante puede especializarse en una o varias culturas gastronómicas, y una cultura gastronómica puede estar representada por múltiples restaurantes en diferentes lugares del mundo.


Detalles:
- Se presume que cada producto está asociado con exactamente una cultura gastronómica, aunque no se menciona explícitamente en el enunciado.