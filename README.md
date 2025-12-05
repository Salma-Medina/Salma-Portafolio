# 📖 README - Portafolio de Salma Medina

## 🌟 **Descripción del Proyecto**

Portafolio web profesional de Salma Medina, desarrolladora frontend en formación. Este sitio web muestra mis habilidades, proyectos y experiencia en desarrollo web, con un diseño moderno, responsive y totalmente funcional.

**Enlace del portafolio:** [https://salma-medina.github.io/portafolio](https://salma-medina.github.io/portafolio)

## 🎯 **Características Principales**

### ✅ **Diseño y Experiencia de Usuario**
- **Diseño Moderno**: Interfaz limpia con gradientes y animaciones suaves
- **Completamente Responsive**: Se adapta a todos los dispositivos (móvil, tablet, desktop)
- **Navegación Intuitiva**: Menú hamburguesa para dispositivos móviles
- **Animaciones Suaves**: Scroll suave y efectos de aparición

### ✅ **Secciones del Portafolio**
1. **🏠 Inicio** - Presentación personal con llamada a la acción
2. **👩‍💻 Sobre Mí** - Biografía y trayectoria profesional
3. **💻 Habilidades** - Tecnologías y herramientas que manejo
4. **🚀 Proyectos** - Galería de mis trabajos más destacados
5. **📞 Contacto** - Formulario funcional y datos de contacto

### ✅ **Tecnologías Utilizadas**
- **Frontend**: HTML5, CSS3, JavaScript Vanilla
- **Iconos**: FontAwesome 6.0
- **Fuentes**: Sistema Segoe UI
- **Hosting**: Vercel (gratuito)

## 🛠️ **Instalación y Configuración Local**

### **Requisitos Previos**
- Navegador web moderno (Chrome, Firefox, Edge, Safari)
- Editor de código (VS Code recomendado)
- Git instalado (opcional para control de versiones)

### **Pasos para Ejecutar Localmente**

```bash
# 1. Clonar el repositorio
git clone https://github.com/Salma-Medina/portafolio.git

# 2. Navegar al directorio del proyecto
cd portafolio

# 3. Abrir el archivo principal
# Opción A: Doble clic en index.html
# Opción B: Usar un servidor local:
npx serve .  # Si tienes Node.js instalado
```

### **Estructura de Archivos**
```
portafolio/
│
├── index.html          # Archivo principal HTML
├── styles.css         # Estilos CSS personalizados
├── script.js          # Lógica JavaScript
│
├── assets/            # (Opcional) Carpeta para recursos
│   ├── images/       # Imágenes locales
│   ├── fonts/        # Fuentes personalizadas
│   └── icons/        # Íconos SVG
│
└── README.md          # Este archivo
```

## 📱 **Compatibilidad y Responsive Design**

### **Dispositivos Soportados**
- **📱 Móviles**: iPhone, Android (≥ 320px)
- **💻 Tablets**: iPad, Android tablets (≥ 768px)
- **🖥️ Desktop**: Monitores (≥ 1024px)

### **Breakpoints Implementados**
```css
/* Mobile First */
@media (max-width: 480px) { ... }   /* Móviles pequeños */
@media (max-width: 768px) { ... }   /* Tablets y móviles grandes */
@media (min-width: 1024px) { ... }  /* Desktop */
```

## 🚀 **Características Técnicas**

### **Optimización de Performance**
- ✅ Imágenes optimizadas desde Unsplash
- ✅ CSS minificado y organizado
- ✅ JavaScript modular y eficiente
- ✅ Carga progresiva de elementos

### **Accesibilidad (WCAG)**
- ✅ Etiquetas semánticas HTML5
- ✅ Atributos ARIA para navegación
- ✅ Contraste de colores adecuado
- ✅ Navegación por teclado habilitada

### **SEO Básico**
- ✅ Meta tags optimizados
- ✅ Títulos jerárquicos (H1, H2, H3)
- ✅ URLs amigables con anclas
- ✅ Imágenes con atributos alt descriptivos

## 📂 **Cómo Personalizar el Proyecto**

### **1. Cambiar Información Personal**
Edita `index.html` en las siguientes secciones:

```html
<!-- En Hero Section -->
<h1 class="hero-title">Tu Nombre</h1>
<p class="hero-description">Tu descripción personal</p>

<!-- En Sobre Mí -->
<div class="about-text">
    <p>Tu biografía aquí...</p>
</div>

<!-- En Contacto -->
<a href="mailto:tu-email@gmail.com">tu-email@gmail.com</a>
<a href="tel:+571234567890">+57 123 456 7890</a>
```

### **2. Actualizar Proyectos**
```html
<!-- Por cada proyecto -->
<div class="project-card">
    <div class="project-image">
        <img src="URL_DE_TU_IMAGEN" alt="Descripción del proyecto">
    </div>
    <div class="project-content">
        <h3 class="project-title">Nombre del Proyecto</h3>
        <p class="project-description">Descripción detallada</p>
        <div class="project-tech">
            <span class="tech-tag">Tecnología 1</span>
            <span class="tech-tag">Tecnología 2</span>
        </div>
    </div>
</div>
```

### **3. Modificar Colores y Estilos**
Edita las variables CSS en `styles.css`:

```css
:root {
    --primary-color: #5094fa;      /* Color principal */
    --secondary-color: #d1b3f7;    /* Color secundario */
    --bg-primary: #0a0a0a;         /* Fondo principal */
    --text-primary: #ffffff;       /* Texto principal */
    /* ... más variables */
}
```

## 🔗 **Enlaces y Redes Sociales**

### **Enlaces Externos**
- **GitHub**: [github.com/Salma-Medina](https://github.com/Salma-Medina)
- **LinkedIn**: [linkedin.com/in/salma-medina](https://linkedin.com/in/salma-medina)
- **Email**: [salmamedina2006@gmail.com](mailto:salmamedina2006@gmail.com)

### **Proyectos Destacados**
1. **Juego de Reacción** - [Ver código](https://github.com/Sam134340Salma-Medina/Juego_Reaccion)
2. **Sistema Bancario** - [Ver código](https://github.com/Salma-Medina/Acmebank)
3. **Login & Landing Page** - [Ver código](https://github.com/Salma-Medina/Login-Landing)

## 🐛 **Solución de Problemas**

### **Problemas Comunes**

| Problema | Solución |
|----------|----------|
| Imágenes no cargan | Verificar URLs de Unsplash |
| Menú hamburguesa no funciona | Revisar JavaScript console |
| Formulario no envía | Verificar conexión a internet |
| Diseño no es responsive | Limpiar cache del navegador |

### **Herramientas de Depuración**
```javascript
// En script.js, descomentar para debug
console.log('Navbar cargado correctamente');
console.log('Formulario inicializado');
```

## 📊 **Métricas del Proyecto**

- **✅ Total de líneas de código**: ~800 líneas
- **✅ Tiempo de carga estimado**: < 3 segundos
- **✅ Compatibilidad**: Chrome 90+, Firefox 88+, Safari 14+
- **✅ Peso total**: < 2 MB (sin imágenes)


## 📞 **Contacto del Desarrollador**

**Salma Medina**  
📍 Los Patios, Cúcuta, Norte de Santander, Colombia  
📧 salmamedina2006@gmail.com  
📱 +57 321 847 6313  
💼 [LinkedIn](https://linkedin.com/in/salma-medina)  
💻 [GitHub](https://github.com/Salma-Medina)

---
