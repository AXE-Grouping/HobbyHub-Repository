# Diseño de Base de Datos y Backend — HobbyHub

> **Objetivo:** Definir la estructura relacional de la base de datos en MySQL para dar soporte a todas las funcionalidades de la red social.

---

## 1. Descripción general del proyecto web

### ¿De qué trata la web?
HobbyHub es una plataforma pensada para que personas más tímidas o con dificultades para socializar encuentren gente con la que compartir sus gustos, ya sea para divertirse o jugar competitivamente. También ofrece un espacio para personas extrovertidas o que viven lejos para hablar con gente nueva, quedar, jugar o chatear.

### Funcionalidades principales cubiertas por la base de datos
1. Conocer gente nueva.
2. Socializar con temas ya en común (hobbies).
3. Subir fotos en chats.
4. Subir archivos en chats.
5. Chatear (conversaciones privadas y grupales).
6. Llamadas de voz y vídeo.
7. Grupos.
8. Gestión de otros usuarios (bloqueos, mejores amigos, etc.).
9. Comunidades y roles.

---

## 2. Identificación de entidades principales

* **Usuarios y perfiles** (`Usuario`, `Perfil`)
* **Hobbies** (`Hobby`, `Usuario_Hobby`)
* **Comunidades** (`Comunidad`, `Miembros_Comunidad`)
* **Grupos** (`Grupo`, `Miembros_Grupo`)
* **Conexiones y relaciones** (`Conexion`, `Bloqueo_Usuario`, `Mejores_Amigos`)
* **Conversaciones y mensajes** (`Conversacion`, `Participantes_Conversacion`, `Mensaje`)
* **Roles** (`Rol`, `Miembro_Rol`)
* **Notificaciones** (`Notificacion`)
* **Invitaciones** (`Invitacion_Comunidad`, `Invitacion_Grupo`)

---

## 3. Diccionario de datos (Tablas y atributos)

### Usuarios y perfiles

#### Tabla `Usuario`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Usuario` | `INT AUTO_INCREMENT` | Clave primaria del usuario. |
| `nombre_usuario` | `VARCHAR(50)` | Identificador único de acceso. |
| `email` | `VARCHAR(100)` | Correo electrónico del usuario. |
| `contrasena` | `VARCHAR(255)` | Contraseña cifrada (hash). |
| `fecha_nacimiento` | `DATE` | Fecha de nacimiento. |
| `foto_perfil` | `VARCHAR(255)` | Ruta o URL de la imagen de perfil. |
| `fecha_registro` | `DATETIME` | Fecha y hora de alta. |

#### Tabla `Perfil`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Perfil` | `INT AUTO_INCREMENT` | Clave primaria del perfil. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |
| `nombre_publico` | `VARCHAR(50)` | Nombre visible en la plataforma. |
| `descripcion` | `TEXT` | Biografía o presentación personal. |

---

### Hobbies

#### Tabla `Hobby`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Hobby` | `INT AUTO_INCREMENT` | Clave primaria del hobby. |
| `nombre` | `VARCHAR(50)` | Nombre de la afición. |
| `descripcion` | `TEXT` | Descripción del hobby. |

#### Tabla `Usuario_Hobby` *(Tabla intermedia N:M)*
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Usuario_Hobby` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |
| `ID_Hobby` | `INT` | Clave foránea a `Hobby`. |

---

### Comunidades

#### Tabla `Comunidad`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Comunidad` | `INT AUTO_INCREMENT` | Clave primaria de la comunidad. |
| `nombre` | `VARCHAR(100)` | Nombre de la comunidad. |
| `descripcion` | `TEXT` | Descripción temática. |
| `ID_Creador` | `INT` | Clave foránea a `Usuario`. |
| `fecha_creacion` | `DATETIME` | Fecha y hora de creación. |
| `privacidad` | `BOOLEAN` | `FALSE` = pública, `TRUE` = privada. |

#### Tabla `Miembros_Comunidad`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Miembro` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Comunidad` | `INT` | Clave foránea a `Comunidad`. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |
| `fecha_union` | `DATETIME` | Fecha y hora de ingreso. |

---

### Grupos

#### Tabla `Grupo`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Grupo` | `INT AUTO_INCREMENT` | Clave primaria del grupo. |
| `nombre` | `VARCHAR(100)` | Nombre del grupo. |
| `descripcion` | `TEXT` | Descripción del grupo. |
| `ID_Creador` | `INT` | Clave foránea a `Usuario`. |
| `fecha_creacion` | `DATETIME` | Fecha y hora de creación. |
| `privacidad` | `BOOLEAN` | `FALSE` = público, `TRUE` = privado. |

#### Tabla `Miembros_Grupo`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Miembro` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Grupo` | `INT` | Clave foránea a `Grupo`. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |
| `fecha_union` | `DATETIME` | Fecha y hora de ingreso. |

---

### Conexiones y relaciones entre usuarios

