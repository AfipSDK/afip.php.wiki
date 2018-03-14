Lo primero es incluir el SDK en tu aplicación
````php
include 'Afip.php';
````

Luego creamos una instancia de la clase Afip pasandole un Array como parámetro. Opciones disponibles: 

| Parametro     | Descripcion   |
| ------------- | ------------- | 
| CUIT          | `(int)` El CUIT a usar en los Web Services |
| production    | `(bool)` `(default FALSE)` (Opcional) TRUE para usar los Web Services en modo producción |
| cert          | `(string)` `(default 'cert')` (Opcional) ruta donde se encuentra el certificado, desde Afip_res/ |
| key           | `(string)` `(default 'key')` (Opcional) ruta donde se encuentra el certificado, desde Afip_res/ |
| passphrase    | `(string)` `(default 'xxxxx')` (Opcional) Frase de contraseña para usar en el Web Service de Autenticación |

````php
$afip = new Afip(array('CUIT' => 20111111112));
````
Una vez realizado esto podemos comenzar a usar el SDK con los Web Services disponibles