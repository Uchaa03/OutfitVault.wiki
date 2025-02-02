# Arquitectura y Decisiones Técnicas de OutfitVault

En este proyecto, el backend ha sido desarrollado utilizando **Express** como servidor y **MongoDB** como base de datos. A continuación, se describen las principales características y herramientas utilizadas para gestionar los datos y la comunicación entre el frontend y el servidor.

## BACKEND

El backend se encarga de gestionar las peticiones del frontend y de interactuar con la base de datos para almacenar y recuperar los datos de los usuarios y sus prendas. A través de un sistema de autenticación seguro y una estructura eficiente para la gestión de prendas, se garantiza una experiencia de usuario fluida.

### Estructura de la Base de Datos

- **Usuarios**: Los usuarios se almacenan en la base de datos con información como **nombre**, **correo electrónico** y **contraseña**. La contraseña se almacena de manera encriptada utilizando **bcrypt** para asegurar que los datos sensibles no se guarden de forma directa.
- **Prendas**: Cada usuario tiene un array donde se almacenan sus prendas, clasificadas según categorías como **camisas**, **pantalones**, **zapatos**, etc. Las prendas se almacenan con información relevante, como la descripción generada por el modelo Moondream y el JSON generado por el modelo Gemini 1.5.

### Autenticación y Seguridad

El sistema de autenticación utiliza **JSON Web Tokens (JWT)** para manejar la sesión de los usuarios de manera segura. Los tokens JWT permiten verificar la identidad del usuario y gestionar su sesión de forma eficiente.

- **bcrypt**: Se utiliza para encriptar las contraseñas de los usuarios antes de almacenarlas en la base de datos. Esto asegura que, incluso si alguien accede a la base de datos, las contraseñas no sean legibles.
- **JWT**: Los tokens JWT se emiten una vez el usuario se autentica y se utilizan para verificar que las peticiones al backend son realizadas por un usuario autenticado.

### Comunicación con el Frontend

El backend y el frontend se comunican a través de peticiones HTTP utilizando **Axios**. Axios facilita la realización de peticiones asincrónicas desde el frontend y garantiza que los datos sean enviados y recibidos correctamente.

### Controladores y Middleware

- **Controladores**: Se utilizan controladores para manejar la lógica de negocio y conectar los datos recibidos desde el frontend con la base de datos. Los controladores se encargan de recibir las peticiones y devolver respuestas adecuadas al cliente.
  
- **Middleware**: Los archivos middleware son funciones intermedias que permiten realizar tareas adicionales antes de que una solicitud llegue a los controladores. Por ejemplo, se utilizan middleware para registrar las peticiones en la consola y para encriptar datos sensibles, como las contraseñas.

## Almacenamiento de Imágenes

Las imágenes que los usuarios suben no se almacenan en la base de datos de **MongoDB**, ya que MongoDB tiene un límite de almacenamiento de 512MB. En lugar de eso, las imágenes se suben a **Cloudinary**, un servicio de almacenamiento en la nube especializado en gestionar imágenes y videos. 

Utilizamos la **API de Cloudinary** para subir las imágenes y obtener las URLs necesarias para almacenarlas en la base de datos, sin sobrecargar la base de datos de MongoDB con archivos grandes.

### Proceso de Subida de Imágenes:
1. El usuario sube una imagen a la aplicación.
2. La imagen se envía a **Cloudinary** mediante la API.
3. Cloudinary procesa la imagen y devuelve una URL.
4. La URL de la imagen se almacena en la base de datos junto con el resto de información de la prenda y asociada a esta misma.

## Integración con Modelos de IA

El proyecto utiliza dos modelos de Inteligencia Artificial para generar y procesar descripciones de prendas basadas en imágenes:

- **Moondream**: Este modelo genera una descripción a partir de la imagen que el usuario ha subido. La descripción generada describe la prenda y sus características (por ejemplo, tipo de ropa, color, estilo, etc.).

- **Gemini 1.5**: Una vez que Moondream genera la descripción, el modelo **Gemini 1.5** toma esa descripción y valida si es adecuada para ser almacenada como una prenda en la base de datos. Gemini 1.5 crea un JSON con los detalles de la prenda y la almacena en la base de datos si la descripción es válida.

