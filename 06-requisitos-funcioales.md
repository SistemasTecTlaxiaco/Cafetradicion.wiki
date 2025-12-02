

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







