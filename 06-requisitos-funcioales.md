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
# RF–02 Gestión de Clientes

| Campo                    | Detalle                                                                                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Objetivos asociados**  | OBJ–02: Gestionar clientes.                                                                                                                                                                                                    |
| **Requisitos asociados** | RF-02-05: Registrar clientes.                                                                                                                                                                                                  |
| **Descripción**          | El sistema permite registrar clientes con datos personales, comerciales y su clasificación (mayoreo, menudeo, preferente).                                                                                                     |
| **Precondición**         | El cliente no debe estar previamente registrado.                                                                                                                                                                               |
| **Secuencia**            | 1. Usuario abre módulo “Clientes”.<br>2. Sistema muestra formulario.<br>3. Usuario ingresa datos personales y clasificación.<br>4. Sistema valida unicidad del cliente.<br>5. Sistema registra cliente y muestra confirmación. |
| **Postcondición**        | El cliente queda disponible para ventas y pedidos.                                                                                                                                                                             |
| **Excepciones**          | - Duplicado → se notifica.<br>- Datos incompletos → se solicita corrección.                                                                                                                                                    |
| **Rendimiento**          | Registro ≤ 5 segundos.                                                                                                                                                                                                         |
| **Frecuencia esperada**  | 10 registros/día.                                                                                                                                                                                                              |
| **Estabilidad**          | Alta.                                                                                                                                                                                                                          |
| **Comentarios**          | Es común registrar más clientes en ferias o temporadas altas.                                                                                                                                                                  |
***
# OBJ-03 – Gestionar productos

| Campo                    | Detalle                                                                                                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–03: Gestionar productos.                                                                                                                                                                      |
| **Requisitos asociados** | RF-03-09: Registrar productos con atributos.                                                                                                                                                      |
| **Descripción**          | El sistema registra productos con nombre, categoría, precios y descuentos.                                                                                                                        |
| **Precondición**         | El producto no debe existir anteriormente.                                                                                                                                                        |
| **Secuencia**            | 1. Usuario abre módulo “Productos”.<br>2. Sistema muestra formulario.<br>3. Usuario ingresa atributos del producto.<br>4. Sistema valida existencia en catálogo.<br>5. Sistema registra producto. |
| **Postcondición**        | El producto queda disponible para venta o inventario.                                                                                                                                             |
| **Excepciones**          | - Producto ya existe → error.<br>- Precio inválido → solicitud de revisión.                                                                                                                       |
| **Rendimiento**          | Validación ≤ 3 segundos.                                                                                                                                                                          |
| **Frecuencia esperada**  | 5–10 registros/semana.                                                                                                                                                                            |
| **Estabilidad**          | Media.                                                                                                                                                                                            |
| **Comentarios**          | Importante mantener información actualizada para ventas.                                                                                                                                          |

***
# OBJ-04 – Gestionar ventas
| Campo                    | Detalle                                                                                                                                                                                                        |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–04: Gestionar ventas.                                                                                                                                                                                      |
| **Requisitos asociados** | RF-04-13: Registrar ventas completas.                                                                                                                                                                          |
| **Descripción**          | El sistema permite registrar ventas con detalle de productos, cantidades, precios y generar tickets.                                                                                                           |
| **Precondición**         | Debe existir al menos un cliente y productos vigentes.                                                                                                                                                         |
| **Secuencia**            | 1. Usuario abre módulo “Ventas”.<br>2. Selecciona productos y cantidades.<br>3. El sistema calcula totales y descuentos.<br>4. Usuario confirma la venta.<br>5. Se genera ticket y se registra la transacción. |
| **Postcondición**        | La venta queda registrada y afecta al inventario.                                                                                                                                                              |
| **Excepciones**          | - Stock insuficiente → bloqueo.<br>- Error en cálculo → no se registra venta.                                                                                                                                  |
| **Rendimiento**          | Todo el proceso ≤ 10 segundos.                                                                                                                                                                                 |
| **Frecuencia esperada**  | 100–300 ventas/día.                                                                                                                                                                                            |
| **Estabilidad**          | Crítica.                                                                                                                                                                                                       |
| **Comentarios**          | Las horas pico pueden duplicar la carga.                                                                                                                                                                       |

***
# RF–05 Gestionar Inventario

