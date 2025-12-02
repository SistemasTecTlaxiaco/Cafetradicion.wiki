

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
Importancia: Alta (base de datos principal del sistema)
***


