# Guía Completa de HTML - Documentación del Proyecto

## 📂 Estructura del Proyecto

```
glm_prueba/
│
├── index.html              ← Archivo principal (página web)
├── guide.md                ← Contenido en Markdown
├── README.md               ← Este archivo
│
├── css/
│   └── styles.css          ← Estilos CSS completos
│
├── js/
│   └── script.js           ← Funcionalidad JavaScript
│
└── all/                    ← Carpeta con ejemplos adicionales
    ├── index.html
    ├── indexiion.html
    └── script.html
```

## 🎯 Descripción del Proyecto

Este proyecto es una **guía educativa completa sobre HTML** que incluye:

- ✅ **Explicación de etiquetas HTML** - Todas las etiquetas principales organizadas por categoría
- ✅ **Ejemplo de estructura HTML** - Una página HTML bien estructurada
- ✅ **Tecnologías aplicadas a HTML** - CSS, Bootstrap, Tailwind, JavaScript
- ✅ **Cómo enlazar archivos** - Guía práctica de referencias CSS y JS
- ✅ **Estructura con Markdown** - Cómo usar archivos .md en un proyecto web

## 🔧 Archivos y su Función

### `index.html`
- Archivo HTML principal
- Contiene toda la estructura semántica de la página
- Enlaza correctamente a:
  - `css/styles.css` - Para estilos
  - `js/script.js` - Para interactividad
  - `guide.md` - Para contenido adicional

### `css/styles.css`
- Todos los estilos CSS del proyecto
- Incluye:
  - Diseño responsivo (Mobile-first)
  - Variables de color con gradientes
  - Efectos hover y transiciones
  - Estilos para tablas, código, ejemplos
  - Media queries para diferentes tamaños de pantalla

### `js/script.js`
- Funcionalidad JavaScript del proyecto
- Características:
  - Navegación suave con scroll
  - Carga dinámica de `guide.md` usando Marked.js
  - Detección de sección activa
  - Manejo de errores en cargas

### `guide.md`
- Contenido en formato Markdown
- Se carga dinámicamente en la página
- Proporciona:
  - Introducción a HTML
  - Conceptos de CSS
  - Introducción a JavaScript
  - Mejores prácticas
  - Herramientas útiles
  - Recursos externos

## 🚀 Cómo Usar el Proyecto

### Opción 1: Abrir en navegador
1. Haz doble clic en `index.html`
2. Se abrirá en tu navegador predeterminado

### Opción 2: Usar VS Code Live Server
1. Instala la extensión "Live Server"
2. Click derecho en `index.html` → "Open with Live Server"

### Opción 3: Servidor local (Python)
```bash
# Python 3
python -m http.server 8000

# Luego abre: http://localhost:8000
```

## ✨ Características del Proyecto

### 1. **Diseño Responsivo**
- Se adapta a móviles, tablets y desktops
- Menú de navegación sticky
- Tipografía escalable

### 2. **Navegación Suave**
- Click en links de navegación → scroll automático
- Indicador de sección activa

### 3. **Carga Dinámica de Contenido**
- `guide.md` se convierte a HTML en tiempo real
- Usa librería Marked.js
- Manejo de errores incluido

### 4. **Código Profesional**
- Etiquetas semánticas HTML5
- CSS bien organizado
- JavaScript limpio y eficiente

## 📝 Cambios Realizados

Se ha reorganizado el código original para:

1. ✅ **Separar HTML, CSS y JavaScript** en archivos diferentes
2. ✅ **Corregir todos los errores** de etiquetas HTML
3. ✅ **Mejorar la presentación visual** con gradientes y efectos
4. ✅ **Agregar funcionalidades** JavaScript (scroll suave, carga dinámica)
5. ✅ **Crear estructura de carpetas** profesional
6. ✅ **Actualizar guide.md** con contenido mejorado

## 🔗 Enlaces Correctos

### Enlaces en index.html

```html
<!-- En <head> -->
<link rel="stylesheet" href="css/styles.css">
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

<!-- Al final de <body> -->
<script src="js/script.js"></script>
```

### Estructura recomendada para nuevos proyectos

```
tu_proyecto/
├── index.html
├── css/
│   ├── styles.css
│   └── responsive.css
├── js/
│   ├── script.js
│   ├── utils.js
│   └── api.js
├── img/
├── guide.md
└── README.md
```

## 📚 Contenido de Secciones

### Sección 1: Etiquetas HTML
- Estructura básica
- Encabezados y texto
- Enlaces e imágenes
- Listas y tablas
- Formularios
- Elementos semánticos
- Multimedia

### Sección 2: Estructura HTML Básica
- Ejemplo completo de página HTML
- Con todas las etiquetas esenciales

### Sección 3: Tecnologías
- CSS (inline, interno, externo)
- Bootstrap
- Tailwind CSS
- JavaScript y frameworks

### Sección 4: Enlaces a Archivos
- Estructura de carpetas
- Cómo enlazar CSS
- Cómo enlazar JavaScript
- Ventajas de separar archivos

### Sección 5: Markdown
- ¿Por qué usar Markdown?
- Sintaxis básica
- Cómo convertir a HTML
- Estructura de proyecto

## 🎨 Colores y Estilos

El proyecto utiliza:
- **Gradiente principal:** Púrpura a azul (`#667eea` a `#764ba2`)
- **Fondo:** Gris claro (`#f5f5f5`)
- **Texto:** Gris oscuro (`#333`)
- **Acentos:** Azul (`#667eea`)

## 🔍 Validación

Para validar el HTML:
1. Ir a https://validator.w3.org/
2. Cargar `index.html`
3. Verificar que no haya errores

## 🚨 Solución de Problemas

### guide.md no se carga
- Asegúrate de que el archivo existe en la raíz
- Verifica la consola del navegador (F12)
- Comprueba que Marked.js esté cargado

### Estilos CSS no se aplican
- Verifica que `css/styles.css` existe
- Revisa la ruta relativa en index.html
- Limpia el caché del navegador (Ctrl+Shift+R)

### JavaScript no funciona
- Abre la consola (F12) para ver errores
- Verifica que `js/script.js` existe
- Comprueba que se carga correctamente

## 📖 Referencias Útiles

- [MDN Web Docs](https://developer.mozilla.org/)
- [W3C HTML Validator](https://validator.w3.org/)
- [CSS Tricks](https://css-tricks.com/)
- [Marked.js](https://marked.js.org/)
- [Can I Use](https://caniuse.com/)

## 👨‍💻 Autor

Proyecto educativo sobre HTML, CSS y JavaScript.
Creado con fines de aprendizaje.

## 📄 Licencia

Libre para usar con propósitos educativos.

---

**Última actualización:** 2024
**Versión:** 1.0
