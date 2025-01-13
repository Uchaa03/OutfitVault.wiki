Scrum es un marco de trabajo que divide el desarrollo en ciclos conocidos como sprints, con esta metodología trabajaremos en el proyecto para poder desarrollar nuestra idea de proyecto de forma organizada.

## Roles en SCRUM
La asignaciones de los roles será la siguiente:
* **Scrum Master:** Adrián Ucha.
* **Product Owner:** Pablo Barrera.
* **Developers:** Adrián Ucha, Pablo Barrera y Maurice Darner.

Una vez organizados ya los roles procedemos a que el **Product Owner** realice las planificaciones de los spritns.

***

# Planificación Refinada de Sprints (Dividido en 3) con APIs ChatGPT y Moondream2 y Diseño del Proceso

---

## **Consejos para la Planificación de Sprints (Ajustados con APIs y Diseño):**

1. **Incorporar el diseño como paso inicial en cada sprint:**
    - Crear wireframes o bocetos de baja fidelidad para definir la estructura de las páginas.
    - Transformar wireframes en mockups interactivos para validar flujos de usuario antes del desarrollo.
    - Ajustar mockups con retroalimentación para evitar errores de diseño en fases avanzadas.

2. **Identificar funcionalidades críticas que dependan de las APIs:**
    - La generación de atuendos usa **Moondream2** para procesar imágenes y características de prendas.
    - **ChatGPT API** genera descripciones y recomendaciones en base a prompts del usuario.

3. **Definir los pasos de integración:**
    - Configurar las conexiones a las APIs en el backend desde el principio.
    - Asegurarse de que las respuestas de las APIs se procesen correctamente antes de integrarlas en el frontend.

4. **Planificar pruebas exhaustivas:**
    - Validar la respuesta y los tiempos de las APIs en entornos controlados antes de la integración.
    - Probar las funcionalidades dependientes de estas APIs al final de cada sprint.

5. **Mantener modularidad en el código:**
    - Aislar la lógica de integración de las APIs para facilitar la depuración o actualizaciones futuras.

---

# Sprint 1: Configuración Inicial y Digitalización del Armario (Dividido en Issues)

## **Diseño del Proceso**

### **Wireframes**
- **Crear wireframes para la página de inicio (login/registro):** 2 horas.
- **Crear wireframes para la interfaz de subir fotos:** 2 horas.

### **Mockups**
- **Diseñar mockups para la página de inicio:** 3 horas.
- **Diseñar mockups para la página de subir fotos:** 3 horas.

### **Prototipo Navegable**
- **Crear un prototipo básico que permita navegar entre las páginas diseñadas:** 4 horas.

---

## **Establecer el Entorno Base**

### **Configuración Inicial**
- **Configurar el servidor Express y MongoDB:** 3 horas.
- **Configurar la aplicación React con dependencias básicas:** 3 horas.
- **Integrar Firebase para login/registro:** 4 horas.

### **Conexiones con APIs**
- **Configurar claves y conexiones iniciales para Moondream2 en el backend:** 3 horas.
- **Configurar claves y conexiones iniciales para ChatGPT en el backend:** 3 horas.

---

## **Digitalización Básica del Armario**

### **Frontend**
- **Crear página inicial con formulario para subir fotos:** 4 horas.
- **Diseñar y conectar el componente para previsualizar imágenes subidas:** 4 horas.

### **Backend**
- **Crear endpoint para procesar imágenes con Moondream2:** 6 horas.
    - Subir imágenes y recibir respuesta.
    - Eliminar fondo automáticamente.
    - Detectar atributos básicos como tipo de prenda, color, estilo.

### **Base de Datos**
- **Diseñar esquema inicial para prendas:** 3 horas.
- **Implementar almacenamiento de datos procesados por Moondream2:** 3 horas.

---

## **Lista Resumida de Issues con Estimaciones**

1. Crear wireframes para login/registro (2h)
2. Crear wireframes para subir fotos (2h)
3. Diseñar mockups para login/registro (3h)
4. Diseñar mockups para subir fotos (3h)
5. Crear prototipo navegable básico (4h)
6. Configurar servidor Express y MongoDB (3h)
7. Configurar aplicación React con dependencias básicas (3h)
8. Integrar Firebase para login/registro (4h)
9. Configurar claves y conexión de Moondream2 en backend (3h)
10. Configurar claves y conexión de ChatGPT en backend (3h)
11. Crear página inicial para subir fotos (4h)
12. Diseñar componente para previsualizar imágenes (4h)
13. Crear endpoint para procesar imágenes con Moondream2 (6h)
14. Diseñar esquema inicial para prendas (3h)
15. Implementar almacenamiento en base de datos para prendas (3h)

---

# Sprint 2: Organización de Prendas y Página de Inventario (Dividido en Issues)

## **Diseño del Proceso**

### **Wireframes**
- **Crear wireframes para la página de inventario:** 2 horas.
- **Crear wireframes para la interfaz de edición de prendas:** 2 horas.