Originalmente ibamos a utilizar la API de OpenAI pero esta cambió recientemente a un modelo completamente de pago. Por tanto utilizamos la API de Gemini 1.5 que tiene uso gratuito.

### Flujo de Datos con IA:
1. El usuario sube una imagen de una prenda.
2. **Moondream** genera una descripción de la prenda basada en la imagen.
3. **Gemini 1.5** evalúa la descripción generada por Moondream y decide si es válida para ser almacenada.
4. Si la descripción es válida, **Gemini 1.5** genera un JSON con la información detallada de la prenda y lo almacena en la base de datos del usuario.

Este sistema permite automatizar la creación de prendas y asegurar que los datos almacenados sean coherentes y relevantes.

## Herramientas Utilizadas

A continuación se detallan las herramientas y tecnologías utilizadas en el backend:

- **Express**: Framework para Node.js que facilita la creación de servidores y la gestión de rutas y peticiones HTTP.
- **MongoDB**: Base de datos NoSQL para almacenar los datos de los usuarios y sus prendas.
- **Mongoose**: Biblioteca de modelado de objetos para MongoDB, que facilita la interacción con la base de datos.
- **Axios**: Cliente HTTP utilizado para hacer peticiones al backend desde el frontend.
- **bcrypt**: Biblioteca para encriptar contraseñas antes de almacenarlas en la base de datos.
- **JWT (JSON Web Tokens)**: Tecnología utilizada para manejar la autenticación y las sesiones de usuario.
- **Cloudinary**: Servicio de almacenamiento en la nube para manejar y almacenar imágenes subidas por los usuarios.
- **Moondream**: Modelo de IA utilizado para generar descripciones de las prendas a partir de las imágenes.
- **Gemini 1.5**: Modelo de IA utilizado para validar las descripciones generadas y almacenar la información de las prendas.

# FRONTEND

El frontend de **OutfitVault** está construido utilizando una arquitectura moderna basada en **React**, con componentes funcionales y hooks (tanto personalizados como integrados) para gestionar el estado, los efectos secundarios y el comportamiento de la interfaz de usuario. A continuación, se detallan las principales decisiones técnicas y herramientas utilizadas en el proyecto.

## Arquitectura

La aplicación utiliza **React** como biblioteca principal para construir la interfaz de usuario. Utiliza componentes funcionales, lo que facilita la reutilización de código y la creación de una UI modular. Además, se aprovechan los hooks de React para gestionar el estado y los efectos secundarios de manera eficiente.

## Tecnologías Principales

El proyecto está desarrollado utilizando las siguientes tecnologías clave:

- **React**: Para la creación de la interfaz de usuario con componentes funcionales y hooks.
- **React Router DOM**: Para la navegación entre diferentes vistas y rutas dentro de la aplicación.
- **Zustand**: Para la gestión del estado global de la aplicación.
- **Axios**: Para la comunicación con la API y el backend.
- **Formik + Yup**: Para la gestión y validación de formularios.
- **SASS**: Para la estilización de la interfaz.

## Decisiones Clave de Arquitectura

### Estructura de Componentes

La aplicación está basada en una estructura modular de componentes funcionales en React. Cada componente tiene una responsabilidad clara y puede ser reutilizado en diferentes partes de la aplicación para mejorar la mantenibilidad y escalabilidad.

### Gestión del Estado

La gestión del estado global se realiza con **Zustand**, que permite mantener la aplicación sencilla y modular. Se utiliza para manejar el estado relacionado con la autenticación, el tema (modo oscuro / claro), y otras configuraciones globales.

- **Estado Global**: Utilizamos **Zustand** para manejar el estado global como la autenticación de usuarios, el tema (modo oscuro) y otros estados compartidos.
- **Estado Local**: Para estados específicos dentro de los componentes, utilizamos los hooks nativos de **React** como `useState` y `useEffect`.
- **Hooks Personalizados**: Se crean hooks personalizados para compartir lógica de estado reutilizable entre componentes.
- **Contexto**: Para la autenticación del usuario, se implementa un contexto que facilita el manejo del estado de autenticación en toda la aplicación.

### Estilo y Diseño

