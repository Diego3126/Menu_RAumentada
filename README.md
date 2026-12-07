<div align="center">

# 🍽️ Menú RAumentada

**Un menú de restaurante donde ves el plato en tu mesa antes de pedirlo.**

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Realidad Aumentada](https://img.shields.io/badge/RA-model--viewer-FF8C42?style=for-the-badge)

[Características](#-características) •
[Arquitectura](#️-arquitectura) •
[Instalación](#-instalación) •
[API](#-api) •
[Equipo](#-equipo)

</div>

---

## 📖 Sobre el proyecto

**Menú RAumentada** es una aplicación web para restaurantes. El cliente explora el menú, ve cada plato en 3D o en **realidad aumentada** desde su celular, personaliza los ingredientes y envía el pedido. La cocina lo recibe y actualiza su estado, y el administrador gestiona platos y usuarios.

## ✨ Características

| 🧑‍🍳 Cliente | 🔥 Cocina | 🛠️ Administrador |
|---|---|---|
| Menú por categorías | Pedidos en curso | Panel de control |
| Visor 3D y RA del plato | Cambio de estado del pedido | Crear y eliminar platos, cambiar precios |
| Personalización de ingredientes | Limpieza de pedidos listos | Subir imágenes y modelos `.glb` |
| Carrito y confirmación con código | Acceso con inicio de sesión | Gestión de usuarios y roles |

### Flujo de un pedido

```mermaid
flowchart LR
    A[📋 Menú] --> B[🥽 Ver en 3D / RA]
    B --> C[🧂 Personalizar]
    C --> D[🛒 Carrito]
    D --> E[✅ Confirmación]
    E --> F[⏳ pendiente]
    F --> G[🔥 en_preparacion]
    G --> H[🔔 listo]
    H --> I[🍽️ entregado]
```

Un pedido también puede quedar en estado `cancelado`.

## 🏗️ Arquitectura

```mermaid
flowchart TD
    U[📱 Navegador] --> FE[Frontend<br/>HTML · CSS · JS]
    FE -->|REST| BE[Backend<br/>Node + Express :3000]
    BE --> DB[(PostgreSQL<br/>Neon)]
    BE --> M[📦 Modelos 3D e imágenes]
    FE -.-> RA[ra-service :5300<br/>opcional]
```

| Capa | Tecnologías |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, [`<model-viewer>`](https://modelviewer.dev/), Three.js |
| Backend | Node.js, Express, `pg`, Multer |
| Base de datos | PostgreSQL (Neon) |
| Servicios complementarios | `ra-service` y `vr-service` (Express + Docker), `Admin` (Spring Boot) |

## 📂 Estructura

```
Menu_RAumentada/
├── FrontEnd/        # Menú, carrito, cocina, panel admin y login
├── backend/         # API principal
│   ├── routes/      # auth, platos, carrito, pedidos, usuarios, personalización
│   ├── migrations/  # Scripts SQL
│   ├── scripts/     # Migraciones y utilidades
│   └── uploads/     # Modelos 3D (.glb) e imágenes
├── ra-service/      # Microservicio de sesiones de RA
├── vr-service/      # Microservicio de VR (experimental)
└── Admin/           # Servicio Spring Boot (prototipo)
```

## 🚀 Instalación

### Requisitos

- Node.js 18 o superior
- Una base de datos PostgreSQL con conexión SSL (por ejemplo, [Neon](https://neon.tech))

### 1. Clonar e instalar

```bash
git clone https://github.com/Diego3126/Menu_RAumentada.git
cd Menu_RAumentada/backend
npm install
```

### 2. Configurar el entorno

Crea el archivo `backend/.env`:

```env
DATABASE_URL=postgresql://usuario:clave@host/basedatos
JWT_SECRET=una_cadena_larga_y_aleatoria
PORT=3000
```

### 3. Preparar la base de datos

```bash
npm run migrate
```

> [!IMPORTANT]
> Las migraciones crean `usuarios`, `pedidos` y `pedido_detalles`. Las tablas `platos`, `ingredientes`, `plato_ingredientes_base`, `carrito` y `personalizaciones` **todavía no tienen script en el repositorio**, así que deben existir previamente en la base de datos.

En una base vacía, los usuarios de prueba se crean sin una contraseña válida. Asigna una al administrador:

```bash
node scripts/set_admin_password.js admin@restaurante.com TuClaveSegura
```

### 4. Ejecutar

```bash
npm run dev     # desarrollo
npm start       # producción
```

| Vista | URL |
|---|---|
| 🍽️ Menú | http://localhost:3000 |
| 🔐 Login | http://localhost:3000/login |
| 🔥 Cocina | http://localhost:3000/cocina.html |
| 🛠️ Administración | http://localhost:3000/admin.html |

### Microservicio de RA (opcional)

El visor funciona con los modelos que sirve el backend. Para levantar además `ra-service`:

```bash
cd ra-service
npm install
BACKEND_API_URL=http://localhost:3000/api npm start
```

## 🥽 Cómo probar la realidad aumentada

1. Abre el menú desde un celular compatible (Android con ARCore o iPhone/iPad).
2. Selecciona un plato para abrir el visor 3D.
3. Toca **“Ver con cámara”** y apunta a una superficie plana.

> [!NOTE]
> La cámara requiere que el sitio se sirva por **HTTPS**. En un computador verás el modelo 3D, que puedes rotar y acercar.

## 🔌 API

URL base: `http://localhost:3000/api`

| Método | Ruta | Descripción | Acceso |
|---|---|---|---|
| `POST` | `/auth/login` | Iniciar sesión | Público |
| `GET` | `/auth/me` | Usuario actual | Autenticado |
| `POST` | `/auth/cambiar-password` | Cambiar contraseña | Autenticado |
| `GET` | `/platos` · `/platos/:id` | Menú y detalle con ingredientes | Público |
| `POST` | `/platos` | Crear plato | Admin |
| `PUT` | `/platos/:id/precio` | Cambiar precio | Admin |
| `DELETE` | `/platos/:id` | Eliminar plato | Admin |
| `POST` | `/platos/upload-model` · `/platos/upload-image` | Subir archivos | Admin |
| `GET` `DELETE` | `/carrito` | Ver o vaciar el carrito | Público |
| `POST` | `/carrito/agregar` | Agregar al carrito | Público |
| `POST` | `/pedidos` | Registrar pedido | Público |
| `GET` | `/pedidos` · `/pedidos/:codigo` | Consultar pedidos | Autenticado |
| `PATCH` | `/pedidos/:id/estado` | Cambiar estado | Autenticado |
| `GET` | `/usuarios` | Listar usuarios | Admin |
| `POST` | `/usuarios/registro` | Registrar usuario | Admin |

El token se envía en la cabecera `Authorization: Bearer <token>` y vence a las 8 horas.

## 👥 Equipo

<div align="center">

| [<img src="https://github.com/Diego3126.png" width="90"/><br/>**Diego3126**](https://github.com/Diego3126) | [<img src="https://github.com/SantiagoGonzalezGomez.png" width="90"/><br/>**SantiagoGonzalezGomez**](https://github.com/SantiagoGonzalezGomez) | [<img src="https://github.com/Sarincon508.png" width="90"/><br/>**Sarincon508**](https://github.com/Sarincon508) |
|:---:|:---:|:---:|

</div>

---

<div align="center">

Hecho con 🧡 para que pedir comida sea también una experiencia.

</div>
