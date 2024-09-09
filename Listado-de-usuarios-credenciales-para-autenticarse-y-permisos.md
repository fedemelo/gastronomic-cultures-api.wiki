# Listado de usuarios, credenciales para autenticarse y permisos

## Listado de usuarios

| ID  | Username       | Password           | Permissions                             |
| --- | -------------- | ------------------ | --------------------------------------- |
| 1   | admin          | admin_password     | admin  |
| 2   | reader         | reader_password    | read_all |
| 3   | recipe_reader  | specific_reader_password | read_recipe |
| 4   | writer         | writer_password    | write |
| 5   | deleter        | deleter_password   | delete |

## Roles y Permisos

- **`admin`**:  
  El usuario con este rol tiene todos los permisos disponibles en el sistema. Puede leer, crear, actualizar, eliminar cualquier recurso, y administrar configuraciones del sistema.

- **`read_all`**:  
  Permite al usuario leer todos los recursos disponibles en el sistema. Los usuarios con este permiso tienen acceso de solo lectura a cualquier información sin poder realizar modificaciones.

- **`read_recipe`**:  
  Este permiso específico concede acceso de lectura únicamente al recurso de recetas. Los usuarios con este permiso pueden visualizar recetas, pero no tienen acceso a otros recursos del sistema.

- **`write`**:  
  Otorga al usuario la capacidad de crear nuevos recursos y actualizar los existentes. Sin embargo, no puede eliminar recursos ni acceder a otros recursos que no estén relacionados con la escritura.

- **`delete`**:  
  Permite al usuario eliminar recursos. Los usuarios con este permiso pueden borrar datos, pero no tienen acceso para leer, crear o actualizar otros recursos.