<h3>Configurar porcentajes de intereses de mora</h3>

Identificación
___

<table>
<tr>
<th>Campo</th>
<th>Información</th>
</tr>
<tr>
<td>Autor</td>
<td>Daniel Hernández 26-09-2022</td>
</tr>
<tr>
<td>Nombre</td>
<td>Configuración interés de mora</td>
</tr>
<tr>
<td>Descripción</td>
<td>
Configurar por medio de una interfaz el porcentaje de interés que se le cobra a los usuarios ya sea mensual o anual. 
</td>
</tr>
<tr>
<td>Datos entrada</td>
<td>
Valor del porcentaje
</td>
</tr>
<tr>
<td>Datos de salida</td>
<td>N/A</td>
</tr>
<tr>
<td>Requerimiento base</td>
<td>SP07</td>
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
<td>1.Ingresar al menú y digitar el porcentaje</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>2.Realizar el registro en la base de datos del porcentaje ingresado por el usuario</td>
</tr>
<tr>
<td> </td>
<td>3.Mensaje emergente "Porcentaje de interés ingresado"</td>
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
<td>1.Formato no valido</td>
<td>1.1 Mensaje emergente "Porcentaje de interés no es valido"</td>
</tr>
</table>