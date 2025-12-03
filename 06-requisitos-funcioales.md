

Campo | Descripción
-- | --
Código | RF-01-01
Nombre del   requerimiento | Registrar   productor
Objetivos   asociados | OBJ-01   Gestionar productores
Descripción | El sistema   deberá permitir registrar productores con datos básicos como nombre, contacto   y ubicación.
Precondición | El usuario   tiene permisos para gestionar productores.

## Secuencia normal
El usuario accede al módulo “Productores”.
El sistema muestra el formulario de registro.
El usuario ingresa nombre, contacto y ubicación.
El sistema valida que no exista otro productor con el mismo nombre y contacto.
El sistema guarda la información.
El sistema confirma el registro y muestra el nuevo productor en la lista.
Excepciones
## Paso 4: Si ya existe un productor con datos duplicados, se notifica y se solicita corrección.
Frecuencia / Importancia
Frecuencia: 50 veces/día
Importancia: Alta 
***
# RF-01-02 – Editar, eliminar y consultar productores

Campo | Descripción
-- | --
Código | RF-01-02
Nombre del   requerimiento | Editar,   eliminar y consultar productores
Objetivos   asociados | OBJ-01   Gestionar productores
Descripción | El sistema   deberá permitir editar información de productores, eliminarlos y consultar su   registro general.
Precondición | El usuario   tiene permisos administrativos.

## Secuencia normal
1.	El usuario accede a la lista de productores.
2.	Selecciona un productor.
3.	Elige entre editar, eliminar o consultar.
4.	El sistema muestra el detalle.
5.	El usuario confirma la acción.
6.	El sistema actualiza o elimina el registro.
## Excepciones
•	Eliminar: Si el productor tiene registros vinculados (ventas, producción), el sistema bloquea la eliminación.
## Frecuencia / Importancia
•	Frecuencia: 40 veces/día
•	Importancia: Alta
***  
# RF-01-03 – Supervisar transformación de insumos

Campo|	Descripción
--|--
Código	|RF-01-03
Nombre del requerimiento | Supervisar transformación de insumos
Objetivos asociados |	OBJ-01 Gestionar productores
Descripción |	El sistema deberá supervisar las etapas de transformación de insumos (como café) registradas por cada productor.
Precondición |	Se debe contar con un productor previamente registrado.
 
## Secuencia normal
1.	El usuario accede a “Transformación”.
2.	Selecciona productor y tipo de insumo.
3.	Registra etapa realizada (tostado, molienda, empaque, etc.).
4.	El sistema guarda la etapa y actualiza el avance.
## Excepciones
•	Paso 3: Si falta información requerida, se notifica.
## Frecuencia / Importancia
•	Frecuencia: 20 veces/día
•	Importancia: Media

***

# RF-01-04 – Reportes de producción

Campo|	Descripción
--|--	
Código |		RF-01-04
Nombre del requerimiento|		Generar reportes de productores
Objetivos asociados	|	OBJ-01 Gestionar productores
Descripción	|	El sistema debe generar reportes de productores activos y su volumen de producción.
Precondición	|	Debe existir información registrada de productores.

## Secuencia normal
1.	El usuario accede al módulo de reportes.
2.	Selecciona “Productores activos”.
3.	Selecciona rango de fechas.
4.	El sistema genera reporte con volúmenes de producción.
## Excepciones
•	Si no existen datos en el periodo, el sistema muestra mensaje.
## Frecuencia / Importancia
•	Frecuencia: 10 veces/día
•	Importancia: Alta

***
# OBJ-02 – Gestionar Clientes
***
# RF-02-05 – Registrar clientes

Campo |Descripción
--|--
Código|	RF-02-05
Nombre del requerimiento|	Registrar clientes
Objetivos asociados|	OBJ-02 Gestionar clientes
Descripción|	El sistema debe permitir registrar clientes con datos personales y comerciales.
Precondición	|El usuario tiene permisos para gestión de clientes.

## Secuencia normal
1.	El usuario abre el módulo de clientes.
2.	El sistema muestra el formulario de registro.
3.	El usuario ingresa datos personales/comerciales.
4.	El sistema valida duplicidad (RFC, teléfono o nombre comercial).
5.	El sistema guarda la información.
## Excepciones
•	Paso 4: Si hay duplicado, se notifica.
 ## Frecuencia / Importancia
•	Frecuencia: 30 veces/día
•	Importancia: Alta


*** 
# RF-02-06 – Clasificación de clientes

Campo|	Descripción
--|--
Código|	RF-02-06
Nombre del requerimiento	|Clasificar clientes
Objetivos asociados	|OBJ-02 Gestionar clientes
Descripción	|El sistema debe incluir la opción de clasificar clientes como mayoreo, menudeo o preferente.
Precondición	|Cliente registrado en el sistema.

## Secuencia normal
1.	El usuario edita un cliente.
2.	Selecciona tipo: mayoreo, menudeo, preferente.
3.	El sistema actualiza la categoría.
## Excepciones
•	Si no existe la categoría, se muestra error.
## Frecuencia / Importancia
•	Frecuencia: 15 veces/día
•	Importancia: Media


***
# RF-02-07 – Historial de compras por cliente

Campo	| Descripción
--|--
Código|	RF-02-07
Nombre del requerimiento|	Mantener historial de compras
Objetivos asociados	|OBJ-02 Gestionar clientes
Descripción	|El sistema deberá mantener un historial de compras por cliente.
Precondición	|Debe existir al menos una compra registrada.

## Secuencia normal
1.	El usuario abre el perfil del cliente.
2.	El sistema consulta compras registradas.
3.	Muestra listado detallado.
## Excepciones
•	Si el cliente no tiene compras, se muestra mensaje.
## Frecuencia / Importancia
•	Frecuencia: 80 veces/día
•	Importancia: Alta


***
# RF-02-08 – Consultar y actualizar información

Campo	| Descripción
--|--
Código | 	RF-02-08
Nombre del requerimiento | 	Consultar y actualizar datos del cliente
Objetivos asociados	| OBJ-02 Gestionar clientes
Descripción	| El sistema debe permitir consultar y actualizar información de clientes.
Precondición| 	Cliente registrado en la base de datos.

## Secuencia normal
1.	El usuario abre un cliente.
2.	El sistema muestra sus datos.
3.	El usuario actualiza la información.
4.	El sistema guarda cambios.
## Excepciones
•	Datos inválidos o incompletos.
## Frecuencia / Importancia
•	Frecuencia: 60 veces/día
•	Importancia: Alta



***






