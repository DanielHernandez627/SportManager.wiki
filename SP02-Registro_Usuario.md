<h3>Registro de Usuario</h3>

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
<td>Registro de Usuario</td>
</tr>
<tr>
<td>Descripción</td>
<td>
El usuario digitara digitara los parametros solicitados por el cliente.
</td>
</tr>
<tr>
<td>Datos entrada</td>
<td>
<ul>
<li>Tipo de documento de identidad y numero</li>
<li>Fecha de nacimiento</li>
<li>Estatura</li>
<li>Peso</li>
<li>Genero</li>
</ul>
</td>
</tr>
<tr>
<td>Datos de salida</td>
<td>Mensaje de registro correcto</td>
</tr>
<tr>
<td>Requerimiento base</td>
<td>SP02</td>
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
<td>2.Verificaciones de datos ingresados y que el usuario ya no se encuentre registrado</td>
</tr>
<tr>
<td> </td>
<td>3.Redireccion al menu principal de usuario deportivo</td>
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
<td>3.Registro incorrecto datos existentes</td>
<td>3.1 Al ingresar los datos del nuevo usuario ya existen</td>
</tr>
<tr>
<td> </td>
<td>3.2 verificar datos ingresados y generar el registro nuevamente con las correcciones</td>
</tr>
<tr>
<td> </td>
<td>3.3 Mensaje emergente "Datos incorrectos"</td>
</tr>
</table>
