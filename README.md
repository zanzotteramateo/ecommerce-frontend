# 💻 Ecommerce Frontend - Tienda Tecnológica

Este repositorio contiene la interfaz de usuario para la plataforma de comercio electrónico de productos tecnológicos. Está diseñada para ofrecer una experiencia fluida e interactiva, gestionando el estado global de la aplicación y consumiendo los datos de nuestra API RESTful.

## 🚀 Tecnologías Utilizadas

* **Librería Principal:** React
* **Manejo de Estado:** Redux
* **Peticiones HTTP:** Axios / Fetch API
* **Estilos:** [Completar con lo que hayas usado: ej. CSS puro, Tailwind, Bootstrap, etc.]

## ✨ Características Principales

* Visualización dinámica del catálogo de productos tecnológicos.
* Gestión centralizada del estado del carrito de compras mediante Redux.
* Formularios de registro e inicio de sesión integrados con la autenticación JWT del servidor.
* Componentes reutilizables (hooks como `useState` y `useEffect`).

## 🛠️ Cómo ejecutar el proyecto localmente

Sigue estos pasos para levantar la interfaz en tu entorno local:

1. **Clonar el repositorio:**
```bash
   git clone [https://github.com/zanzotteramateo/ecommerce-frontend.git](https://github.com/zanzotteramateo/ecommerce-frontend.git)
```
2. **Instalar las dependencias:**
   *Abre una terminal en la carpeta raíz del proyecto (donde se encuentra el archivo package.json) y ejecuta: npm install

3. **Configurar la conexión a la API:**
  *Asegúrate de tener el backend en ejecución localmente. Verifica que tus peticiones HTTP apunten a la URL base correcta de la API (usualmente   http://localhost:8080).

4. **Ejecutar la aplicación:**
   * Inicia el servidor de desarrollo con el siguiente comando: npm start
     (Nota: Si inicializaste el proyecto con Vite, utiliza npm run dev).
   * La aplicación se abrirá automáticamente en tu navegador en http://localhost:3000 o en el puerto indicado por la terminal.

## 🔌 Repositorio del Backend

Toda la lógica de negocio, base de datos MySQL y seguridad con JWT se encuentra manejada del lado del servidor. Puedes ver el código fuente y las instrucciones de ejecución aquí: https://github.com/zanzotteramateo/ecommerce_backend
