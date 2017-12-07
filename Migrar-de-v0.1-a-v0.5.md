En la versión 0.5 se hicieron cambios importantes en el codigo para facilitar la integración de otros Web Services, por esto los que estuvieran utilizando la versión 0.1 para la Facturación Electrónica deberán hacer algunos pequeños cambios al migrar a la versión 0.5

**Cambiar el nombre de los archivos**
````
wsfe1.wsdl            -> wsfe.wsdl

wsfe1-production.wsdl -> wsfe-production.wsdl 
````

**Cambiar la forma de llamar a los métodos correspondientes a la Facturación Electrónica**
````
$afip->GetLastVoucher     -> $afip->ElectronicBilling->GetLastVoucher
$afip->CreateVoucher      -> $afip->ElectronicBilling->CreateVoucher
$afip->CreateNextVoucher  -> $afip->ElectronicBilling->CreateNextVoucher
$afip->GetVoucherInfo     -> $afip->ElectronicBilling->GetVoucherInfo
$afip->GetVoucherTypes    -> $afip->ElectronicBilling->GetVoucherTypes
$afip->GetConceptTypes    -> $afip->ElectronicBilling->GetConceptTypes
$afip->GetDocumentTypes   -> $afip->ElectronicBilling->GetDocumentTypes
$afip->GetAliquotTypes    -> $afip->ElectronicBilling->GetAliquotTypes
$afip->GetCurrenciesTypes -> $afip->ElectronicBilling->GetCurrenciesTypes
$afip->GetOptionsTypes    -> $afip->ElectronicBilling->GetOptionsTypes
$afip->GetTaxTypes        -> $afip->ElectronicBilling->GetTaxTypes
$afip->FormatDate         -> $afip->ElectronicBilling->FormatDate
$afip->ExecuteRequest     -> $afip->ElectronicBilling->ExecuteRequest
````

**Archivos a descargar**
````
Afip_res/Class/ElectronicBilling.php
````

*No hace falta hacer un include de `ElectronicBilling.php`, esto los hace automáticamente el SDK*