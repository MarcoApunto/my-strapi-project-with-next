# Next.js + Strapi CMS - Aplicación Full Stack

Aplicación full stack que integra Next.js con Strapi CMS headless para gestión dinámica de contenido y autenticación de usuarios.

[Vídeo de MiduDEV](https://www.youtube.com/watch?v=VosHdPQr6nI)

## Características

- **Backend Headless CMS**: Strapi configurado con panel de administración
- **Contenido Dinámico**: Componentes y zonas dinámicas reutilizables
- **Autenticación**: Sistema completo con server actions y validaciones
- **API Optimizada**: Endpoints REST con query strings personalizados
- **Gestión de Sesiones**: Cookies y protección de rutas
- **Optimización**: Cache estratégico e imágenes optimizadas
- **SEO**: Configuración para motores de búsqueda
- **Deploy**: Producción configurada con API tokens

## Stack Tecnológico

- Next.js (App Router)
- Strapi CMS
- Server Actions
- useActionState
- REST API

## Funcionalidades Principales

### Backend (Strapi)
- Panel de administración completo
- Creación de tipos de contenido personalizados
- Componentes y grupos de componentes
- Zonas dinámicas
- API REST con permisos configurables
- Sistema de publicación de contenido

### Frontend (Next.js)
- Sección Hero dinámica
- Formularios con validaciones del lado del servidor
- Manejo de errores en UI
- Protección de rutas privadas
- Cache de componentes optimizado
- Optimización de imágenes

### Autenticación
- Registro de usuarios
- Login con validaciones
- Gestión de sesiones con cookies
- Mensajes de error personalizados
- Protección de rutas

## Instalación

### Requisitos
- Node.js
- pnpm

### Backend (Strapi)
```bash
# Iniciar Strapi
cd backend
pnpm run develop
```

### Frontend (Next.js)
```bash
# Iniciar desarrollo
cd frontend
pnpm run dev
```

## Configuración

### Variables de Entorno
```env
# Next.js
STRAPI_BASE_URL=http://localhost:1337
```

### Strapi Configuration
1. Crear cuenta de administrador
2. Configurar tipos de contenido
3. Crear componentes y zonas dinámicas
4. Configurar permisos de API
5. Generar API token

### Next.js Configuration
1. Configurar conexión a Strapi API
2. Implementar server actions
3. Configurar validaciones
4. Establecer sistema de cache

## Optimizaciones

- **Query Strings**: Filtrado específico de datos en endpoints
- **Cache Component**: Estrategia de cache con tiempo de vida configurable
- **Imágenes**: Optimización automática con Next.js Image
- **SEO**: Metadata dinámica desde Strapi

## Deploy

### Strapi
- Alternativa cloud: Strapi Cloud
- Autohospedaje con configuración de producción
- Variables de entorno de producción

### Next.js
- Vercel/Netlify recomendados
- Configurar variables de entorno

## Seguridad

- Validaciones del lado del servidor
- Protección CSRF
- Gestión segura de cookies
- Tokens JWT
- Permisos granulares en Strapi

## Licencia

MIT
