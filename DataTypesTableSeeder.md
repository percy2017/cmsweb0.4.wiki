Este seeder nos permite crear el bread desde el cГіdigo. 

# Estructura DataType

## Comando  para crear un Seeder en Modulo.

```bash
вћњ  cmsweb4 git:(master) вњ— php artisan module:make-seed DataTypesTable Webstreaming
```

## Bread в†’ tabla : hs_chats

```php
class DataTypesTableSeeder extends Seeder
{
  
    public function run()
    {
        $dataType = $this->dataType('slug', 'hs_chats');/** el slug debe ser igual al nombre de la tabla*/
        if (!$dataType->exists) {
            $dataType->fill([
                'name'                  => 'hs_chats',   /** Nombre de la tabla*/
	              'display_name_singular' => 'Chat',       /** Nombre Singular*/
                'display_name_plural'   => 'Chats',      /** Nombre Plural*/
                'icon'                  => 'fa fa-weixin',   /** Icon para bread*/
                'model_name'            => 'Modules\\Webstreaming\\Entities\\Chat',  /** Direccion donde se encuentra su Modelo*/
                'policy_name'           => null,
                'controller'            => 'Modules\\Webstreaming\\Http\\Controllers\\ChatsController',/** Direccion donde se encuentra su Controlador*/
                'generate_permissions'  => 1, /** default 1*/
                'description'           => null,
                'server_side'           => 1,
                'details'               => [  /** los datos como se muestra en el browser o Tabla O grid etc.*/
                    'order_column'         => 'id', /** ordenar la columna por id*/
                    'order_display_column' => 'id',
                    'order_direction'      => 'asc',
                    'default_search_key'   => 'id',
                    'scope'                => null
                ]
            ])->save();
     }
}*/
```

## Este es el resultado una vez procesado el seeder.

 

![DataTypesTableSeeder/DeepinScreenshot_Seleccionar_rea_20200505150642.png](DataTypesTableSeeder/DeepinScreenshot_Seleccionar_rea_20200505150642.png)