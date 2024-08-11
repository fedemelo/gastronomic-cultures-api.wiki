# Modelos conceptuales individuales

En esta entrada de la wiki se presentan los modelos conceptuales individuales de cada uno de los integrantes del equipo Don't worry, be API.

- [Modelos conceptuales individuales](#modelos-conceptuales-individuales)
  - [Modelo conceptual individual - David Burgos](#modelo-conceptual-individual---david-burgos)
  - [Modelo conceptual individual - Nicolás Carvajal](#modelo-conceptual-individual---nicolás-carvajal)
  - [Modelo conceptual individual - Paula Daza](#modelo-conceptual-individual---paula-daza)
  - [Modelo conceptual individual - Federico Melo](#modelo-conceptual-individual---federico-melo)

## Modelo conceptual individual - David Burgos

Screenshot del modelo conceptual individual:


## Modelo conceptual individual - Nicolás Carvajal

Screenshot del modelo conceptual individual:


## Modelo conceptual individual - Paula Daza

Screenshot del modelo conceptual individual:



## Modelo conceptual individual - Federico Melo

Screenshot del modelo conceptual individual:

![Modelo Conceptual Individual - Cultura Gastronómica](https://github.com/user-attachments/assets/69f47a87-90dd-43d2-9677-8d570f0d1ba1)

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