| Campo                    | Detalle                                                                                                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–05: Gestionar inventario.                                                                                                                                               |
| **Requisitos asociados** | RF-05-18: Actualizar cantidades.                                                                                                                                            |
| **Descripción**          | El sistema permite registrar insumos, actualizar cantidades, generar alertas y guardar historial.                                                                           |
| **Precondición**         | El insumo debe existir o debe ser registrado previamente.                                                                                                                   |
| **Secuencia**            | 1. Usuario abre “Inventario”.<br>2. Selecciona insumo.<br>3. Elige acción (entrada, salida, ajuste).<br>4. Ingresa cantidad.<br>5. Sistema actualiza y registra movimiento. |
| **Postcondición**        | Inventario actualizado con movimiento almacenado.                                                                                                                           |
| **Excepciones**          | - Cantidad negativa o inválida → rechazo.<br>- Insumo no existente → no procede.                                                                                            |
| **Rendimiento**          | Actualización ≤ 2 segundos.                                                                                                                                                 |
| **Frecuencia esperada**  | 50 movimientos/día.                                                                                                                                                         |
| **Estabilidad**          | Alta.                                                                                                                                                                       |
| **Comentarios**          | Crucial para evitar quiebres de stock.                                                                                                                                      |

***
# RF–06 Registrar Pedidos
| Campo                    | Detalle                                                                                                                                                                                        |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–06: Gestionar y registrar pedidos.                                                                                                                                                         |
| **Requisitos asociados** | RF-06-22: Registrar pedidos completos.                                                                                                                                                         |
| **Descripción**          | El sistema permite registrar pedidos con detalle de artículos, cliente, cantidades y estado.                                                                                                   |
| **Precondición**         | El cliente debe estar registrado y los productos disponibles.                                                                                                                                  |
| **Secuencia**            | 1. Usuario accede a “Pedidos”.<br>2. Selecciona cliente.<br>3. Añade productos y cantidades.<br>4. Sistema establece pedido “Pendiente”.<br>5. Guarda pedido y queda visible para seguimiento. |
| **Postcondición**        | Pedido registrado con estado inicial.                                                                                                                                                          |
| **Excepciones**          | - Cliente no existente → error.<br>- Productos sin stock → bloqueo.                                                                                                                            |
| **Rendimiento**          | Registro ≤ 6 segundos.                                                                                                                                                                         |
| **Frecuencia esperada**  | 20–50 pedidos/día.                                                                                                                                                                             |
| **Estabilidad**          | Media–Alta.                                                                                                                                                                                    |
| **Comentarios**          | Ideal para cafeterías con pedidos recurrentes.                                                                                                                                                 |


*** 
# RF–07 Registro de Usuarios y Roles
| Campo                    | Detalle                                                                                                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Objetivos asociados**  | OBJ–07: Gestionar usuarios y roles.                                                                                                                                                        |
| **Requisitos asociados** | RF-07-26: Registrar usuarios.                                                                                                                                                              |
| **Descripción**          | El sistema registra usuarios con credenciales y roles que limitan funcionalidades.                                                                                                         |
| **Precondición**         | Debe existir un administrador autenticado para registrar nuevos usuarios.                                                                                                                  |
| **Secuencia**            | 1. Admin abre “Usuarios”.<br>2. Llena formulario de registro.<br>3. Selecciona rol.<br>4. Sistema valida unicidad del nombre de usuario.<br>5. El sistema registra y muestra confirmación. |
| **Postcondición**        | Usuario creado con permisos definidos.                                                                                                                                                     |
| **Excepciones**          | - Usuario ya existe.<br>- Contraseña no válida.                                                                                                                                            |
| **Rendimiento**          | Validación ≤ 2 segundos.                                                                                                                                                                   |
| **Frecuencia esperada**  | 1–2 usuarios/semana.                                                                                                                                                                       |
| **Estabilidad**          | Alta.                                                                                                                                                                                      |
| **Comentarios**          | Crítico para seguridad.                                                                                                                                                                    |


***
# RF–08 Procesar Pagos
| Campo                    | Detalle                                                                                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Objetivos asociados**  | OBJ–08: Procesar pagos.                                                                                                                               |
| **Requisitos asociados** | RF-08-31: Soportar múltiples formas de pago.                                                                                                          |
| **Descripción**          | El sistema registra pagos asociados a pedidos o ventas, permitiendo efectivo, tarjeta y transferencia.                                                |
| **Precondición**         | Debe existir un pedido o venta registrados.                                                                                                           |
| **Secuencia**            | 1. Usuario abre “Pagos”.<br>2. Selecciona venta o pedido.<br>3. Selecciona método de pago.<br>4. Ingresa monto.<br>5. Sistema valida y registra pago. |
| **Postcondición**        | Pago registrado y conciliado.                                                                                                                         |
| **Excepciones**          | - Monto incorrecto.<br>- Método de pago inválido.                                                                                                     |
| **Rendimiento**          | Validación ≤ 3 segundos.                                                                                                                              |
| **Frecuencia esperada**  | 200–300 pagos/día.                                                                                                                                    |
| **Estabilidad**          | Crítica.                                                                                                                                              |
| **Comentarios**          | Fundamental para conciliación financiera diaria.                                                                                                      |

