# Diseño UI/UX, Auditoría de Navegabilidad y Wireframes — HobbyHub

> Documento convertido desde `wireframe.pdf` con las capturas integradas de cada pantalla y diagrama para su lectura directa en GitHub.

---

## 1. Auditoría de la regla de 3 clics

### Resumen ejecutivo
HobbyHub presenta una arquitectura de navegación funcional con secciones principales accesibles mediante un *tab bar*. Sin embargo, se identificaron violaciones críticas de la regla de 3 clics que afectan la experiencia del usuario. Los flujos de *onboarding*, el acceso a funciones de comunicación desde contextos específicos y la ausencia de accesos directos a soporte generan rutas de navegación innecesariamente largas. La implementación de las recomendaciones propuestas reducirá significativamente la fricción y mejorará la eficiencia de navegación.

---

### Mapa de profundidad actual (18 rutas analizadas)

| Ruta | Flujo de navegación | Profundidad |
| :--- | :--- | :---: |
| **R1** | Página de inicio → Registro (2) | 1 clic |
| **R2** | Página de inicio → Registro → Registro copia (4) | 2 clics |
| **R3** | Página de inicio → Registro → Registro copia → Test de preferencias (5) | 3 clics |
| **R4** | Página de inicio → Inicio de sesión (3) | 1 clic |
| **R5** | Página de inicio → Inicio de sesión → Perfil y configuración (6) | 2 clics |
| **R6** | Página de inicio → Registro → Registro copia → Test de preferencias → Perfil y configuración | **4 clics** ⚠️ |
| **R7** | Cualquier pantalla → Menú desplegable → Perfil y configuración (6) | 2 clics |
| **R8** | Cualquier pantalla → Menú desplegable → Ayuda (13) | 2 clics |
| **R9** | Cualquier pantalla → Menú desplegable → Buscar personas (7) | 2 clics |
| **R10** | Cualquier pantalla → Menú desplegable → Buscar personas (7) → Perfil de otro usuario / Agregar amigo (8) | 3 clics |
| **R11** | Cualquier pantalla → Menú desplegable → Apartado amigos (9) | 2 clics |
| **R12** | Cualquier pantalla → Menú desplegable → Apartado amigos (9) → Perfil de otro usuario / Agregar amigo (8) | 3 clics |
| **R13** | Cualquier pantalla → Menú desplegable → Opciones de amigos (10) | 2 clics |
| **R14** | Cualquier pantalla → Menú desplegable → Crear grupo (11) | 2 clics |
| **R15** | Cualquier pantalla → Menú desplegable → Crear grupo (11) → Dentro de un grupo (12) | 3 clics |
| **R16** | Cualquier pantalla → Menú desplegable → Explorar comunidades y grupos (14) | 2 clics |
| **R17** | Cualquier pantalla → Menú desplegable → Explorar comunidades y grupos (14) → Dentro de un grupo (12) | 3 clics |
| **R18** | Cualquier pantalla → Menú desplegable → Explorar comunidades y grupos (14) → Dentro de una comunidad (13) | 3 clics |

* **Distribución:** Profundidad 1: `2 rutas` · Profundidad 2: `9 rutas` · Profundidad 3: `6 rutas` · Profundidad 4: `1 ruta`.

---

### Recomendaciones de mejora UX

1. **Tab bar global persistente:** Garantizar que las cinco secciones principales (*Inicio, Amigos, Grupos, Chat, Configuración*) sean accesibles desde cualquier pantalla de la aplicación (máximo 1 clic).
2. **Opción "Saltar" en onboarding:** Agregar un botón *"Saltar"* o *"Completar después"* en los tests de preferencias, reduciendo el flujo de usuarios avanzados de 4 a 2 clics.
3. **Chat visible en menú contextual:** En el perfil de usuario, incluir el botón *"Chat"* dentro del menú contextual (junto a *denunciar, bloquear, eliminar, favoritos*), reduciendo de 4+ a 1 clic.
4. **Acceso directo en detalle de grupo:** Mantener el botón de chat del grupo visible, agregar enlaces directos a perfiles de miembros desde la lista e incluir *"Ver todos los miembros"* con acceso rápido a chat individual.
5. **Soporte global:** Agregar acceso a *"Ayuda y Soporte"* desde Configuración, menú desplegable/perfil y pantalla principal (icono discreto).
6. **Búsqueda global optimizada:** Potenciar la búsqueda como punto de acceso universal para encontrar usuarios, grupos y contenido desde cualquier sección en máximo 2 clics.

### Tabla resumen de mejoras

| # | Ruta problemática | Clics actuales | Solución propuesta | Clics optimizados |
| :---: | :--- | :---: | :--- | :---: |
| **1** | Registro → Pantalla principal (usuario experimentado) | 4 | Botón *"Saltar"* en tests | **2** |
| **2** | Detalle grupo → Chat con amigo | 4 | Enlaces directos a perfiles de miembros | **2** |
| **3** | Menú contextual perfil → Chat | 4+ | Botón chat integrado en menú contextual | **1** |
| **4** | Cualquier pantalla → Soporte | Sin ruta | Acceso desde Configuración | **2** |
| **5** | Configuración → Detalle grupo | 3 | Tab bar persistente + búsqueda mejorada | **2** |

---

## 2. Diagrama de flujo y pantallas del Wireframe

### Diagrama de navegabilidad (Miro)
![Diagrama de navegabilidad](./wireframes/pagina-04.png)

---

### Vistas de interfaz (Wireframes)

| Pantalla | Vista |
| :--- | :--- |
| **1. Portada / Landing Page** | ![Portada](./wireframes/pagina-05.png) |
| **2. Inicio de sesión** | ![Inicio de sesión](./wireframes/pagina-06.png) |
| **3. Registro de usuario** | ![Registro](./wireframes/pagina-07.png) |
| **4. Test de preferencias / Selección de hobbies** | ![Test de preferencias](./wireframes/pagina-08.png) |
| **5. Perfil de usuario y chat directo** | ![Perfil y chat](./wireframes/pagina-09.png) |
| **6. Configuración general de la cuenta** | ![Configuración](./wireframes/pagina-10.png) |
| **7. Problemas con la cuenta / Recuperación** | ![Problemas cuenta](./wireframes/pagina-11.png) |
| **8. Centro de ayuda y soporte** | ![Ayuda](./wireframes/pagina-12.png) |
| **9. Explorar comunidades** | ![Explorar comunidades](./wireframes/pagina-13.png) |
| **10. Vista / Detalle de grupo** | ![Detalle de grupo](./wireframes/pagina-14.png) |
| **11. Lista de amigos y chat** | ![Amigos y chat](./wireframes/pagina-15.png) |
| **12. Menú contextual de usuario** *(Denunciar, Bloquear, Eliminar, Favoritos)* | ![Menú contextual](./wireframes/pagina-16.png) |
| **13. Explorar personas / Buscador de usuarios** | ![Explorar personas](./wireframes/pagina-17.png) |
| **14. Canales, subcanales y voz dentro de comunidad** | ![Canales y voz](./wireframes/pagina-18.png) |
| **15. Crear nuevo grupo** | ![Crear grupo](./wireframes/pagina-19.png) |
