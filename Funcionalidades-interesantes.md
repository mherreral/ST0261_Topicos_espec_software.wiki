### Buscar por tipo o marca
En la página se puede buscar por tipo de licor o marca del mismo, así como ordenar por precio en orden ascendente y descendente. también filtrar por el tipo de licor explícito. La página también responde a diferentes combinaciones de filtros.

Está implementada en los siguientes archivos:

* app/Http/Controllers/User/LiquorController.php cuya implementación inicia en la línea **39** con la función `search`
* resources/views/user/liquor/index.blade.php cuya implementación inicia en la línea **6** con el formulario que redirige a `user.liquor.search`