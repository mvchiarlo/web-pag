# Sitio Web Personal

Sitio web estático profesional con diseño moderno y elegante en tonos anaranjados.

## 🚀 Características

- ✅ Diseño limpio, elegante y profesional
- ✅ Colores en tonos anaranjados claros
- ✅ Tipografía moderna (Inter + Playfair Display)
- ✅ Totalmente responsive (móvil y escritorio)
- ✅ Optimización SEO básica
- ✅ Listo para desplegar en Vercel

## 📁 Estructura del Proyecto

```
mi-sitio-web/
├── index.html          # Página principal
├── assets/
│   ├── css/
│   │   └── styles.css  # Estilos personalizados
│   ├── js/
│   │   └── main.js     # JavaScript para interactividad
│   └── images/         # Imágenes del sitio
├── vercel.json         # Configuración para Vercel
└── README.md          # Este archivo
```

## 🖼️ Imágenes Necesarias

Necesitas agregar las siguientes imágenes en la carpeta `assets/images/`:

1. **hero-placeholder.jpg** - Imagen principal de la sección de inicio (recomendado: 800x800px, formato cuadrado)
2. **about-placeholder.jpg** - Imagen para la sección "Sobre mí" (recomendado: 600x800px)

### Fuentes de Imágenes Gratuitas

- [Unsplash](https://unsplash.com/) - Fotos de alta calidad
- [Pexels](https://www.pexels.com/) - Imágenes gratuitas
- [Pixabay](https://pixabay.com/) - Fotos y vectores

## ✏️ Personalización

### 1. Cambiar el Nombre

Busca y reemplaza "Tu Nombre" en `index.html`:
- En el título de la página
- En el logo del navbar
- En el footer
- En los meta tags

### 2. Actualizar Información de Contacto

Edita la sección de contacto en `index.html`:
- Email: `tuemail@ejemplo.com`
- Teléfono: `+54 11 1234-5678`
- Direcciones y horarios

### 3. Modificar Contenido

Cada sección tiene texto de ejemplo que puedes reemplazar fácilmente:
- **Inicio**: Texto de bienvenida
- **Sobre mí**: Descripción personal y formación
- **En donde atiendo**: Ubicaciones y horarios
- **Contacto**: Información de contacto

### 4. Cambiar Colores

Los colores están definidos en el `tailwind.config` dentro de `index.html`. Puedes modificar:
- `orange-light`: #FFF5E6
- `orange-soft`: #FFE5CC
- `orange-medium`: #FFB366
- `orange-main`: #FF8C42
- `orange-dark`: #E6732A

### 5. Agregar Redes Sociales

En la sección de contacto, actualiza los enlaces de las redes sociales:
```html
<a href="TU_LINK_LINKEDIN" class="social-icon">...</a>
<a href="TU_LINK_INSTAGRAM" class="social-icon">...</a>
<a href="TU_LINK_FACEBOOK" class="social-icon">...</a>
```

## 🚀 Despliegue en Vercel

### Opción 1: Desde la Interfaz Web

1. Ve a [vercel.com](https://vercel.com)
2. Inicia sesión o crea una cuenta
3. Haz clic en "New Project"
4. Conecta tu repositorio de GitHub/GitLab/Bitbucket o sube la carpeta del proyecto
5. Vercel detectará automáticamente la configuración
6. Haz clic en "Deploy"

### Opción 2: Desde la Terminal (CLI)

1. Instala Vercel CLI:
```bash
npm i -g vercel
```

2. Navega a la carpeta del proyecto:
```bash
cd mi-sitio-web
```

3. Inicia sesión:
```bash
vercel login
```

4. Despliega:
```bash
vercel
```

5. Para producción:
```bash
vercel --prod
```

## 🔧 Desarrollo Local

Para ver el sitio localmente:

1. Abre `index.html` directamente en tu navegador, o
2. Usa un servidor local:

### Con Python:
```bash
python -m http.server 8000
```

### Con Node.js (http-server):
```bash
npx http-server
```

### Con PHP:
```bash
php -S localhost:8000
```

Luego visita: `http://localhost:8000`

## 📱 Responsive Design

El sitio está optimizado para:
- 📱 Móviles (320px+)
- 📱 Tablets (768px+)
- 💻 Escritorio (1024px+)
- 🖥️ Pantallas grandes (1440px+)

## 🎨 Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **TailwindCSS** - Framework CSS utility-first (vía CDN)
- **JavaScript Vanilla** - Interactividad
- **Google Fonts** - Tipografías (Inter + Playfair Display)

## 📝 Notas

- El formulario de contacto actualmente muestra una alerta. Para producción, necesitarás un backend o servicio como Formspree, Netlify Forms, o EmailJS.
- Las imágenes son placeholders. Reemplázalas con tus propias imágenes.
- Todos los textos son ejemplos y deben ser personalizados.

## 📄 Licencia

Este proyecto es de uso libre. Siéntete libre de modificarlo según tus necesidades.

---

**¡Listo para personalizar y desplegar!** 🎉

