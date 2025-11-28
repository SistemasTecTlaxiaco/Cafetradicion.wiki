![Imagen de WhatsApp 2025-11-25 a las 18 13 30_50a657a3](https://github.com/user-attachments/assets/bf7e24de-fe4c-4428-99bc-11e8c56fa3a5)
***

# Explicación del flujo 
## Mesero crea el pedido: 
Se instancia Pedido con los productos seleccionados y se 
asocia al Cliente. 
## Inicio del pago: 
El Mesero solicita a Pago procesar el monto con el método elegido.
## Validación y procesamiento: 
Pago delega a PasarelaPago la validación y ejecución 
de la transacción. 
## Registro en blockchain: 
Una vez confirmado el pago, se registra la transacción en 
Blockchain. 
## Acumulación de puntos: 
El sistema actualiza los puntos de fidelidad del cliente y 
los registra también en Blockchain.
## Confirmación al cliente: 
El cliente recibe notificación de su pedido y del saldo 
actualizado de puntos

***
# Actores y Objetos: 
## Cliente: 
Inicia la acción, realizando el pedido y solicitando el comprobante. 
## Pedido: 
Es el objeto que registra el pedido realizado por el cliente. 
## Producto: 
Representa los productos disponibles en el sistema. 
## Venta: 
Gestiona la venta de los productos seleccionados por el cliente. 
## Pago: 
Procesa el pago del cliente. 
## Usuario:
 Es el encargado de gestionar las actividades administrativas del sistema. 
## Bitácora: 
Registra todas las actividades importantes dentro del sistema. 
## Secuencia de pasos: 
## Cliente registraPedido(): 

El cliente inicia el proceso registrando un pedido. 

Pedido consultaDisponibilidad(): 

El objeto "Pedido" consulta la disponibilidad de los productos seleccionados en el 
sistema. 
## Producto disponibilidadConfirmada(): 
Si los productos están disponibles, el sistema confirma la disponibilidad. 
Venta generaTicket(): 

Si los productos están disponibles, el sistema genera un ticket de venta. 
Cliente enviarComprobante(): 

Luego, el cliente solicita el envío de un comprobante de la compra realizada. 
Venta registrarPago(): 

El sistema procesa el pago, registrando la información del método de pago y el 
monto pagado. 

Pago confirmaciónPago(): 

El sistema confirma que el pago se ha realizado correctamente. 
Usuario registraActividad(): 

El usuario (administrador o encargado) registra la actividad realizada en la bitácora, 
como parte de la gestión del sistema.