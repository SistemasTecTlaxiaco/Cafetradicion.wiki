![Imagen de WhatsApp 2025-11-25 a las 18 04 01_11bd941f](https://github.com/user-attachments/assets/0badcb57-e33c-42e5-9680-6e5320334626)

***

# Desarrollo 
El sistema de gestión para un café tradicional con la integración de la Web 3.0 debe 
gestionar varios aspectos operativos de forma eficiente. A continuación, se desglosan las 
principales entidades del sistema y su rol en el flujo de trabajo general: 
***

## 1. Productores 
El sistema debe permitir registrar a los productores con datos básicos como nombre, 
contacto y ubicación. Estos datos son esenciales para poder establecer la conexión entre 
los productos que se venden y los proveedores o productores que los suministran. 
### Atributos: 
Nombre: El nombre del productor. 
Contacto: Información de contacto como teléfono o correo electrónico. 
Ubicación: Dirección o ubicación del productor. 
### Operaciones: 

### Editar: 
 Permite modificar los datos de un productor si hay actualizaciones o cambios. 
### Eliminar: 
Elimina un productor del sistema. 
### Consultar: 
Facilita la búsqueda de productores registrados. 
### Transformación de insumos: 
Los productores proporcionan insumos que se transforman en productos para la venta, como café, leche, etc. 
Productores activos: El sistema también puede gestionar el estado de los productores, 
marcándolos como activos o inactivos según su disponibilidad o estado de relación con el 
negocio. 

Esta entidad es crucial para mantener una cadena de suministro eficiente, lo que asegura 
que los insumos estén siempre disponibles para la producción.

***

# 2. Clientes 

Los clientes son una de las entidades más importantes, ya que representan a quienes 
compran los productos del café. 
### Atributos: 
### idCliente: Identificador único para cada cliente. 
### Nombre: Nombre completo del cliente. 
### Teléfono: Información de contacto directa. 
### Email: Correo electrónico para poder enviar promociones o comunicarse. 
## Operaciones: 
### Registrar: 
Añade nuevos clientes al sistema. 
### Clasificar: 
Organiza a los clientes según ciertos criterios (por ejemplo, clientes frecuentes, 
nuevos, VIP). 
### Historial de compras: 
Permite acceder a un historial completo de compras realizadas por 
cada cliente. 
### Consultar: 
Facilita la búsqueda de datos del cliente. 
Actualizar información: Modifica datos de contacto o preferencias del cliente. 
El sistema debe ser capaz de gestionar las relaciones con los clientes, permitiendo también 
personalizar la atención y las promociones basadas en sus comportamientos de compra.  
________________________________________
3. Productos
Los productos son los artículos disponibles para la venta.
Atributos
•	Nombre: Ejemplo: café en grano, café molido.
•	Categoría: Bebidas, postres, insumos, etc.
•	Precio de compra: Costo de adquisición.
•	Precio de venta: Precio ofrecido al cliente.
•	Descuentos: Descuentos aplicables.
Operaciones
•	Registrar producto: Añade productos al inventario.
•	Actualizar disponibilidad: Cambia la cantidad disponible.
•	Políticas de descuento: Configura promociones y descuentos.
________________________________________
4. Ventas
Las ventas representan transacciones realizadas entre el café y los clientes.
Atributos
•	Detalle del producto: Información del producto vendido.
•	Cantidad: Unidades vendidas.
•	Precio: Precio de venta.
Operaciones
•	Tickets: Genera tickets de compra.
•	Comprobantes: Crea comprobantes de pago.
•	Corte de caja: Realiza cierre diario o por turno.
•	Consultar historial de ventas: Busca ventas pasadas.
________________________________________
5. Insumos
Materiales básicos usados para preparar los productos del café.
Atributos
•	Ejemplo: Café, azúcar, leche, etc.
•	Unidad: Kilogramos, litros, etc.
•	Stock actual: Cantidad disponible.
•	Stock mínimo: Nivel mínimo aceptable.
•	Empaques: Tipo de empaque.
Operaciones
•	Actualizar cantidades: Cambia la disponibilidad del insumo.
•	Agregar / Eliminar / Modificar insumos: Gestiona el inventario.
•	Alertar de stock bajo: Notifica niveles críticos.
•	Consultar historial de movimientos: Registro de entradas/salidas.
________________________________________
6. Pedidos
Los pedidos son solicitudes de productos por parte de los clientes.
Atributos
•	IdPedido: Identificador único.
•	Fecha: Fecha en que se registró.
•	Cantidades: Detalle de productos solicitados.
Operaciones
•	Estados de pedido: Pendiente, en proceso, entregado.
•	Registrar pedido: Añade un nuevo pedido.
•	Eliminar pedido: Borra un pedido existente.
________________________________________
7. Usuarios
Personas que tienen acceso al sistema (empleados, administradores).
Atributos
•	Id: Identificador único.
•	Nombre: Nombre del usuario.
•	Descripción: Rol o puesto.
•	Correo: Correo electrónico.
Operaciones
•	Asignar roles: Define los permisos del usuario.
•	Bitácoras de actividad: Registra acciones realizadas.
________________________________________
8. Pagos
Proceso mediante el cual los clientes pagan sus compras.
Atributos
•	Pago: Monto pagado.
•	Método: Efectivo, tarjeta, puntos.
•	Monto: Cantidad pagada.
Operaciones
•	Consultar historial de pagos: Muestra pagos previos.
•	Registrar pago: Asocia un pago con un cliente, venta o pedido.
________________________________________
