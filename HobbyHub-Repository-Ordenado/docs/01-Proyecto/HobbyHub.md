# HobbyHub — Memoria del Proyecto

## Justificación de la idea

La justificación de esta aplicación web surge a partir de la necesidad de facilitar la comunicación y la creación de lazos de amistad entre personas que compartan intereses similares. En la sociedad actual, muchas personas presentan dificultades para relacionarse y encontrar espacios adecuados para conocer a otras personas con afinidades comunes.

### ¿Cómo?

Nuestra propuesta consiste en una plataforma en la que cada usuario tendrá un perfil con una foto y una breve descripción personal. Para evitar que los resultados sean demasiado amplios o poco relevantes, se realizará un pequeño cuestionario inicial con preguntas sobre gustos e intereses. De esta forma, la aplicación mostrará perfiles con mayor afinidad, favoreciendo la conexión entre personas con características y preferencias similares.

### Objetivos

El objetivo principal es facilitar el encuentro entre personas con intereses comunes, promoviendo la socialización y la creación de relaciones personales basadas en gustos compartidos. Así, los usuarios podrán conocer a otras personas, compartir actividades y pasar tiempo con personas con las que tengan mayor afinidad.

### Público objetivo

Este proyecto está dirigido principalmente a los jóvenes, ya que son un colectivo especialmente activo en la búsqueda de nuevas formas de socialización y relación con otras personas. La aplicación resulta especialmente útil para aquellos que desean ampliar su círculo social y conocer a personas con intereses similares en un entorno digital.

---

## Módulos implicados

Los módulos que consideramos necesarios para el desarrollo de este proyecto son los siguientes:

* **Seguridad:** para proteger la información personal de los usuarios y garantizar la privacidad de los datos.
* **Desarrollo web:** para estudiar y aplicar los conocimientos necesarios en la creación de una aplicación web funcional.
* **Servicios de red:** para establecer la conexión necesaria entre los distintos servicios del sistema.
* **Sistemas operativos:** para configurar el servidor y el equipo de prueba necesario para el correcto funcionamiento de la aplicación.

## Materiales y recursos

* **Materiales:** Físicos y Lógicos.
* **Recursos:** Miro, herramientas de IA.

---

## Índice académico del proyecto

Proyecto académico desarrollado por el grupo de **SMX 2** (**Asier**, **Eric** y **Xavi**).

### 1. Introducción — ¿Qué estamos haciendo?
* **Progreso:** Definir la idea principal del proyecto, su objetivo y la finalidad del sistema.
* **Descripción del avance:** Se está planteando la propuesta general de HobbyHub y el contexto de uso dentro del entorno académico.
* **Planteamiento del proyecto:** Durante los primeros días, hemos estado formándonos, creando este GitHub y también nuestro Trello.

### 2. Briefing de ideas
* **Progreso:** Recoger ideas relevantes y seleccionar la propuesta más viable.
* **Descripción del avance:** Se está trabajando en la línea principal del proyecto y en la concreción de la idea base.

### 3. Arquitectura del software
* **Progreso:** Definir módulos, componentes, dependencias y organización del sistema.
* **Descripción del avance:** Documentado en [`02-Arquitectura/Arquitectura-A4.md`](../02-Arquitectura/Arquitectura-A4.md).

### 4. Tecnologías a utilizar
* **Progreso:** Identificar herramientas, lenguajes y soluciones técnicas adecuadas para el proyecto.
* **Descripción del avance:** Se han definido las tecnologías de virtualización, red y desarrollo web.

### 5. Red
* **Progreso:** Analizar la infraestructura de red y definir su estructura.
  * **a) Diagrama de la red:** Representación de la estructura de la red, dispositivos conectados, conexiones y distribución de servicios.
  * **b) Mapa físico:** Disposición física de los equipos y dispositivos de la infraestructura.
  * **c) Mapa lógico:** Organización lógica de la red, relación entre servicios, equipos y protocolos utilizados (ver carpeta [`A5-DNS`](../../A5-DNS/)).

### 6. Web
* **Progreso:** Definir la estructura, contenido y funcionalidad de la interfaz web.

#### a) Diseño
* **07/10/2026:** Discusión y conversación acerca de diseño de mockup.
* **13/10/2026:** Progreso acerca del wireframe inicial.
* **15/10/2026:** Avance considerable sobre la visualización de la aplicación web y definición del wireframe.

#### b) Mockup y Guía de Estilo
* **21/10/2026:** Inicio del mockup tras corregir errores del wireframe y selección de paletas de colores.
* **22/10/2026:** Definición de paleta cromática y tipografía (**Roobert**).
* **27/10/2026:** Recopilación de documentación y retoques finales del mockup.

##### Tipografía
* **Fuente principal:** `Roobert`

##### Paleta de colores

**Verdes de Marca**
* `#052e16`, `#14532d`, `#15803d`: Tonos del degradado principal.
* `#16a34a`: Inicio del degradado del titular de la portada.
* `#22c55e`: Verde vivo (solo en *hover*).
* `#4ade80`: Acento para enlaces, *checks*, bordes activos e interruptores.
* `#1a3324`: Fondo de botones `"‹ Volver"`, chips y elementos activos.
* `#263a2e`: Tarjeta seleccionada.
* `#3d6b4c`: Borde en *hover* de las tarjetas.
* `#dcfce7`: Texto sobre el degradado.

