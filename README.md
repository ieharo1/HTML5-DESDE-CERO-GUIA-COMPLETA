# 🌐 HTML5 DESDE CERO - GUÍA COMPLETA

**HTML5 desde Cero** es un sitio educativo completo diseñado para enseñar HTML5 desde los fundamentos hasta conceptos avanzados, con explicaciones claras, ejemplos prácticos y código listo para usar.

> *"HTML5 es el fundamento de toda la web moderna. Sin HTML, no hay web."*

---

## 🎯 ¿Qué es este Proyecto?

Este proyecto proporciona un recurso educativo gratuito para aprender HTML5, incluyendo:

- **Documentación completa** de cada tema
- **Ejemplos de código** listos para ejecutar
- **Ejercicios prácticos** para reforzar el aprendizaje
- **Sitio web educativo** con navegación intuitiva

---

## 📚 Contenido del Curso

### Módulo 1: Fundamentos

1. **Introducción**
   - Historia de HTML
   - Evolución a HTML5
   - El rol del W3C

2. **Instalación**
   - Editores de código (VS Code)
   - Navegadores para desarrollo
   - Extensiones recomendadas
   - Configuración del entorno

3. **Conceptos básicos**
   - Estructura del documento
   - Etiquetas y atributos
   - Elementos de texto
   - Enlaces e imágenes

### Módulo 2: Intermedio

4. **Ejemplos prácticos**
   - Elementos semánticos
   - Formularios HTML5
   - Tablas de datos
   - Multimedia (audio/video)

5. **Buenas prácticas**
   - Accesibilidad web
   - SEO básico
   - Validación W3C
   - Código semántico

### Módulo 3: Avanzado

6. **Casos reales**
   - Estructuras de sitios profesionales
   - Patrones de diseño
   - Microdatos y Schema.org
   - Open Graph

7. **Proyecto final**
   - Sitio web completo y responsive
   - Optimizado para SEO
   - Accesible y válido

---

## 🗂️ Estructura del Proyecto

```
Practica-Flujograma/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos del sitio
├── js/
│   └── main.js         # JavaScript del sitio
└── README.md
```

---

## 🚀 Cómo Usar este Proyecto

### Opción 1: Navegar el Sitio Web

1. Abre `index.html` en tu navegador
2. Navega por las secciones del curso
3. Haz clic en los temas para ver la documentación detallada

### Opción 2: Ejecutar los Ejemplos

1. Crea un archivo .html
2. Copia los ejemplos de código
3. Abre el archivo en tu navegador

### Requisitos

- Navegador web moderno (Chrome, Firefox, Edge)
- Editor de código (VS Code recomendado)
- Conexión a internet para recursos externos

---

## 📝 Ejemplos Rápidos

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
    <h1>Hola Mundo</h1>
</body>
</html>
```

### Elementos Semánticos

```html
<header>
    <nav>
        <ul>
            <li><a href="#inicio">Inicio</a></li>
            <li><a href="#about">Nosotros</a></li>
        </ul>
    </nav>
</header>
<main>
    <article>
        <h2>Título del artículo</h2>
        <p>Contenido del artículo...</p>
    </article>
    <aside>
        <h3>Contenido relacionado</h3>
    </aside>
</main>
<footer>
    <p>&copy; 2026 Mi Sitio</p>
</footer>
```

### Formulario HTML5

```html
<form action="/submit" method="POST">
    <label for="email">Email:</label>
    <input type="email" id="email" required>
    
    <label for="fecha">Fecha:</label>
    <input type="date" id="fecha">
    
    <label for="rango">Rango:</label>
    <input type="range" min="1" max="10">
    
    <button type="submit">Enviar</button>
</form>
```

### Multimedia

```html
<video controls width="640">
    <source src="video.mp4" type="video/mp4">
    <track src="subtitles.vtt" kind="subtitles">
    Tu navegador no soporta video.
</video>

<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    Tu navegador no soporta audio.
</audio>
```

---

## 🎓 Metodología de Aprendizaje

### 1. Leer la Teoría
Cada tema comienza con una explicación clara del concepto.

### 2. Ver Ejemplos
Los ejemplos de código muestran la aplicación práctica.

### 3. Practicar
Los ejercicios te permiten aplicar lo aprendido.

### 4. Experimentar
Modifica los ejemplos para entender cómo funcionan.

---

## 🔧 Herramientas Esenciales

### Editores de Código

- **VS Code** - Editor gratuito de Microsoft
- **Sublime Text** - Editor ligero y rápido
- **Atom** - Editor hackeable

### Extensiones Recomendadas

- **Live Server** - Servidor local con recarga automática
- **Prettier** - Formateador de código
- **HTMLHint** - Validador de HTML

### Validadores

- **W3C Validator** - Validación oficial
- **Lighthouse** - Auditoría de calidad web

---

## 📖 Recursos Adicionales

### Documentación Oficial

- [MDN Web Docs - HTML](https://developer.mozilla.org/es/docs/Web/HTML)
- [W3C HTML5 Spec](https://www.w3.org/TR/html5/)
- [HTML5 Rocks](https://www.html5rocks.com/)

### Herramientas Recomendadas

- **Can I Use** - Compatibilidad de características
- **CodePen** - Editor en línea
- **JSFiddle** - Prototipado rápido

### Comunidades

- [Stack Overflow - HTML](https://stackoverflow.com/questions/tagged/html)
- [Reddit r/webdev](https://www.reddit.com/r/webdev/)
- [Dev.to](https://dev.to/t/html)

---

## 💡 Consejos para Principiantes

1. **Aprende semántica**: Usa las etiquetas correctas para el contenido correcto.
2. **Valida tu código**: Usa el validador del W3C regularmente.
3. **Piensa en accesibilidad**: Todos deben poder usar tu sitio.
4. **Mantén el código limpio**: Indentación y organización importan.
5. **Practica constantemente**: Crea pequeños proyectos regularmente.

---

## ⚠️ Mejores Prácticas

### Accesibilidad

- Usa atributos `alt` en imágenes
- Implementa ARIA labels cuando sea necesario
- Asegura contraste de colores adecuado

### SEO

- Usa etiquetas heading jerárquicamente
- Implementa meta descripciones
- Usa URLs semánticas

### Rendimiento

- Minimiza el HTML
- Usa lazy loading para imágenes
- Comprime recursos

---

## 🧪 Ejercicios Prácticos

### Nivel Básico

1. Crea una página personal simple
2. Agrega una lista de tus hobbies
3. Inserta imágenes y enlaces

### Nivel Intermedio

1. Crea un formulario de contacto completo
2. Implementa una tabla de datos
3. Agrega video y audio

### Nivel Avanzado

1. Crea un sitio web semántico completo
2. Implementa Schema.org markup
3. Optimiza para accesibilidad WCAG

---

## 👨‍💻 Desarrollado por Isaac Esteban Haro Torres

**Ingeniero en Sistemas · Full Stack · Automatización · Data**

- 📧 Email: zackharo1@gmail.com
- 📱 WhatsApp: 098805517
- 💻 GitHub: https://github.com/ieharo1
- 🌐 Portafolio: https://ieharo1.github.io/portafolio-isaac.haro/

---

© 2026 Isaac Esteban Haro Torres - Todos los derechos reservados.
