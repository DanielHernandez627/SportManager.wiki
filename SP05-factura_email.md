<h3>Envio de Facturacion via email</h3>

Identificación
___

<table>
<tr>
<th>Campo</th>
<th>Información</th>
</tr>
<tr>
<td>Autor</td>
<td>Daniel Hernandez 26-09-2022</td>
</tr>
<tr>
<td>Nombre</td>
<td>Envio de facturacion</td>
</tr>
<tr>
<td>Descripción</td>
<td>
Realizar el envio de la facturacion 
</td>
</tr>
<tr>
<td>Datos entrada</td>
<td>
N/A
</td>
</tr>
<tr>
<td>Datos de salida</td>
<td>Correo electronico con todos los datos de la facturacion</td>
</tr>
<tr>
<td>Requerimiento base</td>
<td>SP05</td>
</tr>
<tr>
<td>Precondiciones</td>
<td>N/A</td>
</tr>
<tr>
<td>Postcondiciones</td>
<td>N/A</td>
</tr>
</table>

Flujo
___
<table>
<tr>
<th>Actor</th>
<th>Sistema</th>
</tr>
<tr>
<td>1.Seleccionar y Subir archivo</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>2.Verificaciones formato del archivo cargado</td>
</tr>
<tr>
<td> </td>
<td>3.Mensaje emergente "Comprobante recibido"</td>
</tr>
</table>

Flujo Alterno
___
<table>
<tr>
<th>Paso</th>
<th>Solucion</th>
</tr>
<tr>
<td>3.Formato no valido</td>
<td>3.1 Mensaje emergente "Formato no valido verifique que sea PDF o JPG"</td>
</tr>
</table>