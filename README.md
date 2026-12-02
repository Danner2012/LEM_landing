# DORWIN - Landing Page & Personalizador 3D Interactivo

Tienda pública y estudio de personalización 3D en tiempo real para colchones ergonómicos, espaldares, bases somier y accesorios DORWIN®, construido con Next.js 16, Tailwind CSS y Three.js.

---

## Actualización Rápida (Si ya tienes el proyecto clonado)

Para descargar todos los diseños 3D, las vistas actualizadas y el catálogo completo de imágenes (`public/catalogo_dorwin/`):

```bash
git checkout developer
git pull origin developer
npm install
npm run dev
```

> **Importante:** Asegúrate de tener corriendo en paralelo el backend (`LEM_backend` en `http://127.0.0.1:8000` habiendo ejecutado `python manage.py migrate`) para que el personalizador y el catálogo sincronicen precios, variantes y cotizaciones directamente con PostgreSQL.

---

## Instalación desde Cero (Paso a Paso)

### Requisitos
- Node.js v18 o superior.

### Paso 1: Clonar el repositorio
```bash
git clone https://github.com/Danner2012/LEM_landing.git
cd LEM_landing
git checkout developer
```

### Paso 2: Instalar dependencias
Instala Next.js, Three.js y demás librerías del proyecto:
```bash
npm install
```

### Paso 3: Configurar Variables de Entorno (`.env`)
Crea un archivo `.env` en la raíz del proyecto apuntando al servidor backend:
```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

### Paso 4: Iniciar el Servidor de Desarrollo
```bash
npm run dev
```

Rutas principales disponibles en tu navegador:
- **Inicio / Catálogo Destacado:** `http://localhost:3000`
- **Personalizador 3D Interactivo (Suite Penthouse):** `http://localhost:3000/personalizar`
- **Catálogo Filtrable (Colchones, Espaldares y Bases):** `http://localhost:3000/search`
- **Sucursales Oficiales y Garantías:** `http://localhost:3000/about`
