### Buscar por tipo o marca
En la página se puede buscar por tipo de licor o marca del mismo.

Está implementada en los siguientes archivos:

* app/Http/Controllers/User/LiquorController.php cuya implementación principal se encuentra en la línea **48** integrada a la función `search`
* resources/views/user/liquor/index.blade.php cuya implementación principal se encuentra en las líneas **9-14** integrada con el formulario que redirige a `user.liquor.search`

### Filtrar por tipo de licor
En la página se puede filtrar resultados por tipo de licor.

Está implementada en los siguientes archivos:

* app/Http/Controllers/User/LiquorController.php cuya implementación principal se encuentra en la línea **50** integrada a la función `search`
* resources/views/user/liquor/index.blade.php cuya implementación principal se encuentra en las líneas **19-23** integrada con el formulario que redirige a `user.liquor.search`

### Ordenar por precio (asc o desc)
En la página se pueden ordenar los resultados por precio de forma ascendente o descendente.

Está implementada en los siguientes archivos:

* app/Http/Controllers/User/LiquorController.php cuya implementación se encuentra en las líneas **48, 50, 52** integrada a la función `search`
* resources/views/user/liquor/index.blade.php cuya implementación principal se encuentra en las líneas **15-18** integrada con el formulario que redirige a `user.liquor.search`