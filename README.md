<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/portada-es-movil.svg">
  <img src="assets/portada-es.svg" width="100%" alt="Yonnier León, desarrollador full stack en Popayán, Colombia. Una tirilla de punto de venta imprime su stack: PostgreSQL, Node.js, React, asistente con IA por WhatsApp y Docker.">
</picture>
</p>

Construyo productos completos, desde la base de datos hasta el despliegue, cuidando la seguridad, la integridad de los datos y la operación. Trabajo sobre todo con Node.js, TypeScript, React y PostgreSQL.

*I build complete products, from the database to deployment.* **[Read this profile in English](README.en.md)**

**[LinkedIn](https://www.linkedin.com/in/yonnier-leon-984305223/)** &nbsp;&nbsp; **[yonnierleon@gmail.com](mailto:yonnierleon@gmail.com)**

## Flash Factu

Dos productos propios para dos tipos de negocio en Colombia: los que **venden productos** y los que **atienden con cita**. Diseñé y desarrollé las API, las bases de datos, las colas de trabajo, los frontends, la seguridad, las pruebas y el despliegue en servidor propio.

| | Punto de venta y facturación | Agenda por WhatsApp |
| :-- | :-- | :-- |
| **Para quién** | Tiendas, supertiendas y misceláneas | Salones de belleza, uñas, barberías y similares |
| **Qué resuelve** | Cobrar rápido, controlar la caja y el inventario, y facturar | Responder a los clientes y llenar la agenda sin cruces |
| **Cómo se usa** | En la web, desde computador, tablet o celular | El cliente escribe por WhatsApp; el dueño lo maneja desde su WhatsApp o un mini CRM web |

**[Probar la demo del POS](https://demo.flashfactu.com)** &nbsp;&nbsp; **[Ver la arquitectura](https://github.com/YonnierDev/flash-factu-showcase)** &nbsp;&nbsp; **[Visitar flashfactu.com](https://flashfactu.com)**

### Punto de venta y facturación, para negocios que venden productos

Lector de código de barras, báscula, pago combinado, cierre de caja, inventario y reportes. Se ofrece con facturación electrónica para la DIAN (facturas, notas crédito y débito) o en un plan básico, con comprobante interno, para negocios que no están obligados a facturar.

**Una factura no se duplica aunque falle la red**

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/factura-es-movil.svg">
  <img src="assets/factura-es.svg" width="100%" alt="Una factura pasa por cuatro pasos: venta en el POS, XML UBL 2.1, firma XAdES-EPES y envío a la DIAN. En el envío falla la conexión, el paso se repite y sigue siendo una sola factura.">
</picture>
</p>

En una tienda real la conexión se cae. Cada paso corre en una cola de trabajo y es idempotente: se puede repetir sin crear otra factura.

### Agenda por WhatsApp, para negocios que atienden con cita

Un asistente con IA responde con la información del negocio y agenda, mueve o cancela citas. Conoce **cuánto dura cada servicio** y el horario de cada profesional, así que solo ofrece espacios que de verdad están libres. Por ahora atiende solo por WhatsApp. En el mini CRM, el dueño ve los chats, la agenda y la ficha de cada cliente, y puede responder él mismo.

**La IA redacta, la base de datos decide**

<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/asistente-es-movil.svg">
  <img src="assets/asistente-es.svg" width="100%" alt="Conversación de ejemplo: el cliente pide un corte, el asistente resume la cita y pide confirmación, y la base de datos solo la crea después de validar esa confirmación.">
</picture>
</p>

El modelo escribe los mensajes, pero no puede crear una cita por su cuenta. La confirmación en dos pasos y el cupo se controlan en la base de datos, y los datos de salud nunca llegan al modelo.

### Decisiones que protegen el dinero y los datos

| Riesgo | Cómo lo resuelvo |
| :-- | :-- |
| Errores de redondeo | El dinero se guarda en enteros |
| Dos facturas con el mismo número | Consecutivos con bloqueo de fila |
| Un reintento que duplica una operación | Idempotencia en cada paso |
| Cambios sin rastro | Auditoría inmutable |
| Facturas alteradas | XML UBL 2.1 con firma XAdES-EPES |

Lo respaldan más de 390 pruebas automáticas en el punto de venta y la facturación. En Agenda hay 178 de la API, más de 100 reglas de negocio en SQL y 38 escenarios de conversación contra el modelo real.

**Estado:** en desarrollo activo, en proceso de habilitación ante la DIAN y en conversaciones con los primeros clientes. El código es privado.

## Otros proyectos

- **[Popayán Nocturna, API](https://github.com/YonnierDev/popnocturna)**: Autenticación con JWT, verificación por correo, roles y subida de imágenes. Hecho con Node.js, Express, Sequelize.
- **[Popayán Nocturna, frontend](https://github.com/YonnierDev/frontendpopa)** ([demo](https://frontendpopa.vercel.app/login)): Rutas protegidas y formularios validados. Hecho con React 18, Vite, React Query.
- **[Red Sentinel](https://github.com/YonnierDev/red-sentinel)**: Detecta patrones de escaneo de red tipo Nmap y clasifica el riesgo con IA. Hecho con FastAPI, Node.js, PostgreSQL.

## Con qué trabajo

- **Backend**: Node.js, TypeScript, Python, FastAPI, Express.
- **Datos**: PostgreSQL, Sequelize.
- **Frontend**: React, Vite, JavaScript.
- **Operación**: Docker, Linux, Git.
- **IA**: Asistentes de programación con contexto amplio, MCP, terminal y git asistido.

## Hablemos

Si necesitas a alguien que lleve un producto de la base de datos a producción, escríbeme a **[yonnierleon@gmail.com](mailto:yonnierleon@gmail.com)** o por **[LinkedIn](https://www.linkedin.com/in/yonnier-leon-984305223/)**.
