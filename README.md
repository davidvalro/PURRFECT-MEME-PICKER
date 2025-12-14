# 🐾 Purrfect Meme Picker (Vanilla JavaScript)

## 🐱 Aplicación de Selección de Imágenes y GIFs basada en Emociones

### 📝 Descripción del Proyecto

**Purrfect Meme Picker** es una aplicación interactiva que permite a los usuarios seleccionar un GIF o una imagen de gato que coincida con su estado de ánimo actual.

Este proyecto fue desarrollado íntegramente con **JavaScript Vanilla, HTML y CSS**, y sirve como una sólida demostración de habilidades fundamentales en el desarrollo frontend, incluyendo:

1.  **Manipulación Directa del DOM:** Gestionar y renderizar elementos de la interfaz de usuario (UI) sin depender de librerías como React o Vue.
2.  **Manejo de Eventos (Delegación):** Capturar interacciones del usuario (clics en botones, selección de *radio buttons* y *checkboxes*).
3.  **Filtrado de Datos Complejos:** Implementar lógica para filtrar una lista de objetos (`catsData`) por múltiples criterios (etiquetas de emoción y tipo de archivo, GIF o estático).
4.  **Generación Dinámica de UI:** Crear dinámicamente los *radio buttons* de emociones basados en los datos disponibles.

---

### 🌟 Funcionalidades y Habilidades Técnicas

| Característica | Descripción y Tecnología Clave | Archivos Clave |
| :--- | :--- | :--- |
| **Lógica Central** | Toda la interactividad (filtrado, selección aleatoria, renderizado) se maneja con **JavaScript Vanilla** puro. | `index.js` |
| **Filtrado Múltiple** | Permite filtrar el contenido por una **Emoción Seleccionada** y opcionalmente restringir los resultados a solo **GIFs**. | `index.js` |
| **Generación Dinámica** | La lista de emociones se extrae y renderiza automáticamente en la UI, asegurando que la aplicación sea escalable al añadir nuevos datos. | `index.js` |
| **Manejo de Eventos** | Uso de *event listeners* para la gestión de clics y cambios de opción (`change`), incluyendo una función para resaltar visualmente la opción seleccionada. | `index.js`, `index.css` |
| **UX y Modal** | Implementación de una ventana modal (`meme-modal`) para mostrar la imagen o GIF seleccionado, centrando la atención del usuario en el resultado. | `index.js`, `index.html` |

---

### 💻 Stack Tecnológico

* **Lenguajes de Programación:** JavaScript (Vanilla), HTML5, CSS3
* **Gestión de Datos:** Estructura de datos `Array of Objects` (JSON-like) en `data.js`.
* **Servidor/Bundler:** Vite (utilizado para el entorno de desarrollo y gestión de dependencias mínimas).

---

### 🚀 Cómo Empezar (Guía de Ejecución Local)

Para clonar y ejecutar el proyecto en tu máquina, sigue estos sencillos pasos:

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://docs.github.com/es/repositories/creating-and-managing-repositories/quickstart-for-repositories](https://docs.github.com/es/repositories/creating-and-managing-repositories/quickstart-for-repositories)
    cd Purrfect-Meme-Picker
    ```
2.  **Instalar dependencias:**
    ```bash
    npm install
    ```
3.  **Iniciar la aplicación** en el servidor de desarrollo local (Vite):
    ```bash
    npm start
    # o npm run dev
    ```

---

### 👨‍💻 Nota del Desarrollador (Consolidación de Fundamentos)

Este proyecto fue crucial para afianzar el control directo sobre el **Document Object Model (DOM)**. A diferencia de las librerías modernas, donde el framework maneja el renderizado, aquí se utiliza la manipulación directa para crear la experiencia de usuario. Demuestra la capacidad de organizar una aplicación dinámica, gestionar la lógica de datos complejos y diseñar una interfaz de usuario completamente funcional utilizando únicamente las herramientas fundamentales del desarrollo web.