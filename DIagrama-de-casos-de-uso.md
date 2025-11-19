<img width="1303" height="1177" alt="ZLPBJnin4Bxlhx32eSaXGNsS8XH1GqeZDOY6Hu-LsPqi9hjsP7iZKCjFwebRh_onpdZjVIGaT2_4C_DvNj-CEJQMQrlaMPJ1mZAhc1RfdMM9q11ReMHabaAkkEOvM_5uoLEuj8yPC59pcMOGHUzOlzzdfx0GKiJYvLco1DZ4M94fmxepk5UQimz3DbQPqc1wPDwujZ0GSmFiLyJm-unEKg" src="https://github.com/user-attachments/assets/86a0262d-dab2-4690-8d3d-f574d396240f" />
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

***
# Modulo de coasis de uso
##  ctore del sistema 
***

Actor | Rol en el sistema
-- | --
Mesero   / Cajero | Opera el módulo de ventas: toma pedidos, cobra,   emite comprobantes
Gerente   / Administrador | Supervisa administración, permisos, reportes y   configuración general
Encargado   de Inventario | Gestiona productos, proveedores, promociones y   niveles de stock
Sistema   de Pago Externo | Interactúa con el sistema para procesar pagos   digitales (MercadoPago, Clip, etc.)



***
## modulo de ventas
### Funciones operativas para atención al cliente y flujo de caja.

* «MVP» Gestionar Pedido: tomar pedidos en mesa, para llevar o a domicilio
* «MVP» Procesar Cobro: calcular total, aplicar descuentos, cobrar
* «MVP» Gestionar Caja: apertura, cierre y cortes de caja
* «MVP» Emitir Comprobante: generar ticket digital o impreso
* «MVP» Calcular Total: sumar productos, impuestos, descuentos
* Registrar Peticiones Especiales: personalización de bebidas o ingredientes
* Pagar con Tarjeta/QR: integración con sistemas externos
* Pagar en Efectivo: flujo tradicional de cobro


***

## Módulo de Inventario
### Control de productos, insumos y abastecimiento.
* «MVP» Gestionar Productos: alta, baja, modificación de productos
* Gestionar Promociones: definir ofertas y combos
* Gestionar Proveedores: registrar y actualizar datos de abastecedores
* Notificar Nivel Mínimo: alertas automáticas por bajo stock

***

## Módulo de Administración
### Gestión de usuarios, roles y seguridad.
* Gestionar Permisos: asignar accesos diferenciados por rol (mesero, encargado, gerente)

***

## Módulo de Reportes
### Análisis y visualización de datos operativos.
* Generar Informes: estadísticas de ventas, desempeño, horarios pico, productos más vendidos
***

## Relaciones entre Casos de Uso
* «include»: indica que un caso de uso depende de otro para completarse (ej. Procesar Cobro incluye Calcular Total)
* «extend»: señala funcionalidades opcionales o condicionales (ej. Registrar Peticiones Especiales extiende Gestionar Pedido)
* Notificaciones y disparadores: el sistema puede enviar alertas (como bajo inventario) o activar procesos automáticos (como cortes de caja)

***
## Enfoque MVP
Los casos marcados como «MVP» representan el núcleo funcional mínimo para operar el sistema en producción. Son prioritarios para la primera fase de desarrollo y validación.
