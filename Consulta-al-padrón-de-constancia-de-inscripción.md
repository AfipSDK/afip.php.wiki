## Acceso a los métodos de Consulta al padrón de constancia de inscripción

Los métodos de este Web Service se encuentran disponibles en `$afip->RegisterInscriptionProof`


La especificación de este Web Service se encuentra disponible en http://www.afip.gob.ar/ws/ws_sr_padron_a5/manual_ws_sr_padron_a5_v1.0.pdf

### Métodos disponibles
1. [Obtener datos del contribuyente *(getPersona)*](#obtener-datos-del-contribuyente)
2. [Obtener datos de múltiples contribuyentes](#obtener-datos-de-múltiples-contribuyentes)
3. [Obtener estado del servidor](#obtener-estado-del-servidor)

#### Obtener datos del contribuyente
Debemos utilizar el metodo `GetTaxpayerDetails` pasando como parámetro el documento identificador del contribuyente, por ej. el CUIT. Nos devolvera un objeto con los detalles o `null` en caso de no existir en el padrón

````php
$taxpayer_details = $afip->RegisterInscriptionProof->GetTaxpayerDetails(20111111111) //Devuelve los datos del contribuyente correspondiente al identificador 20111111111 
````
Para mas información acerca de este método ver el item 3.2 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_padron_a5/manual_ws_sr_padron_a5_v1.0.pdf)

#### Obtener datos de múltiples contribuyentes
Debemos utilizar el método `GetTaxpayersDetails` pasando como parámetro un array con los documentos identificadores de los contribuyentes. Nos devolverá un array con los detalles de cada contribuyente.

````php
$taxpayers_details = $afip->RegisterInscriptionProof->GetTaxpayersDetails(Array(20111111111, 20111111112)) //Devuelve los datos de los contribuyentes correspondientes a los identificadores 20111111111y 20111111112 
````

#### Obtener estado del servidor
Para esto utilizaremos el método `GetServerStatus`
````php
$server_status = $afip->RegisterInscriptionProof->GetServerStatus();

echo 'Este es el estado del servidor:';
echo '<pre>';
print_r($server_status);
echo '</pre>';
````
Para mas información acerca de este método ver el item 3.1 de la [especificación del Web service](http://www.afip.gob.ar/ws/ws_sr_padron_a5/manual_ws_sr_padron_a5_v1.0.pdf)