### **Mockups**
- **Diseñar mockups detallados para la página de inventario:** 3 horas.
- **Diseñar mockups para la edición de prendas:** 3 horas.

### **Prototipo Navegable**
- **Crear un prototipo básico que permita probar el flujo entre inventario y edición de prendas:** 4 horas.

---

## **Organización Automática de Prendas**

### **Frontend**
- **Desarrollar la página de inventario con clasificación automática de prendas:** 6 horas.
- **Implementar filtros y opciones de búsqueda:** 4 horas.

### **Backend**
- **Configurar endpoints para crear, almacenar y comprobar la existencia de usuarios:** 4 horas.
- **Proteger información sensible de la base de datos:** 3 horas.
- **Crear endpoints para filtrar por categoria de ropa (SUPERIOR, CAMISETA,PANTALON,ZAPATOS,ACCESORIOS):** 2 horas.

### **Base de Datos**
- **Crear estructura de usuarios y almacenamiento de sus correspondientes ropas:** 1 hora.

---

## **Interacción con ChatGPT**

### **Generación de Descripciones**
- **Crear un endpoint para enviar datos de prendas a ChatGPT:** 4 horas.
- **Implementar lógica para guardar y recuperar ropas:** 3 horas.

### **Edición de Descripciones**
- **Desarrollar una interfaz para que los usuarios puedan editar o aceptar descripciones:** 4 horas.

---

## **Lista Resumida de Issues con Estimaciones**

1. Crear wireframes para la página de inventario (2h)
2. Crear wireframes para la interfaz de edición de prendas (2h)
3. Diseñar mockups detallados para la página de inventario (3h)
4. Diseñar mockups para la edición de prendas (3h)
5. Crear un prototipo básico que permita probar el flujo entre inventario y edición de prendas (4h)
6. Desarrollar la página de inventario con clasificación automática de prendas (6h)
7. Implementar filtros y opciones de búsqueda en la página de inventario (4h)
8. Desarrollar una interfaz para edición/aceptación de descripciones generadas (4h)
9. Configurar lógica de filtros en backend (4h)
10. Configurar endpoints para crear, almacenar y comprobar la existencia de usuarios (4h)
11. Proteger información sensible de la base de datos (3h)
12. Crear endpoints para filtrar por categoría de ropa (2h)
13. Crear un endpoint para enviar datos de prendas a ChatGPT (4h)
14. Implementar lógica para guardar y recuperar descripciones generadas (3h)

---

# Sprint 3: Generación de Atuendos y Funcionalidades Avanzadas (Dividido en Issues)

## **Diseño del Proceso**

### **Wireframes**
- **Crear wireframes para la página de generación de atuendos:** 3 horas.
- **Crear wireframes para la función "Buscar Match":** 2 horas.
- **Crear wireframes para el planificador de atuendos:** 2 horas.

### **Mockups**
- **Diseñar mockups interactivos para generación de atuendos:** 4 horas.
- **Diseñar mockups para "Buscar Match":** 3 horas.
- **Diseñar mockups para el planificador de atuendos:** 3 horas.

### **Prototipo Navegable**
- **Crear un prototipo básico que conecte generación de atuendos, "Buscar Match" y el planificador:** 5 horas.

---

## **Generación de Atuendos**

### **Frontend**
- **Desarrollar interfaz para prompts y mostrar sugerencias de atuendos:** 6 horas.

### **Backend**
- **Integrar Moondream2 y ChatGPT para generar atuendos:** 8 horas.

### **Base de Datos**
- **Implementar almacenamiento de atuendos generados en colecciones personalizadas:** 3 horas.

---

## **Función "Buscar Match"**

### **Frontend**
- **Desarrollar herramienta que permita seleccionar una prenda y obtener combinaciones:** 5 horas.

### **Backend**
- **Crear endpoint para generar combinaciones basadas en una prenda específica:** 5 horas.

---

## **Planificador de Atuendos**

### **Frontend**
- **Diseñar e implementar un calendario interactivo para programar atuendos:** 6 horas.

### **Backend**
- **Crear lógica para asociar atuendos con fechas específicas:** 4 horas.

---

## **Lista Resumida de Issues con Estimaciones**

1. Crear wireframes para generación de atuendos (3h)
2. Crear wireframes para "Buscar Match" (2h)
3. Crear wireframes para planificador de atuendos (2h)
4. Diseñar mockups interactivos para generación de atuendos (4h)
5. Diseñar mockups para "Buscar Match" (3h)
6. Diseñar mockups para el planificador de atuendos (3h)
7. Crear prototipo navegable para generación, "Buscar Match" y planificador (5h)
8. Desarrollar interfaz de prompts y sugerencias de atuendos (6h)
9. Integrar Moondream2 y ChatGPT para generación de atuendos (8h)
10. Implementar almacenamiento de atuendos en colecciones (3h)
11. Desarrollar herramienta para "Buscar Match" (5h)
12. Crear endpoint para combinaciones basadas en una prenda específica (5h)
13. Diseñar e implementar calendario interactivo (6h)
14. Crear lógica para asociar atuendos con fechas específicas (4h)

