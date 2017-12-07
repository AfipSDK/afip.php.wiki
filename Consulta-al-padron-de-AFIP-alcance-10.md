### ¡¡Importante!!

Antes de comenzar a utilizar este Web Service recuerda leer el proceso de [Instalación](https://github.com/ivanalemunioz/afip-php/wiki/Instalaci%C3%B3n) y [Como usar el SDK](https://github.com/ivanalemunioz/afip-php/wiki/Como-usarlo) 


***
## Acceso a los métodos de Consulta al padrón de AFIP alcance 10

Los métodos de este Web Service se encuentran disponibles en `$afip->RegisterScopeTen`


La especificación de este Web Service se encuentra disponible en http://www.afip.gob.ar/ws/ws_sr_padron_a10/manual_ws_sr_padron_a10_v1.1.pdf

### Métodos disponibles
1. [Obtener datos del contribuyente *(getPersona)*](#obtener-datos-del-contribuyente)
2. [Obtener estado del servidor](#obtener-estado-del-servidor)

#### Obtener datos del contribuyente
Debemos utilizar el metodo `GetTaxpayerDetails` pasando como parámetro el documento identificador del contribuyente, por ej. el CUIT. Nos devolvera un objeto con los detalles o `null` en caso de no existir en el padrón

````php
$taxpayer_details = $afip->RegisterScopeTen->GetTaxpayerDetails(20111111111) //Devuelve los datos del contribuyente correspondiente al identificador 20111111111 
````
Para mas información acerca de este método ver el item 3.2 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_padron_a10/manual_ws_sr_padron_a10_v1.1.pdf)

#### Obtener estado del servidor
Para esto utilizaremos el método `GetServerStatus`
````php
$server_status = $afip->RegisterScopeTen->GetServerStatus();

echo 'Este es el estado del servidor:';
echo '<pre>';
print_r($server_status);
echo '</pre>';
````
Para mas información acerca de este método ver el item 3.1 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_padron_a10/manual_ws_sr_padron_a10_v1.1.pdf)