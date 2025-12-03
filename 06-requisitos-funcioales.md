# RF–01 Registro de Productores

| Campo                    | Detalle                                                                                                                                                                                                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–01: Gestionar productores.                                                                                                                                                                                                                                                      |
| **Requisitos asociados** | RF-01-01: Registrar productores.                                                                                                                                                                                                                                                    |
| **Descripción**          | El sistema debe registrar productores con datos básicos como nombre, contacto y ubicación.                                                                                                                                                                                          |
| **Precondición**         | El productor no debe estar registrado previamente.                                                                                                                                                                                                                                  |
| **Secuencia**            | 1. El usuario accede al módulo “Productores”.<br>2. El sistema muestra formulario de registro.<br>3. El usuario introduce nombre, contacto, ubicación y datos adicionales.<br>4. El sistema valida que el productor no exista.<br>5. El sistema almacena el registro y lo confirma. |
| **Postcondición**        | El productor queda registrado y disponible para consultas.                                                                                                                                                                                                                          |
| **Excepciones**          | - Datos incompletos → se solicita corrección.<br>- Productor duplicado → se notifica.                                                                                                                                                                                               |
| **Rendimiento**          | Paso 4 debe ejecutarse en ≤ 4 segundos.                                                                                                                                                                                                                                             |
| **Frecuencia esperada**  | 2–3 registros/día.                                                                                                                                                                                                                                                                  |
| **Estabilidad**          | Media.                                                                                                                                                                                                                                                                              |
| **Comentarios**          | Los registros pueden aumentar en temporada de cosecha.                                                                                                                                                                                                                              |

***
# OBJ-02 – Gestionar clientes

| **Campo**               | **Descripción**                                                                                          |
| ----------------------- | -------------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-02                                                                                                   |
| **Nombre del objetivo** | Gestionar clientes                                                                                       |
| **Descripción**         | Administrar la información personal, comercial, clasificación y el historial de compras de los clientes. |
| **Comentarios**         | Permite ofrecer un mejor servicio y segmentación de clientes.                                            |

## Secuencia normal
1.	El usuario abre el módulo “Clientes”.
2.	El sistema muestra formulario de registro.
3.	El usuario ingresa información personal/comercial.
4.	El sistema valida duplicados (RFC, teléfono, nombre comercial).
5.	El sistema registra los datos.
6.	El sistema muestra confirmación y agrega al cliente a la lista.
## Excepciones
•	Paso 4: Si un dato clave ya existe, el sistema lo notifica.
•	Paso 3: Si falta información obligatoria, no permite avanzar.
## Frecuencia / Importancia
•	Frecuencia: 60 veces/día
•	Importancia: Alta


***
# OBJ-03 – Gestionar productos

| **Campo**               | **Descripción**                                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-03                                                                                                         |
| **Nombre del objetivo** | Gestionar productos                                                                                            |
| **Descripción**         | Controlar disponibilidad, precio de compra, precio de venta, atributos del producto y políticas de descuentos. |
| **Comentarios**         | Esencial para mantener actualizado el catálogo de productos del sistema.                                       |

## Secuencia normal
1.	El usuario accede al módulo “Productos”.
2.	El sistema despliega el catálogo y el botón “Agregar producto”.
3.	El usuario ingresa nombre, categoría, precios y descuentos.
4.	El sistema valida formatos y disponibilidad.
5.	El sistema guarda el producto.
6.	El catálogo se actualiza.
## Excepciones
•	Paso 4: Si los precios no son válidos, se notifica.
•	Paso 3: Si falta algún dato obligatorio, no se registra.
## Frecuencia / Importancia
•	Frecuencia: 30 veces/día
•	Importancia: Alta


***
# OBJ-04 – Gestionar ventas

| **Campo**               | **Descripción**                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-04                                                                                            |
| **Nombre del objetivo** | Gestionar ventas                                                                                  |
| **Descripción**         | Registrar ventas, generar comprobantes y administrar cortes de caja diarios asociados a usuarios. |
| **Comentarios**         | Asegura control financiero y seguimiento de transacciones.                                        |

## Secuencia normal
1.	El usuario abre el módulo “Ventas”.
2.	El sistema muestra formulario de venta.
3.	El usuario selecciona cliente y productos.
4.	El sistema calcula precios y totales.
5.	El usuario confirma la venta.
6.	El sistema genera ticket y registra la operación.
7.	El sistema actualiza inventario y corte de caja.
## Excepciones
•	Paso 3: Si un producto no tiene stock, se notifica.
•	Paso 5: Si la venta no se confirma, se cancela proceso.
## Frecuencia / Importancia
•	Frecuencia: 200 veces/día
•	Importancia: Vital