**Fondos Oscuros**
* `#23262e`: Fondo general.
* `#1b1d23`: Paneles laterales.
* `#16181d` y `#15171c`: Barras laterales de navegación.
* `#2a2d35`: Ventanas modales (con capa oscura semitransparente detrás).
* `#262931`: Iconos inactivos.
* `#30343e`: Tarjetas, *inputs* y botones suaves.
* `#3a3e49`: Opción neutra de un menú.

**Bordes y Estados Apagados**
* `#2b2e36`, `#343843`, `#3d424d`: Divisores y bordes.
* `#4b525d`: Interruptor apagado y botón deshabilitado.
* `#5a606c`: Borde de los *checkbox*.

**Texto**
* `#ffffff`: Títulos.
* `#e6eaf0` y `#d6dce4`: Texto principal.
* `#b4bcc8` y `#c8cfd8`: Texto secundario.
* `#929aa8` y `#8e96a3`: Etiquetas y *placeholders*.

**Acciones Destructivas** *(Borrar cuenta, Bloquear, Denunciar y Eliminar canal)*
* `#ff6464`: Rojo principal.
* `#ff9a9a`: Texto rojo claro.
* `#3d2328`, `#4a2228`, `#3a1f22`: Fondos rojos oscuros.
* `#2a0b0b`: Icono en *hover*.

**Colores de Rol (Versión A)**
* `#ffdc4a`: Amarillo · `#659df2`: Azul · `#8f7fee`: Morado · `#929aa8`: Gris

##### Medidas de interfaz

**Medidas comunes**
* **Botones principales:** 44–56 px de alto, esquinas totalmente redondeadas (radio = mitad de la altura).
* **Campos de texto:** 46–54 px de alto, esquinas redondeadas de 14 px y borde de 2 px.
* **Barra de navegación superior:** 76 px de alto (80 px en la portada).
* **Casillas de verificación:** 24 × 24 px. **Interruptores:** 52 × 30 px.
* **Márgenes de pantalla:** 56 o 64 px a los lados.
* **Textos:** Títulos de 34–44 px, texto normal de 15–18 px y etiquetas de 12–13 px.

**Medidas por pantalla**
* **Portada (1 a 3):** Imagen principal de 616 × 380 px, título de 60 px, botón *"Empezar ahora"* de 64 px de alto, bloque destacado de 1152 × 520 px y banda verde final de 1152 px de ancho.
* **Registro, verificación e inicio de sesión (2 a 4):** Panel verde izquierdo de 560 px de ancho y formulario de 720 px; casillas de código de verificación de 58 × 66 px.
* **Problemas con la cuenta (5):** Columna de preguntas de 732 px y panel de recuperación de 380 px.
* **Test de preferencias (6):** Tarjetas en 2 columnas de 568 px de ancho y barra de progreso de 8 px de alto.
* **Configuración (7):** Menú lateral de 260 px y avatar de 64 px.
* **Restablecer contraseña (8):** Tarjeta central de 560 px de ancho sobre franja verde de 260 px de alto.
* **Explorar personas (9):** Tarjetas en 2 columnas de 576 px de ancho y avatares de 52 px.
* **Amigos y opciones de perfil (11 y 12):** Barra de iconos de 96 px, lista de amigos de 320 px, chat de 864 px y menú de opciones de 320 px de ancho.
* **Crear grupo y vista de grupo (13 y 14):** Columna principal de 784 px, panel lateral de 360 px y cabecera de grupo de 1168 × 170 px.
* **Canales y roles (15 a 17):** Lateral de 300–330 px y tarjetas de tipo de canal de 216 × 118 px.
* **Explorar comunidades (18):** Tarjetas en 3 columnas de 379 px de ancho.
* **Chat de comunidad (19):** Barra de comunidades de 84 px, lista de canales de 270 px y chat de 926 px.
* **Ventanas emergentes (20 a 23):** 520–560 px de ancho; menú contextual de clic derecho de 260 px.
* **Ayuda (24):** Buscador de 560 × 54 px y temas en 2 columnas de 569 px de ancho.

#### c) Mapa de navegabilidad
Estructura de navegación de la web y relación entre pantallas (ver [`05-Diseño-UI-UX/wireframe.md`](../05-Diseño-UI-UX/wireframe.md)).

#### d) Base de datos
Organización de entidades y relaciones (ver [`03-Backend-BD/backend.md`](../03-Backend-BD/backend.md)).

### 7. Servicios de red (vinculados al diagrama)
* **a) DNS:** Traducción de nombres de dominio internos (`HOBBYHUB.LAN`).
* **b) DHCP:** Asignación automática de direcciones IP en las subredes.
* **c) Apache:** Servidor web encargado de servir la aplicación HTML/CSS y ejecutar PHP.
* **d) Firewall (UFW):** Filtrado de tráfico entre las redes DMZ, Gestión, Backups y exterior.
* **e) Copias de seguridad (TrueNAS):** Almacenamiento aislado para respaldos de base de datos, código y archivos.

### 8. Conclusiones, 9. Bibliografía / Webgrafía y 10. Guías de usuario
* Secciones reservadas para el cierre del proyecto, enlaces consultados y manuales finales de usuario.