El estilo de la aplicación se maneja mediante **SASS**, utilizando módulos SASS para un estilo modular y reutilizable. Se sigue la metodología **BEM** (Block, Element, Modifier) para nombrar las clases y asegurar una estructura clara y consistente.

- **Soporte para temas**: La aplicación soporta temas claro y oscuro, permitiendo al usuario cambiar entre ambos.
- **Diseño Responsivo**: La aplicación es funcional tanto en dispositivos móviles, tablets y ordenadores.
- **Animaciones y Transiciones**: Se utilizan transiciones CSS y animaciones suaves para mejorar la experiencia de usuario.

### Optimización del Rendimiento

Se implementan varias técnicas para mejorar el rendimiento de la aplicación, tales como:

- **Lazy Loading**: Se cargan de manera diferida los componentes de las rutas para mejorar la velocidad de carga inicial de la aplicación.
- **Optimización de Imágenes**: Las imágenes subidas por los usuarios son optimizadas y almacenadas en un servicio de almacenamiento en la nube para reducir el tiempo de carga.
- **useMemo/useCallback**: Se utilizan estos hooks para evitar cálculos innecesarios y mejorar el rendimiento de operaciones costosas.
- **Llamadas API con debounce**: Para evitar solicitudes innecesarias, se implementa un sistema de "debounce" en las llamadas a la API.

### Seguridad y Manejo de Errores

La aplicación utiliza varios mecanismos de seguridad y manejo de errores para garantizar una experiencia de usuario robusta:

- **Autenticación Basada en Tokens**: Los usuarios se autentican mediante tokens JWT, que se gestionan a través de los headers de las solicitudes API.
- **Rutas Protegidas**: Algunas rutas solo son accesibles para usuarios autenticados, lo que garantiza que los datos privados estén protegidos.
- **Manejo Centralizado de Errores**: Se implementa un manejo centralizado de errores para capturar y mostrar mensajes de error adecuados a los usuarios.
- **Validación de Formularios**: Los formularios están protegidos por validación utilizando **Yup** para garantizar que los datos introducidos sean correctos antes de enviarlos.

### Accesibilidad

Se prioriza la accesibilidad en el diseño y funcionalidad de la aplicación:

- **Atributos ARIA**: Se han añadido atributos ARIA a los componentes interactivos para mejorar la accesibilidad.
- **Soporte de Navegación por Teclado**: Todos los componentes interactivos son navegables utilizando el teclado.
- **Gestión del Enfoque**: El enfoque visual en los elementos interactivos se gestiona adecuadamente para que los usuarios puedan navegar cómodamente.
- **Compatibilidad con Lectores de Pantalla**: La aplicación está diseñada para ser completamente accesible para personas con discapacidades visuales que usen lectores de pantalla.

## Características Principales

- **Alternancia de Tema Claro/Oscuro**: Los usuarios pueden cambiar entre un tema claro y oscuro según sus preferencias.
- **Diseño Responsivo**: La interfaz se adapta a diferentes tamaños de pantalla, garantizando una experiencia de usuario consistente en dispositivos móviles, tabletas y escritorios.
- **Carga y Vista Previa de Imágenes**: Los usuarios pueden cargar imágenes de sus prendas y ver una vista previa antes de almacenarlas.
- **Validación de Formularios en el Lado del Cliente**: Los formularios de registro e inicio de sesión están validados en el lado del cliente utilizando **Formik** y **Yup**.
- **Animaciones y Transiciones Suaves**: Se han implementado animaciones suaves y transiciones para mejorar la experiencia visual del usuario al interactuar con la aplicación.

## Herramientas y Dependencias

El proyecto utiliza las siguientes herramientas y dependencias principales:

- **React**: La biblioteca principal para la construcción de la interfaz de usuario.
- **React Router DOM**: Para gestionar las rutas y la navegación entre páginas.
- **Zustand**: Para la gestión del estado global de la aplicación.
- **Axios**: Para la comunicación con la API y el backend.
- **Formik**: Para la gestión de formularios de manera eficiente.
- **Yup**: Para la validación de formularios, trabajando en conjunto con **Formik**.
- **SASS**: Para la estilización modular de la interfaz de usuario.
- **dotenv**: Para la gestión de variables de entorno y configuración sensible, como las claves de API.