***
# OBJ-05 – Gestionar inventario
| **Campo**               | **Descripción**                                                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-05                                                                                                                                      |
| **Nombre del objetivo** | Gestionar inventario                                                                                                                        |
| **Descripción**         | Administrar insumos relacionados con la producción (como café, empaques), actualizar cantidades, agregar, eliminar y controlar movimientos. |
| **Comentarios**         | Permite mantener niveles óptimos de stock y evitar pérdidas.                                                                                |

## Secuencia normal
1.	El usuario ingresa al módulo “Inventario”.
2.	El sistema muestra lista de insumos.
3.	El usuario selecciona agregar, eliminar o actualizar.
4.	El sistema valida cantidades y operaciones.
5.	Registra la acción.
6.	Actualiza el historial de movimientos.
## Excepciones
•	Paso 4: Si la cantidad es inválida o negativa, se cancela.
•	Eliminar: Si el insumo está en uso, el sistema impide borrarlo.
## Frecuencia / Importancia
•	Frecuencia: 10 veces/día
•	Importancia: Alta


***
# OBJ-06 – Gestionar y registrar pedidos

| **Campo**               | **Descripción**                                                                                                                                            |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-06                                                                                                                                                     |
| **Nombre del objetivo** | Gestionar y registrar pedidos                                                                                                                              |
| **Descripción**         | Registrar pedidos con detalle de cliente, productos y cantidades; administrar estados (pendiente, en proceso, entregado) y mantener historial por cliente. |
| **Comentarios**         | Facilita el seguimiento del ciclo completo de atención al cliente.                                                                                         |

## Secuencia normal
1.	El usuario abre “Pedidos”.
2.	El sistema muestra lista y opción de nuevo pedido.
3.	El usuario ingresa cliente, productos y cantidades.
4.	El sistema registra el estado “Pendiente”.
5.	El usuario actualiza estado (proceso → entregado).
6.	El sistema guarda historial del pedido.
## Excepciones
•	Paso 3: Si falta información del cliente o producto, se notifica.
•	Paso 5: Si el pedido no puede entregarse, se mantiene en “pendiente”.
## Frecuencia / Importancia
•	Frecuencia: 50 veces/día
•	Importancia: Muy alta


*** 
# OBJ-07 – Gestionar usuarios y roles
| **Campo**               | **Descripción**                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Código**              | OBJ-07                                                                                                                   |
| **Nombre del objetivo** | Gestionar usuarios y roles                                                                                               |
| **Descripción**         | Registrar usuarios del sistema y asignar roles como mesero, administrador o gerente, controlando accesos según permisos. |
| **Comentarios**         | Fundamental para la seguridad y administración interna del sistema.                                                      |

## Secuencia normal
1.	El administrador ingresa a “Usuarios”.
2.	El sistema muestra lista y opción registrar.
3.	Ingresa datos del usuario y rol asignado.
4.	El sistema valida credenciales.
5.	El sistema registra usuario.
6.	Los permisos se aplican automáticamente según el rol.
## Excepciones
•	Paso 4: Si las credenciales no cumplen requisitos, se rechaza.
•	Asignación: Si el rol no existe, el sistema lo notifica.
## Frecuencia / Importancia
•	Frecuencia: 10 veces/día
•	Importancia: Vital para seguridad del sistema


***
# OBJ-08 – Procesar pagos
| **Campo**               | **Descripción**                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Código**              | OBJ-08                                                                                                                  |
| **Nombre del objetivo** | Procesar pagos                                                                                                          |
| **Descripción**         | Administrar pagos asociados a ventas o pedidos y gestionar múltiples formas de pago (efectivo, tarjeta, transferencia). |
| **Comentarios**         | Asegura control financiero completo del ciclo de transacciones.                                                         |

## Secuencia normal
1.	El usuario abre “Pagos”.
2.	El sistema muestra detalle de venta o pedido asociado.
3.	El usuario selecciona forma de pago.
4.	El sistema valida la transacción.
5.	Registro del pago.
6.	Se actualizan los reportes financieros.
## Excepciones
•	Paso 4: Si el pago falla, se notifica y no se registra.
•	Paso 3: Si no se selecciona forma de pago válida, se bloquea continuación.
## Frecuencia / Importancia
•	Frecuencia: 180 veces/día
•	Importancia: Vital para operación financiera

