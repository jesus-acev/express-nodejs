# Sabores de Chile - Aplicación de Menú

Aplicación web de menú para restaurante con backend Node.js + Express + SQLite y frontend HTML + JavaScript + Tailwind CSS.

## 📁 Estructura del Proyecto

```
hello-react/
├── api/                   # Backend API
│   ├── config/
│   │   └── database.js   # Configuración SQLite
│   ├── models/
│   │   ├── platos.js     # Modelo de platos
│   │   ├── bebidas.js    # Modelo de bebidas
│   │   └── empresa.js    # Modelo de empresa
│   ├── routes/
│   │   └── food.js       # Rutas de la API
│   ├── server.js         # Servidor Express
│   └── package.json
├── ui/                    # Frontend HTML/JS
│   ├── index.html        # Página principal
│   └── menu.js           # Lógica JavaScript
├── DEPLOYMENT.md          # Guía de despliegue
└── README.md
```

## 🚀 Inicio Rápido

### 1. Instalar Dependencias del Backend

```bash
cd api
npm install
```

### 2. Iniciar el Servidor API

```bash
cd api
npm start
```

El servidor estará disponible en `http://localhost:5000`

### 3. Abrir la Aplicación

**Opción A: Abrir archivo HTML directamente**
```bash
xdg-open ui/index.html
```

O navega a `ui/index.html` y ábrelo con tu navegador.

**Opción B: Servir con un servidor HTTP**
```bash
cd ui
python3 -m http.server 8080
# Abrir http://localhost:8080
```

## 📊 Base de Datos

La aplicación incluye datos de ejemplo:
- **12 platos** tradicionales chilenos
- **14 bebidas** variadas
- **Información de empresa** con redes sociales

### Estructura de Tablas

**platos:**
- id, nombre, descripcion, valor, categoria, imagen_url

**bebidas:**
- id, nombre, descripcion, valor, categoria, tamano

**empresa:**
- id, nombre, telefono, email, direccion, horario
- facebook, instagram, twitter, whatsapp, descripcion

## 🔌 API Endpoints

### Platos
- `GET /api/food/platos` - Listar todos
- `GET /api/food/platos/categoria/:categoria` - Por categoría
- `POST /api/food/platos` - Crear nuevo
- `PUT /api/food/platos/:id` - Actualizar
- `DELETE /api/food/platos/:id` - Eliminar

### Bebidas
- `GET /api/food/bebidas` - Listar todas
- `GET /api/food/bebidas/categoria/:categoria` - Por categoría
- `POST /api/food/bebidas` - Crear nueva
- `PUT /api/food/bebidas/:id` - Actualizar
- `DELETE /api/food/bebidas/:id` - Eliminar

### Empresa
- `GET /api/food/empresa` - Obtener información
- `PUT /api/food/empresa` - Actualizar información

## 🎨 Tecnologías

**Backend:**
- Node.js
- Express
- SQLite3
- CORS

**Frontend:**
- HTML5
- JavaScript (Vanilla)
- Tailwind CSS (CDN)
- Font Awesome (iconos)

## 📝 Personalización

### Cambiar Datos de la Empresa

```bash
curl -X PUT http://localhost:5000/api/food/empresa \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Mi Restaurante",
    "telefono": "+56 9 XXXX XXXX",
    "instagram": "https://instagram.com/mirestaurante"
  }'
```

### Agregar Nuevo Plato

```bash
curl -X POST http://localhost:5000/api/food/platos \
  -H "Content-Type: application/json" \
  -d '{
    "nombre": "Nuevo Plato",
    "descripcion": "Descripción",
    "valor": 5000,
    "categoria": "Platos Principales"
  }'
```

## 📖 Documentación

- **[DEPLOYMENT.md](DEPLOYMENT.md)** - Guía completa de despliegue y configuración

## 🌟 Características

✅ CRUD completo para platos y bebidas  
✅ Integración con redes sociales  
✅ Diseño responsive mobile-first  
✅ Filtros por categoría  
✅ Animaciones y efectos visuales  
✅ Sin dependencias de frameworks frontend  

## 📄 Licencia

Este proyecto es de código abierto.

](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
# express-nodejs