#### Tabla `Conexion`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Conexion` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Usuario_1` | `INT` | Usuario solicitante (`Usuario`). |
| `ID_Usuario_2` | `INT` | Usuario receptor (`Usuario`). |
| `fecha_aceptacion` | `DATETIME` | Fecha de aceptación de amistad. |
| `estado` | `VARCHAR(20)` | Estado (`pendiente`, `activa`, etc.). |

#### Tabla `Bloqueo_Usuario`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Bloqueo` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Usuario_Bloqueador` | `INT` | Usuario que bloquea (`Usuario`). |
| `ID_Usuario_Bloqueado` | `INT` | Usuario bloqueado (`Usuario`). |
| `fecha_bloqueo` | `DATETIME` | Fecha y hora del bloqueo. |

#### Tabla `Mejores_Amigos`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Mejores_Amigos` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Usuario` | `INT` | Usuario propietario de la lista (`Usuario`). |
| `ID_Usuario_Amigo` | `INT` | Usuario destacado como mejor amigo (`Usuario`). |
| `fecha_agregado` | `DATETIME` | Fecha en que se añadió. |

---

### Conversaciones y mensajes

#### Tabla `Conversacion`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Conversacion` | `INT AUTO_INCREMENT` | Clave primaria. |
| `fecha_creacion` | `DATETIME` | Fecha y hora de inicio del chat. |
| `tipo` | `VARCHAR(20)` | Tipo de chat (`privada` o `grupal`). |

#### Tabla `Participantes_Conversacion`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Participante` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Conversacion` | `INT` | Clave foránea a `Conversacion`. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |

#### Tabla `Mensaje`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Mensaje` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Conversacion` | `INT` | Clave foránea a `Conversacion`. |
| `ID_Emisor` | `INT` | Usuario que envía el mensaje (`Usuario`). |
| `contenido` | `TEXT` | Cuerpo del mensaje. |
| `fecha_envio` | `DATETIME` | Marca temporal del envío. |

---

### Roles

#### Tabla `Rol`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Rol` | `INT AUTO_INCREMENT` | Clave primaria. |
| `nombre` | `VARCHAR(50)` | Nombre del rol (ej. `Administrador`, `Moderador`). |
| `descripcion` | `TEXT` | Permisos y alcance del rol. |
| `ID_Comunidad` | `INT NULL` | Comunidad asociada (si aplica). |
| `ID_Grupo` | `INT NULL` | Grupo asociado (si aplica). |

#### Tabla `Miembro_Rol`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Miembro_Rol` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Rol` | `INT` | Clave foránea a `Rol`. |
| `ID_Usuario` | `INT` | Clave foránea a `Usuario`. |

---

### Notificaciones e invitaciones

#### Tabla `Notificacion`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Notificacion` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Usuario` | `INT` | Usuario destinatario (`Usuario`). |
| `titulo` | `VARCHAR(100)` | Título breve del aviso. |
| `contenido` | `TEXT` | Detalle de la notificación. |
| `tipo` | `VARCHAR(50)` | Categoría (`conexion`, `mensaje`, `invitacion`, etc.). |
| `fecha_creacion` | `DATETIME` | Fecha de generación. |
| `leida` | `BOOLEAN` | Indica si el usuario ya la ha leído. |

#### Tabla `Invitacion_Comunidad`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Invitacion` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Comunidad` | `INT` | Comunidad a la que se invita (`Comunidad`). |
| `ID_Emisor` | `INT` | Usuario que invita (`Usuario`). |
| `ID_Receptor` | `INT` | Usuario invitado (`Usuario`). |
| `fecha_envio` | `DATETIME` | Fecha de envío. |
| `fecha_expiracion` | `DATETIME` | Fecha límite de validez. |
| `estado` | `VARCHAR(20)` | Estado (`pendiente`, `aceptada`, `rechazada`). |

#### Tabla `Invitacion_Grupo`
| Campo | Tipo de dato | Descripción |
| :--- | :--- | :--- |
| `ID_Invitacion` | `INT AUTO_INCREMENT` | Clave primaria. |
| `ID_Grupo` | `INT` | Grupo al que se invita (`Grupo`). |
| `ID_Emisor` | `INT` | Usuario que invita (`Usuario`). |
| `ID_Receptor` | `INT` | Usuario invitado (`Usuario`). |
| `fecha_envio` | `DATETIME` | Fecha de envío. |
| `fecha_expiracion` | `DATETIME` | Fecha límite de validez. |
| `estado` | `VARCHAR(20)` | Estado (`pendiente`, `aceptada`, `rechazada`). |

---

## 4. Relaciones entre las entidades

Las tablas se conectan mediante **claves foráneas (FK)**:

