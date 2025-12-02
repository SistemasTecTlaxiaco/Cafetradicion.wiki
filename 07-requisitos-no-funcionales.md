

Código | Nombre | Objetivos   Asociados | Descripción | Especificaciones | Importancia
-- | -- | -- | -- | -- | --
RNF-01 | Seguridad de   Datos | OBJ-01,   OBJ-02, OBJ-07, OBJ-08 | Garantizar la   protección de datos de productores, clientes y usuarios. | Cifrado de   contraseñas, protocolos HTTPS, control de acceso por roles. | Alta
RNF-02 | Rendimiento | OBJ-03,   OBJ-04, OBJ-05, OBJ-06 | El sistema   debe responder de manera rápida en consultas y registros. | Tiempo de   respuesta < 2 segundos en operaciones críticas. | Alta
RNF-03 | Escalabilidad | Todos los   Objetivos | El sistema   debe soportar crecimiento en número de usuarios, clientes y productos. | Arquitectura   modular y base de datos escalable. | Alta
RNF-04 | Usabilidad | OBJ-01,   OBJ-02, OBJ-04, OBJ-06 | La interfaz   debe ser intuitiva para usuarios con distintos roles. | Diseño   responsivo, menús claros, accesibilidad (WCAG). | Media
RNF-05 | Disponibilidad | OBJ-04,   OBJ-05, OBJ-06, OBJ-08 | El sistema   debe estar disponible para operaciones críticas de ventas e inventario. | Uptime ≥   99.5%, soporte en horarios de operación. | Alta
RNF-06 | Mantenibilidad | Todos los   Objetivos | El sistema   debe permitir actualizaciones y correcciones sin afectar la operación. | Código   documentado, pruebas unitarias, arquitectura en capas. | Media
RNF-07 | Integridad de   la Información | OBJ-01,   OBJ-02, OBJ-05, OBJ-06 | Garantizar   que los datos registrados no se pierdan ni se corrompan. | Respaldos   automáticos, validación de entradas, logs de auditoría. | Alta
RNF-08 | Compatibilidad | OBJ-03,   OBJ-04, OBJ-08 | El sistema   debe integrarse con diferentes dispositivos y métodos de pago. | Soporte para   navegadores modernos, integración con pasarelas de pago. | Media
RNF-09 | Escalabilidad   de Reportes | OBJ-01,   OBJ-03, OBJ-04, OBJ-08 | Los informes   deben generarse sin afectar el rendimiento del sistema. | Procesamiento   en segundo plano, exportación a PDF/Excel. | Media
RNF-10 | Recuperación   ante Fallos | Todos los   Objetivos | El sistema   debe garantizar continuidad en caso de errores o caídas. | Plan de   recuperación, redundancia en servidores. | Alta

