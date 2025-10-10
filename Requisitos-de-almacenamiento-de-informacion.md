# A.2 Requisitos de almacenamiento de información

| RI-01    | Información sobre productos artesanales |
|---|---|
| Objetivos asociados   | ● OBJ-01 *Gestionar productos artesanales*    |
| Requisitos asociados  | ● RF-04 *Alta de producto*    |
|    | ● RF-05 *Modificación de producto*    |
|    | ● RF-08 *Baja de producto*    |
|    | ● RF-10 *Consulta de productos*    |
|    | ● RF-13 *Búsqueda y filtrado de productos*    |
| Descripción    | El sistema deberá almacenar la información correspondiente a los productos artesanales de la plataforma. En concreto:    |
| Datos específicos    | ● Nombre del producto    |
|    | ● Descripción detallada    |
|    | ● Precio en criptomoneda y fíat    |
|    | ● Categoría (cerámica, textiles, joyería, madera, etc.)    |
|    | ● Artesano/proveedor    |
|    | ● Stock disponible    |
|    | ● Estado (disponible, agotado, en producción)    |
|    | ● Imágenes/videos del producto    |
|    | ● Certificaciones de autenticidad    |
|    | ● Token NFT asociado (si aplica)    |
|    | ● Materiales utilizados    |
|    | ● Técnica artesanal    |
|    | ● Tiempo de elaboración    |
| Intervalo temporal | pasado y presente    |
| Estabilidad    | alta    |
| Comentarios    | Integración con metadata de NFTs    |

| RI-02    | Información de usuarios y reputación |
|---|---|
| Objetivos asociados   | ● OBJ-03 *Gestionar reputación de usuarios*    |
| Requisitos asociados  | ● RF-02 *Registro de usuario*    |
|    | ● RF-07 *Gestión de perfil*    |
|    | ● RF-11 *Sistema de reviews y ratings*    |
|    | ● RF-15 *Visualización de reputación*    |
| Descripción    | El sistema deberá almacenar la información de usuarios y su reputación descentralizada. En concreto:    |
| Datos específicos    | ● Datos básicos del usuario (nombre, email, etc.)    |
|    | ● Wallet address de blockchain    |
|    | ● Historial de transacciones    |
|    | ● Reputación como vendedor    |
|    | ● Reputación como comprador    |
|    | ● Reviews y calificaciones recibidas    |
|    | ● Token de reputación (NFT)    |
|    | ● Tiempo en la plataforma    |
|    | ● Productos publicados    |
|    | ● Compras realizadas    |
| Intervalo temporal | pasado y presente    |
| Estabilidad    | alta    |
| Comentarios    | Datos sensibles almacenados de forma segura    |

| RI-03    | Información de transacciones y smart contracts |
|---|---|
| Objetivos asociados   | ● OBJ-02 *Facilitar transacciones descentralizadas*    |
| Requisitos asociados  | ● RF-03 *Procesar compra/venta*    |
|    | ● RF-06 *Gestión de pagos*    |
|    | ● RF-09 *Ejecución de smart contracts*    |
|    | ● RF-12 *Seguimiento de envíos*    |
| Descripción    | El sistema deberá almacenar la información de transacciones y contratos inteligentes. En concreto:    |
| Datos específicos    | ● Hash de transacción en blockchain    |
|    | ● Dirección del smart contract    |
|    | ● Comprador y vendedor    |
|    | ● Productos involucrados    |
|    | ● Monto y criptomoneda utilizada    |
|    | ● Estado de la transacción    |
|    | ● Timestamp de la transacción    |
|    | ● Gas fees incurridos    |
|    | ● Términos del contrato    |
|    | ● Historial de estados del envío    |
| Intervalo temporal | pasado y presente    |
| Estabilidad    | alta    |
| Comentarios    | Datos inmutables almacenados en blockchain    |

| RI-04    | Información de gobernanza DAO |
|---|---|
| Objetivos asociados   | ● OBJ-04 *Administrar comunidad y DAO*    |
| Requisitos asociados  | ● RF-14 *Gestión de propuestas*    |
|    | ● RF-16 *Sistema de votación*    |
|    | ● RF-18 *Distribución de recompensas*    |
| Descripción    | El sistema deberá almacenar la información relacionada con la gobernanza descentralizada. En concreto:    |
| Datos específicos    | ● Propuestas de gobernanza    |
|    | ● Votantes y sus votos    |
|    | ● Período de votación    |
|    | ● Resultados de votaciones    |
|    | ● Tokens de gobernanza holders    |
|    | ● Recompensas distribuidas    |
|    | ● Historial de decisiones tomadas    |
|    | ● Quórum requerido    |
| Intervalo temporal | pasado y presente    |
| Estabilidad    | media    |
| Comentarios    | Transparencia total en procesos de gobernanza    |