* **Usuarios y perfiles (1:1 y N:M):** Un usuario tiene un perfil propio (`1:1`). Un usuario puede tener varios hobbies y un mismo hobby puede pertenecer a varios usuarios (`N:M` mediante `Usuario_Hobby`).
* **Comunidades (1:N y N:M):** Un usuario puede crear varias comunidades. Cada comunidad puede tener muchos miembros y un usuario puede pertenecer a varias comunidades (`N:M` mediante `Miembros_Comunidad`).
* **Grupos (1:N y N:M):** Un usuario puede crear varios grupos. Cada grupo puede tener muchos miembros y un usuario puede pertenecer a varios grupos (`N:M` mediante `Miembros_Grupo`).
* **Conexiones y relaciones:** Un usuario puede conectar con muchos usuarios (`Conexion`), bloquear a otros (`Bloqueo_Usuario`) y añadir amigos a su lista de mejores amigos (`Mejores_Amigos`).
* **Conversaciones y mensajes:** Una conversación puede tener varios participantes (`Participantes_Conversacion`) y contener muchos mensajes (`Mensaje`), teniendo cada mensaje un único emisor.
* **Roles:** Una comunidad o un grupo puede definir varios roles (`Rol`), asignables a múltiples usuarios (`Miembro_Rol`).
* **Notificaciones (1:N):** Un usuario puede recibir muchas notificaciones, perteneciendo cada notificación a un único usuario.
* **Invitaciones:** Una comunidad o un grupo puede generar múltiples invitaciones enviadas y recibidas entre usuarios.

---

## 5. Ejemplo de datos (Simulación)

```sql
-- Usuario y Perfil
INSERT INTO Usuario VALUES (1, 'Carlos23', 'carlos23@gmail.com', 'hashEjemplo123', '2008-05-14', 'fotos/carlos.jpg', '2026-10-01 12:30:00');
INSERT INTO Perfil VALUES (1, 1, 'Carlos', 'Me gustan los videojuegos y conocer gente nueva.');

-- Hobbies
INSERT INTO Hobby VALUES (1, 'Videojuegos', 'Jugar a videojuegos de diferentes géneros.');
INSERT INTO Usuario_Hobby VALUES (1, 1, 1);

-- Comunidades y Grupos
INSERT INTO Comunidad VALUES (1, 'Amantes de los videojuegos', 'Comunidad para compartir juegos y conocer jugadores.', 1, '2026-10-02 15:00:00', FALSE);
INSERT INTO Miembros_Comunidad VALUES (1, 1, 1, '2026-10-02 15:10:00');

INSERT INTO Grupo VALUES (1, 'Jugadores de Minecraft', 'Grupo para jugar y hablar sobre Minecraft.', 1, '2026-10-03 16:00:00', FALSE);
INSERT INTO Miembros_Grupo VALUES (1, 1, 1, '2026-10-03 16:10:00');

-- Conexiones, Bloqueos y Mejores Amigos
INSERT INTO Conexion VALUES (1, 1, 2, '2026-10-04 18:00:00', 'activa');
INSERT INTO Bloqueo_Usuario VALUES (1, 1, 3, '2026-10-05 12:00:00');
INSERT INTO Mejores_Amigos VALUES (1, 1, 2, '2026-10-06 14:00:00');

-- Conversaciones y Mensajes
INSERT INTO Conversacion VALUES (1, '2026-10-07 17:00:00', 'privada');
INSERT INTO Participantes_Conversacion VALUES (1, 1, 1);
INSERT INTO Mensaje VALUES (1, 1, 1, '¡Hola! ¿Qué tal? ¿Te apetece jugar algún día?', '2026-10-07 17:05:00');

-- Roles, Notificaciones e Invitaciones
INSERT INTO Rol VALUES (1, 'Moderador', 'Ayuda a mantener el orden dentro de la comunidad.', 1, NULL);
INSERT INTO Miembro_Rol VALUES (1, 1, 1);

INSERT INTO Notificacion VALUES (1, 1, 'Nueva conexión', 'Tienes una nueva conexión con otro usuario.', 'conexion', '2026-10-08 10:00:00', FALSE);
INSERT INTO Invitacion_Comunidad VALUES (1, 1, 1, 2, '2026-10-09 12:00:00', '2026-10-16 12:00:00', 'pendiente');
INSERT INTO Invitacion_Grupo VALUES (1, 1, 1, 2, '2026-10-09 13:00:00', '2026-10-16 13:00:00', 'pendiente');
```

---

## 6. Reflexiones, dificultades y puntos a revisar antes del SQL definitivo

* **Relaciones muchos a muchos (`N:M`):** Comprender y estructurar correctamente las tablas intermedias (`Usuario_Hobby`, `Miembros_Comunidad`, `Miembros_Grupo`, `Participantes_Conversacion`).
* **Granularidad de roles:** Definir con exactitud qué permisos tendrá cada rol (`Administrador`, `Moderador`) dentro de comunidades y grupos.
* **Chats privados y grupales:** Garantizar que el modelo soporte de forma limpia tanto conversaciones 1 a 1 como salas grupales.
* **Integridad de relaciones entre usuarios:** Evitar duplicados o inconsistencias en conexiones, bloqueos y listas de mejores amigos mediante restricciones `UNIQUE` y validaciones en backend.
