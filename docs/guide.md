# Guía Completa de Desarrollo Web

## Introducción

Esta guía te proporciona conocimientos esenciales sobre HTML, CSS y JavaScript, fundamentales para crear páginas web modernas.

## 1. Fundamentales de HTML

### ¿Qué es HTML?

HTML (HyperText Markup Language) es el lenguaje estándar para crear páginas web. Define la estructura y el contenido de una página mediante etiquetas.

### Estructura Básica

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página</title>
</head>
<body>
    <!-- Contenido aquí -->
</body>
</html>
```

### Atributos Importantes

- `id`: Identificador único para un elemento
- `class`: Para aplicar estilos CSS
- `data-*`: Almacenar datos personalizados
- `title`: Título descriptivo al pasar el mouse

## 2. CSS - Estilización

### Formas de Aplicar CSS

1. **Externo (Recomendado):** Archivo separado `.css`
2. **Interno:** Dentro de la etiqueta `<style>`
3. **Inline:** Atributo `style` (no recomendado)

### Selectores Comunes

```css
/* Por etiqueta */
p { color: blue; }

/* Por clase */
.contenedor { width: 100%; }

/* Por ID */
#header { background: gray; }

/* Descendiente */
header p { font-size: 14px; }
```

### Responsive Design

```css
/* Mobile first */
@media (min-width: 768px) {
    body { font-size: 16px; }
}

@media (min-width: 1200px) {
    .container { max-width: 1200px; }
}
```

## 3. JavaScript - Interactividad

### Conceptos Básicos

```javascript
// Seleccionar elementos
const elemento = document.getElementById('id');
const elementos = document.querySelectorAll('.clase');

// Escuchar eventos
elemento.addEventListener('click', function() {
    console.log('¡Clickeado!');
});

// Modificar el DOM
elemento.innerHTML = '<p>Nuevo contenido</p>';
elemento.classList.add('activo');
```

### Funciones Útiles

```javascript
// Fetch para obtener datos
fetch('api/datos')
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error('Error:', error));

// Async/Await (forma moderna)
async function cargarDatos() {
    try {
        const response = await fetch('api/datos');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error('Error:', error);
    }
}
```

## 4. Mejores Prácticas

### Validación HTML

- Validar con [W3C Validator](https://validator.w3.org/)
- Usar etiquetas semánticas
- Incluir atributos `alt` en imágenes
- Estructura lógica y accesible

### Optimización CSS

- Usar selectores específicos
- Evitar estilos inline
- Organizar por componentes
- Usar variables CSS

### Optimización JavaScript

- Usar const/let (no var)
- Funciones puras cuando sea posible
- Evitar código global
- Minificar para producción

## 5. Herramientas Útiles

### Editores de Código

- **VS Code** - Ligero y potente
- **WebStorm** - IDE completo
- **Sublime Text** - Rápido y flexible

### Herramientas de Desarrollo

- Inspeccionar elemento (F12)
- Console para debugging
- DevTools para optimización
- Lighthouse para auditoría

### Frameworks Recomendados

- **Bootstrap** - Framework CSS popular
- **Tailwind** - Utility-first CSS
- **React** - Librería JavaScript
- **Vue.js** - Framework progresivo

## 6. Recursos Externos

- [MDN Web Docs](https://developer.mozilla.org/) - Documentación oficial
- [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores
- [CSS Tricks](https://css-tricks.com/) - Tutoriales avanzados
- [GitHub](https://github.com/) - Hosting de repositorios

## Conclusión

HTML, CSS y JavaScript son las tres piedras angulares del desarrollo web. Dominarlos te permitirá crear experiencias web modernas y accesibles. ¡Sigue aprendiendo y practicando!

---

**Última actualización:** 2024 | **Autor:** Guía de Desarrollo Web
- `<textarea>`: Área de texto multilínea.
- `<select>` y `<option>`: Lista desplegable.
- `<button>`: Botón.
- `<label>`: Etiqueta para campos.

### Semánticas

- `<header>`: Encabezado de sección.
- `<nav>`: Navegación.
- `<main>`: Contenido principal.
- `<section>`: Sección.
- `<article>`: Artículo independiente.
- `<aside>`: Contenido lateral.
- `<footer>`: Pie de página.
- `<div>`: Contenedor genérico.
- `<span>`: Contenedor en línea.

### Multimedia

- `<audio>`: Audio.
- `<video>`: Video.
- `<iframe>`: Marco incrustado (ej. YouTube).

### Otros

- `<meta>`: Metadatos.
- `<link>`: Enlace a recursos externos (CSS).
- `<script>`: Código JavaScript.
- `<style>`: CSS interno.
- `<noscript>`: Contenido si JS está deshabilitado.

## Ejemplo de Estructura HTML Básica

A continuación, un ejemplo simple de una página HTML completa:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página Web</title>
</head>
<body>
    <header>
        <h1>Bienvenido</h1>
    </header>
    <nav>
        <a href="#home">Inicio</a>
        <a href="#about">Acerca de</a>
    </nav>
    <main>
        <section id="home">
            <h2>Inicio</h2>
            <p>Este es el contenido principal.</p>
        </section>
        <section id="about">
            <h2>Acerca de</h2>
            <p>Información sobre nosotros.</p>
        </section>
    </main>
    <footer>
        <p>&copy; 2023 Mi Sitio Web</p>
    </footer>
</body>
</html>
```

## Tecnologías Aplicadas a HTML

HTML se combina con otras tecnologías para mejorar la presentación y funcionalidad.

### CSS (Cascading Style Sheets)

CSS se usa para estilizar HTML. Se puede incorporar de tres formas:

- **Inline:** Usando el atributo `style` en etiquetas HTML.
- **Interno:** Dentro de `<style>` en el `<head>`.
- **Externo:** En un archivo separado enlazado con `<link>`.

Ejemplo externo: `<link rel="stylesheet" href="styles.css">`

### Bootstrap

Framework CSS para diseño responsivo. Se incorpora enlazando el CDN:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
```

Luego, usa clases como `container`, `row`, `col`.

### Tailwind CSS

Framework utility-first. Enlaza el CDN:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

Usa clases como `bg-blue-500`, `text-center`.

### JavaScript

Para interactividad. Se incorpora con `<script>`:

- Interno: Dentro de `<script>` en el HTML.
- Externo: `<script src="script.js"></script>`

## Enlazando a Archivos Separados

Para mantener el código organizado, enlaza CSS y JS externos.

### CSS Externo

```html
<link rel="stylesheet" href="css/styles.css">
```

### JavaScript Externo

```html
<script src="js/script.js"></script>
```

Coloca estos en el `<head>` para CSS y al final del `<body>` para JS.

## Estructura con Archivos .md

Markdown (.md) es un formato de texto plano para escribir contenido estructurado. Para usarlo en HTML, puedes convertirlo a HTML usando librerías JavaScript como Marked.js.

Ejemplo: Incluye el script y convierte contenido MD.

```html
<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
<script>
    document.getElementById('content').innerHTML = marked.parse('# Título\n\nContenido en **Markdown**.');
</script>
```

O carga un archivo .md vía fetch y conviértelo.

Para una estructura, crea archivos .md separados y renderízalos dinámicamente en la página HTML.