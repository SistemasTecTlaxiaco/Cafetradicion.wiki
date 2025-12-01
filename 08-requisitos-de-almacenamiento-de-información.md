# REQUISITOS DE INFORMACION 

***


RI-01 | Información sobre   productores
-- | --
Objetivos asociados | OBJ–01 Gestionar productores
Requisitos asociados | RF–01-01 Registro de productores, RF–01-02 Edición, eliminación y consulta, RF–01-03 Supervisión de transformación de insumos, RF–01-04 Reportes de producción
Descripción | El sistema deberá almacenar información sobre los   productores, sus datos básicos y su actividad productiva.
Datos específicos | Nombre del productor, Información de contacto, Ubicación geográfica, Etapas de producción del café, Volumen de producción, Estado (activo/inactivo)
Intervalo temporal | Pasado y presente
Estabilidad | Alta
Cometarios | Ninguna


***


RI-02 | Información sobre clientes
-- | --
Objetivos asociados | OBJ–02 Gestionar clientes
Requisitos asociados | RF–02-05 Registro de clientes, RF–02-06 Clasificación de clientes, RF–02-07 Historial de compras, RF–02-08 Consulta y actualización
Descripción | El sistema deberá almacenar los datos personales y comerciales de los clientes, así como su historial de compras.
Datos específicos | Nombre completo, Datos de contacto, Clasificación (mayoreo, menudeo, preferente), Historial de compras, Fecha de alta
Intervalo temporal | Pasado y presente
Estabilidad | Media
Cometarios | Puede requerir actualización frecuente


***


RI-03 | Información sobre productos
-- | --
Objetivos asociados | OBJ–03 Gestionar productos
Requisitos asociados | RF–03-09 Registro de productos, RF–03-10 Actualización de disponibilidad, RF–03-11 Políticas de descuento, RF–03-12 Reportes de catálogo
Descripción | El sistema deberá almacenar los atributos de cada producto y su disponibilidad en tiempo real.
Datos específicos | Nombre del producto, Categoría, Precio de compra y venta, Descuentos aplicables, Disponibilidad actual, Fecha de última actualización
Intervalo temporal | presente
Estabilidad | Media
Cometarios | Alta frecuencia de cambios en disponibilidad y precios

***

RI-04 | Información sobre ventas
-- | --
Objetivos asociados | OBJ–04 Gestionar ventas
Requisitos asociados | RF–04-13 Registro de ventas, RF–04-14 Generación de tickets, RF–04-15 Corte de caja, RF–04-16 Historial de ventas
Descripción | El sistema deberá almacenar los detalles de cada venta realizada, incluyendo productos, precios y responsables.
Datos específicos | Fecha y hora de venta, Productos vendidos, Cantidades y precios, Cliente asociado, Usuario responsable, Ticket generado
Intervalo temporal | Pasado y presente
Estabilidad | Alta 
Cometarios | Información crítica para auditoría

***

RI-05 | Información sobre inventario
-- | --
Objetivos asociados | OBJ–05 Gestionar inventario
Requisitos asociados | RF–05-17 Registro de insumos, RF–05-18 Actualización de cantidades, RF–05-19 Gestión de insumos, RF–05-20 Alertas de stock, RF–05-21 Historial de movimientos
Descripción | El sistema deberá almacenar los movimientos y estado de los insumos utilizados en la producción.
Datos específicos | Nombre del insumo, Cantidad actual, Tipo de movimiento (entrada/salida/ajuste), Fecha del movimiento, Stock mínimo definido
Intervalo temporal | Pasado y presente
Estabilidad | Media
Cometarios | Requiere sincronización con ventas y producción

***


RI-06 | Información sobre pedidos
-- | --
Objetivos asociados | OBJ–06 Gestionar y registrar pedidos
Requisitos asociados | RF–06-22 Registro de pedidos, RF–06-23 Estado del pedido, RF–06-24 Historial por cliente, RF–06-25 Consulta de pedidos
Descripción | El sistema deberá almacenar los pedidos realizados por los clientes, su estado y trazabilidad.
Datos específicos | Cliente asociado, Productos y cantidades, Estado del pedido (pendiente, en proceso, entregado), Fecha de creación, Historial de cambios
Intervalo temporal | Pasado y presente
Estabilidad | Media
Comentarios | Importante para logística y atención al cliente

***

RI–07 | Información sobre usuarios y roles
-- | --
Objetivos asociados | OBJ–07 Gestionar usuarios y roles
Requisitos asociados | RF–07-26 Registro de usuarios, RF–07-27 Asignación de roles, RF–07-28 Restricción por rol, RF–07-29 Bitácora de actividad
Descripción | El sistema deberá almacenar credenciales, roles y actividades de los usuarios del sistema.
Datos específicos | Nombre de usuario, Credenciales (usuario/contraseña), Rol asignado, Fecha de alta, Actividades realizadas
Intervalo temporal | Pasado y presente
Estabilidad | Alta
Comentarios | Información sensible, requiere cifrado

***

RI–08 | Información sobre pagos
-- | --
Objetivos asociados | OBJ–08 Procesar pagos
Requisitos asociados | RF–08-30 Registro de pagos, RF–08-31 Formas de pago, RF–08-32 Historial de pagos, RF–08-33 Reportes financieros
Descripción | El sistema deberá almacenar los pagos realizados por clientes, asociados a ventas o pedidos.
Datos específicos | Monto del pago, Fecha y hora, Forma de pago (efectivo, tarjeta, transferencia), Venta o pedido asociado, Cliente asociado
Intervalo temporal | Pasado y presente
Estabilidad | Alta
Comentarios | Información crítica para conciliación financiera

***
