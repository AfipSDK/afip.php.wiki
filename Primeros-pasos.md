# Instalación

## Via Composer

```
composer require afipsdk/afip.php
```

## Via Manual
1. Clonarlo con `git clone` o descargar el repositorio desde [aqui](https://github.com/AfipSDK/afip.php/archive/refs/heads/master.zip "Descargar repositorio").
2. Copiar el contenido de la carpeta *res* a tu aplicación.

## Importante 
* Remplazar *Afip_res/cert* por tu certificado provisto por AFIP y *Afip_res/key* por la clave generada. 
* Procuren que la carpeta *Afip_res* no sea accesible desde internet ya que allí se guardara toda la informacion para acceder a los web services, **ademas esta carpeta deberá tener permisos de escritura**.

Ir a [Tutoriales para la página AFIP](https://afipsdk.com/wiki/php/tutorials/index.html) para obtener mas información de como generar la clave y certificado

# Como usarlo

Si lo instalaste manualmente lo primero es incluir el SDK en tu aplicación
````php
include 'ruta/a/la/libreria/src/Afip.php';
````

Luego creamos una instancia de la clase Afip pasandole un Array como parámetro.
````php
$afip = new Afip(array('CUIT' => 20111111112));
````
Opciones disponibles: 

| Parametro     | Tipo          | Descripcion   |
| ------------- | ------------- | ------------- | 
| CUIT          | `int` | El CUIT a usar en los Web Services |
| production    | `bool` | `default FALSE` (Opcional) TRUE para usar los Web Services en modo producción |
| cert          | `string` | `default 'cert'` (Opcional) ruta donde se encuentra el certificado, relativa a res_folder|
| key           | `string` | `default 'key'` (Opcional) ruta donde se encuentra el certificado, relativa a res_folder|
| passphrase    | `string` | `default 'xxxxx'` (Opcional) Frase de contraseña para usar en el Web Service de Autenticación|
| res_folder    | `string` | `default 'Afip_res'` (Opcional) Ruta de la carpeta donde se encuentran el cert y key|
| ta_folder     | `string` | `default 'Afip_res'` (Opcional) Ruta de la carpeta donde se guardaran los Token|
| exceptions    | `string` | `default FALSE` (Opcional) TRUE para lanzar excepciones SOAP|


Una vez realizado esto podemos comenzar a usar el SDK con los Web Services disponibles