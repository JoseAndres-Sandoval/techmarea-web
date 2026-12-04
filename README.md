# 🛒 TechMarea — Tienda online y servicio técnico

Sitio web en producción de **TechMarea**, un local de accesorios para celular y servicio técnico en Maipú, Mendoza.

🌐 **En vivo:** [techmarea.com.ar](https://techmarea.com.ar)

## ✨ Funcionalidades

- **Catálogo por categorías:** auriculares, parlantes, cables, cargadores, fundas, vidrios, powerbanks, relojes y computación.
- **Carrito de compras** con dos formas de cierre: pago con **Mercado Pago** o pedido por **WhatsApp**.
- **Flujo de pago completo**, con páginas de pago aprobado, rechazado y pendiente.
- **Seguimiento de reparaciones:** el cliente consulta el estado de su equipo con el número de orden.
- **Cotizador y pedido de presupuesto** para el servicio técnico.
- **Registro e inicio de sesión** de clientes.
- **Panel de administración** con login, que permite:
  - Cargar órdenes de reparación y actualizar su estado (al marcarla como entregada arranca la garantía de 30 días).
  - Ver las ventas online, que se registran solas cuando Mercado Pago aprueba el pago.
  - Controlar el stock: las ventas online lo descuentan automáticamente y los productos sin stock se ocultan de la tienda.
- **SEO:** sitemap, robots.txt y verificación en Google Search Console.
- Páginas de envíos, cambios y devoluciones, y botón de arrepentimiento.

## 🛠️ Tecnologías

- **Frontend:** HTML5 · CSS3 · JavaScript
- **Backend / Cloud:** Firebase Hosting · Cloud Firestore · Cloud Functions
- **Pagos:** Mercado Pago
- **Seguridad:** reglas de Firestore (`firestore.rules`)

## 📁 Estructura

```
├── css/              Estilos
├── js/               Lógica del sitio (carrito, catálogo, etc.)
├── functions/        Cloud Functions (backend)
├── datos/            Datos de productos
├── assets/img/       Imágenes
├── scripts/          Scripts auxiliares
├── *.html            Páginas del sitio
├── firebase.json     Configuración de Firebase Hosting
└── firestore.rules   Reglas de seguridad de Firestore
```

## 🚀 Ejecutar localmente

Requiere [Node.js](https://nodejs.org) y Firebase CLI.

```bash
git clone https://github.com/JoseAndres-Sandoval/techmarea-web.git
cd techmarea-web
npm install -g firebase-tools
firebase emulators:start
```

## 👤 Autor

**José Sandoval** — [LinkedIn](https://www.linkedin.com/in/jos%C3%A9-andres-sandoval-598032227) · jose.sandovalalmazan@gmail.com
