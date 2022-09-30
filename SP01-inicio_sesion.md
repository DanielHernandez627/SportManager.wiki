<h3>Realizar inicio de sesión</h3>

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
<td>Inicio de Sesión</td>
</tr>
<tr>
<td>Descripción</td>
<td>
El usuario digitara el correo y la contraseña que haya asignado al momento de registrarse y ingresara al sistema o en el dado caso de tener los datos incorrectos le indicara que los digite de nuevo.
</td>
</tr>
<tr>
<td>Datos entrada</td>
<td>Correo electrónico y contraseña</td>
</tr>
<tr>
<td>Datos de salida</td>
<td>N/A</td>
</tr>
<tr>
<td>Requerimiento base</td>
<td>SP01</td>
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
<td>1.Digitar parametros de entrada</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>2.Verificaciones de correo y contraseña</td>
</tr>
<tr>
<td> </td>
<td>3.Redireccion al menu principal</td>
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
<td>3.Credenciales incorrectas</td>
<td>3.1 Ingresar credenciales nuevamente o solicitar el registro del usuario en caso de no existir</td>
</tr>
<tr>
<td> </td>
<td>3.2 solicitar el registro del usuario en caso de no existir</td>
</tr>
<tr>
<td> </td>
<td>3.3 Mensaje emergente "Datos incorrectos" se mantiene la misma pantalla</td>
</tr>
</table>

