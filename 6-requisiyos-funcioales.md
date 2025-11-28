OBJ-01: GESTIONAR PRODUCTORES
CODIGO |	REQUISITO FUNCIONAL
-- | --
RF-01-01 |	El sistema debe permitir registrar productores con datos básicos (nombre, contacto, ubicación).
RF-01-02 |	Debe existir la opción de editar, eliminar y consultar productores
RF-01-03 |	El sistema debe supervisar la transformación de insumos (ej. café), registrando etapas de producción.
RF-01-04 |	Debe generar reportes de productores activos y su volumen de producción.

OBJ-02: GESTIONAR CLIENTES
CODIGO |	REQUISITO FUNCIONAL
-- | --
RF-02-05|	El sistema debe permitir registrar clientes con datos personales y comerciales.
RF-02-06|	Debe incluir la opción de clasificar clientes (mayoreo, menudeo, preferente).
RF-02-07|	El sistema debe mantener un historial de compras por cliente.
RF-02-08|	Debe permitir consultar y actualizar información de clientes.

OBJ-03: GESTIONAR PRODUCOS
CODIGO 	|REQUISITE FUNCIONAL
-- | --
RF-03-09|	El sistema debe permitir registrar productos con atributos: nombre, categoría, precio de compra, precio de venta, descuentos.
RF-03-10|	Debe permitir actualizar disponibilidad en tiempo real
RF-03-11|	El sistema debe manejar políticas de descuentos configurables por producto o cliente.
RF-03-12|	Debe generar reportes de catálogo de productos

OBJ-04: GESTIONAR VENTAS
CODIGO 	|REQUISITO FUNCIONAL
-- | --
RF-04-13|	El sistema debe permitir registrar ventas con detalle de productos, cantidades y precios.
RF-04-14|	Debe generar tickets o comprobantes de venta.
RF-04-15|	Debe registrar cortes de caja diarios, vinculados a usuarios responsables.
RF-04-16|	El sistema debe permitir consultar historial de ventas por fecha, cliente o producto.




OBJ-05: GESTIONAR INVENTARIO
CODIGO |	REQUISITE FUNCIONAL
-- | --
RF-05-17|	El sistema debe permitir registrar insumos (ej. café, empaques)
RF-05-18|	Debe permitir actualizar cantidades (entrada, salida, ajustes)
RF-05-19|	Debe incluir funciones de agregar, eliminar y modificar insumos
RF-05-20|	El sistema debe generar alertas de stock bajo.
RF-05-21|	Debe permitir consultar historial de movimientos de inventario

OBJ-06: GESTIONAR Y REGISTRAR PEDIDOS
CODIGO 	|REQUISITE FUNCIONAL
-- | --
RF-06-22|	El sistema debe permitir registrar pedidos con detalle de cliente, productos y cantidades
RF-06-23|	Debe manejar estados de pedido (pendiente, en proceso, entregado)
RF-06-24|	Debe mantener un historial de pedidos por cliente
RF-06-25|	El sistema debe permitir consultar pedidos activos y pasados

OBJ-07: GESTIONAR USUARIOS Y ROLES
CODIGO |	REQUISITE FUNCIONAL
-- | --
RF-07-26|	El sistema debe permitir registrar usuarios con credenciales seguras
RF-07-27|	Debe permitir asignar roles (mesero, administrador, gerente)
RF-07-28|	El sistema debe restringir funcionalidades según el rol asignado
RF-07-29|	Debe generar bitácoras de actividad por usuario

 OBJ-08: GESTIONAR USUARIOS Y ROLES
CODIGO |	REQUISITE FUNCIONAL
-- | --
RF-08-30|	El sistema debe permitir registrar pagos asociados a ventas o pedidos
RF-08-31|	Debe soportar múltiples formas de pago (efectivo, tarjeta, transferencia)
RF-08-32|	Debe permitir consultar historial de pagos
RF-08-33|	El sistema debe generar reportes financieros (ventas vs pagos recibidos)

***
# REQUISITOS DE ALMACENAMIENTO DE INFORMACION

## RI–01: Gestionar productores

Campo | Contenido
-- | --
Objetivos asociados | OBJ-01: Gestionar productores
Requisitos asociados | RF-01-01, RF-01-02, RF-01-03, RF-01-04
Descripción | Registro, edición, consulta y supervisión de productores e insumos
Datos específicos | Nombre, contacto, ubicación, etapas de producción, volumen, estado activo

## RI–02: Gestionar clientes


Campo | Contenido
-- | --
Objetivos asociados | OBJ-02: Gestionar clientes
Requisitos asociados | RF-02-05, RF-02-06, RF-02-07, RF-02-08
Descripción | Registro, clasificación y consulta de   clientes con historial de compras
Datos específicos | Nombre, contacto, tipo de cliente,   historial de compras, datos comerciales

## RI–03: Gestionar productos

Campo | Contenido
-- | --
Objetivos asociados | OBJ-03: Gestionar productos
Requisitos asociados | RF-03-09, RF-03-10, RF-03-11, RF-03-12
Descripción | Registro y gestión de productos con   atributos y descuentos configurables
Datos específicos | Nombre, categoría, precios,   disponibilidad, descuentos, catálogo

## RI–04: Gestionar ventas

Campo | Contenido
-- | --
Objetivos asociados | OBJ-04: Gestionar ventas
Requisitos asociados | RF-04-13, RF-04-14, RF-04-15, RF-04-16
Descripción | Registro de ventas, generación de tickets   y cortes de caja
Datos específicos | Productos vendidos, cantidades, precios,   fecha, cliente, usuario responsable

## RI–05: Gestionar inventario


Campo | Contenido
-- | --
Objetivos asociados | OBJ-05: Gestionar inventario
Requisitos asociados | RF-05-17, RF-05-18,   RF-05-19, RF-05-20, RF-05-21
Descripción | Registro y control de insumos con alertas   y trazabilidad
Datos específicos | Nombre de insumo, cantidad, tipo de   movimiento, fecha, stock mínimo


## RI–06: Gestionar y
registrar pedidos

Campo | Contenido
-- | --
Objetivos asociados | OBJ-06: Gestionar y registrar pedidos
Requisitos asociados | RF-06-22, RF-06-23, RF-06-24, RF-06-25
Descripción | Registro de pedidos con estado y   trazabilidad por cliente
Datos específicos | Cliente, productos, cantidades, estado   del pedido, historial


## RI–07: Gestionar usuarios y roles

Campo | Contenido
-- | --
Objetivos asociados | OBJ-07: Gestionar usuarios y roles
Requisitos asociados | RF-07-26, RF-07-27, RF-07-28, RF-07-29
Descripción | Registro de usuarios, asignación de roles   y control de acceso
Datos específicos | Usuario, credenciales, rol asignado,   bitácora de actividad


## RI–08: Procesar
pagos


Campo | Contenido
-- | --
Objetivos asociados | OBJ-08: Procesar pagos
Requisitos asociados | RF-08-30, RF-08-31, RF-08-32, RF-08-33
Descripción | Registro de pagos y generación de   reportes financieros
Datos específicos | Venta/pedido asociado, forma de pago,   monto, fecha, historial

