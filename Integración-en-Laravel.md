1. Ejecutar el siguiente comando en tu proyecto:

``composer require afipsdk/afip.php``

2. Ir a ``ruta/a/tu/proyecto/vendor/afipsdk/afip.php/src/Afip_res`` y reemplazar los archivos ``cert`` y ``key`` por el certificado y key generados.

> Ir a http://www.afip.gob.ar/ws/documentacion/certificados.asp para obtener mas información de como generar la clave y certificado

3. Usar el siguiente código en el controlador:

```` PHP
<?php

namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use Afip;

class HomeController extends Controller
{
	public function index()
	{
		$afip = new Afip(array('CUIT' => 11111111111)); //Reemplazar el CUIT

		//Esta línea es solo para probar si funciona pero no es obligatorio
		$test = $afip->ElectronicBilling->GetDocumentTypes();
	}
}
````