## HU01 — Registro de estudiante con correo como usuario
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ01 | CU01 | 5 | Sprint 1 |

**Como** visitante interesado en los cursos de la fundación  
**Quiero** registrarme usando mi correo electrónico como usuario junto con mi contraseña y datos personales  
**Para** crear mi cuenta de estudiante y recibir un código de verificación que confirme mi correo.

### Criterios de Aceptación
- **Dado** que estoy en la pantalla de registro y completo `correo electrónico`, `contraseña`, `confirmar contraseña`, `nombres`, `apellidos`, `teléfono` (opcional) y acepto términos, **cuando** hago clic en **Registrarse**, **entonces** el sistema guarda mi cuenta en estado `Pendiente de verificación`, envía un código OTP de 6 dígitos (vigente 15 minutos) a mi correo y me redirige a la pantalla de verificación.
- **Dado** que dejo algún campo obligatorio vacío o no acepto términos, **cuando** intento registrarme, **entonces** el sistema bloquea el envío y resalta los campos faltantes.
- **Dado** que ingreso un correo ya registrado o una contraseña débil/no coincidente, **cuando** hago clic en **Registrarse**, **entonces** el sistema muestra el mensaje de error específico y conserva el resto del formulario.

---

## HU02 — Verificación de correo electrónico con código OTP
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ02 | CU02 | 3 | Sprint 1 |

**Como** estudiante recién registrado  
**Quiero** ingresar el código de 6 dígitos enviado a mi correo electrónico  
**Para** activar mi cuenta y poder iniciar sesión en la plataforma.

### Criterios de Aceptación
- **Dado** que recibí el código vigente de 6 dígitos, **cuando** lo digito y hago clic en **Verificar cuenta**, **entonces** mi cuenta cambia a estado `Activo` con rol **Estudiante General** y el sistema me redirige al inicio de sesión.
- **Dado** que ingreso un código incorrecto o vencido, **cuando** intento verificar, **entonces** el sistema muestra un mensaje de error claro y me permite usar el botón **Reenviar código** (con espera de 60 segundos).

---

## HU03 — Inicio de sesión y redirección según rol
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ03 | CU03 | 3 | Sprint 1 |

**Como** usuario registrado (Estudiante, Docente o Superusuario)  
**Quiero** iniciar sesión con mi correo electrónico y contraseña  
**Para** acceder de forma segura a las pantallas correspondientes a mi rol.

### Criterios de Aceptación
- **Dado** que mi cuenta está activa y verificada, **cuando** ingreso mis credenciales válidas y hago clic en **Ingresar**, **entonces** el sistema genera mi sesión JWT y me redirige a mi pantalla según rol (ventana de membresía para Estudiante, panel Docente o panel Superusuario).
- **Dado** que ingreso credenciales incorrectas o campos vacíos, **cuando** hago clic en **Ingresar**, **entonces** el sistema muestra un mensaje de error y mantiene la pantalla de acceso.
- **Dado** que mi cuenta está `Pendiente de verificación` o `Suspendida`, **cuando** intento ingresar, **entonces** el sistema impide el acceso y me indica el motivo (o me redirige a verificar el correo).

---

## HU04 — Ventana de estado de membresía (General vs. Premium)
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ04 | CU04 | 2 | Sprint 1 |

**Como** estudiante que acaba de iniciar sesión  
**Quiero** ver una ventana inmediata que me indique si soy Usuario General o Usuario Premium  
**Para** saber claramente a qué cursos tengo acceso, cuándo vence mi mes Premium o cómo realizar una donación.

### Criterios de Aceptación
- **Dado** que soy **Estudiante General**, **cuando** inicio sesión, **entonces** aparece la ventana indicando que soy General (acceso a cursos gratuitos) con botones **Hacer donación (Pasar a Premium)**, **Ver cursos** y **Salir**.
- **Dado** que soy **Estudiante Premium** vigente, **cuando** inicio sesión, **entonces** aparece la ventana indicando mi estado Premium, mi fecha de vencimiento y botones **Ver todos los cursos**, **Historial de donaciones** y **Salir**.
- **Dado** que mi membresía Premium venció antes de este ingreso, **cuando** inicio sesión, **entonces** el sistema me cambia automáticamente a General y me muestra un aviso invitándome a renovar la donación.

---

## HU05 — Creación manual de Estudiantes y Docentes por Superusuario
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ05 | CU05 | 5 | Sprint 1 |

**Como** Superusuario  
**Quiero** crear cuentas de Docentes y Estudiantes desde el panel administrativo especificando sus datos propios  
**Para** incorporar profesores a la fundación y dar soporte administrativo a los estudiantes.

### Criterios de Aceptación
- **Dado** que selecciono el rol `Docente`, **cuando** completo correo, nombres, apellidos, especialidad/área, biografía (opcional), contraseña temporal y estado y hago clic en **Guardar**, **entonces** se crea el Docente con contraseña cifrada y se registra en auditoría.
- **Dado** que selecciono el rol `Estudiante`, **cuando** completo los campos de estudiante (incluyendo membresía `General`/`Premium` y fecha de vencimiento si aplica) y guardo, **entonces** el usuario queda creado con esa configuración.
- **Dado** que el correo ya existe o faltan campos obligatorios, **cuando** intento guardar, **entonces** el sistema muestra el error correspondiente sin crear duplicados.

---

## HU06 — Gestión completa de usuarios por Superusuario
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ06 | CU06 | 5 | Sprint 1 |

**Como** Superusuario  
**Quiero** buscar, filtrar, editar, activar/desactivar y eliminar usuarios (Estudiantes y Docentes)  
**Para** mantener el control total sobre las personas que acceden al aplicativo.

### Criterios de Aceptación
- **Dado** que ingreso a "Gestión de Usuarios", **cuando** busco o filtro por rol/estado, **entonces** visualizo el listado paginado con botones **Editar**, **Activar/Desactivar** y **Eliminar**.
- **Dado** que edito o cambio el estado de un usuario y guardo, **cuando** se procesa la acción, **entonces** los cambios se persisten en base de datos y se registra un log de auditoría.
- **Dado** que intento eliminar mi propia cuenta de Superusuario, **cuando** confirmo, **entonces** el sistema bloquea la acción con un mensaje de error.

---

## HU07 — Creación de cursos por Docente
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ07 | CU07 | 3 | Sprint 2 |

**Como** Docente  
**Quiero** crear cursos indicando título, descripción, categoría, portada opcional y modalidad  
**Para** preparar el contenido educativo que impartiré a los estudiantes.

### Criterios de Aceptación
- **Dado** que completo los datos obligatorios del curso y adjunto opcionalmente una imagen válida (JPG/PNG/WebP máx. 2 MB), **cuando** hago clic en **Guardar curso**, **entonces** el curso se guarda en estado `Borrador` asociado a mi cuenta y se habilita el botón **Agregar módulos**.
- **Dado** que soy Docente, **cuando** creo un curso, **entonces** no tengo ningún campo para definir si el curso es Gratuito o Premium (exclusivo del Superusuario).

---

## HU08 — Edición y eliminación de cursos propios por Docente
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ08 | CU08 | 3 | Sprint 2 |

**Como** Docente  
**Quiero** editar la información o eliminar mis propios cursos  
**Para** mantener actualizado mi material educativo sin afectar los cursos de otros docentes.

### Criterios de Aceptación
- **Dado** que ingreso a "Mis Cursos", **cuando** visualizo la lista, **entonces** solo veo los cursos de mi autoría con botones **Editar**, **Gestionar módulos** y **Eliminar**.
- **Dado** que intento eliminar un curso que ya tiene estudiantes inscritos, **cuando** confirmo, **entonces** el sistema impide la eliminación y me indica solicitar al Superusuario archivarlo.

---

## HU09 — Gestión de módulos ordenados (YouTube y Meet/Zoom)
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ09 | CU09 | 5 | Sprint 2 |

**Como** Docente  
**Quiero** agregar, editar y eliminar módulos numerados en orden ascendente (`1..N`) vinculando videos de YouTube o videollamadas de Google Meet/Zoom  
**Para** estructurar paso a paso las clases grabadas o en vivo de mi curso.

### Criterios de Aceptación
- **Dado** que elijo tipo `Video YouTube`, **cuando** ingreso número de orden único, título, descripción y enlace válido de YouTube y guardo, **entonces** el módulo queda registrado en su posición ascendente.
- **Dado** que elijo tipo `Videollamada en Vivo`, **cuando** ingreso plataforma (`Google Meet` o `Zoom`), enlace válido, fecha, hora, zona horaria y duración y guardo, **entonces** el módulo en vivo queda agendado en el curso.
- **Dado** que repito un número de orden o ingreso un enlace que no corresponde a YouTube/Meet/Zoom, **cuando** intento guardar, **entonces** el sistema muestra el error y no guarda el módulo.

---

## HU10 — Administración de cursos y clasificación Gratuito/Premium
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ10 | CU10 | 3 | Sprint 2 |

**Como** Superusuario  
**Quiero** administrar todos los cursos y ser el único con permiso para definir si un curso es Gratuito o De Pago (Premium) y publicarlo  
**Para** controlar la oferta académica y el modelo de donaciones de la fundación.

### Criterios de Aceptación
- **Dado** que selecciono un curso que tiene al menos un módulo y evaluaciones configuradas, **cuando** asigno `Gratuito` o `Premium` y cambio su estado a `Publicado`, **entonces** el curso aparece en el catálogo con su etiqueta correspondiente y se registra la auditoría.
- **Dado** que intento publicar un curso sin módulos o sin evaluación, **cuando** guardo, **entonces** el sistema rechaza la publicación indicando qué falta configurar.

---

## HU11 — Catálogo de cursos e inscripción según membresía
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ11 | CU11 | 5 | Sprint 2 |

**Como** Estudiante  
**Quiero** explorar el catálogo de cursos publicados e inscribirme a los que correspondan a mi membresía  
**Para** iniciar mi aprendizaje en las clases de la fundación.

### Criterios de Aceptación
- **Dado** que soy **Estudiante General** y elijo un curso `Gratuito`, **cuando** hago clic en **Inscribirse**, **entonces** quedo inscrito con el Módulo 1 desbloqueado.
- **Dado** que soy **Estudiante General** e intento inscribirme a un curso `Premium`, **cuando** hago clic en **Inscribirse**, **entonces** el sistema bloquea la inscripción y muestra un aviso con el botón **Ir a Donaciones**.
- **Dado** que soy **Estudiante Premium** vigente, **cuando** me inscribo a un curso `Gratuito` o `Premium`, **entonces** el sistema permite mi inscripción inmediata.

---

## HU12 — Configuración de evaluaciones autocalificables y examen final
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ12 | CU12 | 5 | Sprint 2 |

**Como** Docente  
**Quiero** crear preguntas autocalificables por módulo y configurar el examen final del curso  
**Para** verificar el aprendizaje del estudiante de forma automática antes de permitirle avanzar.

### Criterios de Aceptación
- **Dado** que configuro una pregunta con enunciado, tipo (`Selección múltiple única`, `Selección múltiple múltiple` o `Verdadero/Falso`), mínimo 2 opciones, al menos 1 respuesta correcta y puntaje mínimo, **cuando** guardo, **entonces** la evaluación queda lista para calificación automática.
- **Dado** que falta una respuesta correcta marcada o hay menos de 2 opciones, **cuando** intento guardar, **entonces** el sistema impide guardar y resalta el error.

---

## HU13 — Avance secuencial por módulos, evaluaciones y examen final
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ13 | CU13 | 8 | Sprint 2 |

**Como** Estudiante inscrito en un curso  
**Quiero** ver los módulos en orden ascendente, responder la pregunta autocalificable de cada módulo para desbloquear el siguiente y presentar el examen final al terminar  
**Para** asegurar que aprendo todos los temas en el orden correcto hasta completar el curso.

### Criterios de Aceptación
- **Dado** que estoy en el Módulo 1, **cuando** abro el curso, **entonces** los Módulos `2..N` y el Examen Final aparecen bloqueados (y el backend rechaza cualquier acceso directo por URL a un módulo bloqueado).
- **Dado** que respondo y apruebo la evaluación del Módulo `k`, **cuando** envío mis respuestas, **entonces** el sistema me califica al instante y desbloquea automáticamente el Módulo `k+1` (o el Examen Final si `k` era el último módulo).
- **Dado** que repruebo la evaluación de un módulo, **cuando** envío mis respuestas, **entonces** el siguiente módulo sigue bloqueado y puedo volver a intentarlo.
- **Dado** que apruebo el Examen Final, **cuando** envío mis respuestas, **entonces** el curso cambia a estado `Completado` y se guarda mi calificación final.

---

## HU14 — Donación mensual con monto fijo base y adicional voluntario
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ14 | CU14 | 8 | Sprint 3 |

**Como** Estudiante  
**Quiero** realizar mi donación mensual pagando el monto fijo base y, si lo deseo, sumar un aporte adicional voluntario  
**Para** apoyar a la fundación y activar mi membresía Premium durante 30 días.

### Criterios de Aceptación
- **Dado** que entro a la pantalla de donaciones, **cuando** se carga el formulario, **entonces** veo el `monto_fijo_base` (solo lectura), un campo opcional para `monto_adicional_voluntario` ($\ge 0$) y el `monto_total` calculado en tiempo real.
- **Dado** que completo los datos del donante (nombre, tipo/número de documento, correo, método de pago y comprobante si es manual) y hago clic en **Pagar / Donar**, **entonces** el sistema crea el registro de donación en estado `Pendiente` y me dirige a la pasarela de pagos (o confirma la recepción del comprobante).
- **Dado** que ingreso un monto adicional negativo o un comprobante inválido (> 5 MB o formato no permitido), **cuando** intento enviar, **entonces** el sistema muestra el error correspondiente.

---

## HU15 — Verificación de pagos y vencimiento automático a 30 días
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Alta | RQ15 | CU15 | 8 | Sprint 3 |

**Como** Sistema / Superusuario  
**Quiero** verificar automáticamente los pagos mediante webhook (o aprobar comprobantes manuales) para activar Premium por 30 días y revertir a General cuando venza el periodo  
**Para** garantizar que solo los donantes con mensualidad vigente accedan a los cursos de pago.

### Criterios de Aceptación
- **Dado** que llega un webhook firmado con pago `Aprobado` (o el Superusuario aprueba un pago manual), **cuando** se procesa, **entonces** la donación pasa a `Aprobado`, el usuario pasa a `Premium` por 30 días y recibe correo de confirmación.
- **Dado** que se ejecuta la tarea programada diaria (`@Scheduled`), **cuando** detecta usuarios Premium con fecha de vencimiento cumplida sin renovación, **entonces** los revierte automáticamente a `General` conservando su progreso histórico.

---

## Historias Técnicas de Prioridad ALTA (Transversales)

### HU-T01 — Contenedorización Docker portable (Windows $\rightarrow$ Ubuntu)
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Alta | RQ16 | 5 | Sprint 0 |

**Como** equipo de desarrollo  
**Quiero** contenedorizar Spring Boot, React/Nginx y PostgreSQL (`pgvector`) en `docker-compose.yml` con variables `.env` y volúmenes persistentes  
**Para** desarrollar en Windows y desplegar en Ubuntu Server sin cambios de código ni pérdida de datos.

- **Criterios de Aceptación:** `docker compose up --build` levanta todos los servicios en Windows (WSL2) y en Ubuntu Linux sin errores; las migraciones Flyway se ejecutan automáticamente al iniciar.

### HU-T02 — Seguridad base, JWT, RBAC y cifrado
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Alta | RQ17 | 5 | Sprint 0 |

**Como** propietario del sistema  
**Quiero** que las contraseñas se cifren con `BCrypt/Argon2` y todos los endpoints validen JWT y roles (`SUPERADMIN`, `DOCENTE`, `ESTUDIANTE`) en el servidor  
**Para** proteger los datos personales, pagos y evitar escalación de privilegios.

- **Criterios de Aceptación:** Un Estudiante o Docente recibe `HTTP 403 Forbidden` al intentar consumir endpoints exclusivos del Superusuario; ninguna contraseña se almacena en texto plano.

### HU-T03 — Diseño web responsivo
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Alta | RQ18 | 3 | Sprint 0 |

**Como** usuario de la plataforma  
**Quiero** usar la aplicación cómodamente desde computador, tableta o celular  
**Para** tomar mis clases, responder evaluaciones o donar desde cualquier dispositivo.

- **Criterios de Aceptación:** Todas las pantallas del MVP se visualizan sin desbordamiento horizontal en anchos desde 360 px (móvil) hasta 1920 px (escritorio).
## HU16 — Historial de donaciones y descarga de recibo PDF
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ19 | CU16 | 5 | Sprint 4 |

**Como** Estudiante donante  
**Quiero** consultar el historial de todas mis donaciones mensuales y descargar un recibo en PDF por cada pago aprobado  
**Para** llevar control de mis aportes a la fundación y de las fechas de vigencia de mi plan Premium.

### Criterios de Aceptación
- **Dado** que he realizado donaciones, **cuando** ingreso a "Historial de Donaciones", **entonces** veo una tabla paginada con ID, fecha/hora, monto fijo, monto adicional, monto total, método de pago, periodo cubierto y estado.
- **Dado** que una donación está en estado `Aprobado`, **cuando** hago clic en **Descargar recibo PDF**, **entonces** el sistema genera y descarga mi comprobante oficial.
- **Dado** que no tengo donaciones registradas, **cuando** abro la pantalla, **entonces** veo un mensaje informativo con el botón **Hacer donación**.

---

## HU17 — Mensajería asíncrona por hilos asociados al curso
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ20 | CU17 | 8 | Sprint 4 |

**Como** Estudiante o Docente  
**Quiero** enviar y responder mensajes internos organizados por curso con opción de adjuntar un archivo  
**Para** resolver dudas académicas de forma ordenada sin necesidad de estar conectados en vivo al mismo tiempo.

### Criterios de Aceptación
- **Dado** que soy estudiante inscrito en un curso, **cuando** creo un nuevo mensaje seleccionando el curso, asunto, cuerpo y adjunto opcional (PDF/JPG/PNG máx. 5 MB) y hago clic en **Enviar mensaje**, **entonces** el mensaje se guarda en el hilo del curso y aparece como `No leído` para el docente.
- **Dado** que el destinatario abre el hilo, **cuando** visualiza el mensaje, **entonces** su estado cambia a `Leído` y puede responder en el mismo hilo.
- **Dado** que intento adjuntar un archivo no permitido o mayor a 5 MB, **cuando** envío, **entonces** el sistema rechaza el archivo mostrando un mensaje de error.

---

## HU18 — Recuperación de contraseña mediante código al correo
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ21 | CU18 | 3 | Sprint 4 |

**Como** usuario que olvidó su contraseña  
**Quiero** solicitar un código temporal a mi correo electrónico para definir una nueva contraseña  
**Para** recuperar el acceso a mi cuenta de manera autónoma y segura.

### Criterios de Aceptación
- **Dado** que ingreso mi correo registrado en "Olvidé mi contraseña", **cuando** solicito el código, **entonces** el sistema envía un código vigente por 15 minutos y me muestra la pantalla de restablecimiento.
- **Dado** que ingreso el código válido y una nueva contraseña segura que coincide con su confirmación, **cuando** hago clic en **Restablecer contraseña**, **entonces** mi contraseña se actualiza, el código queda invalidado y puedo iniciar sesión.

---

## HU19 — Actualización de perfil de usuario
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ22 | CU19 | 2 | Sprint 4 |

**Como** usuario autenticado  
**Quiero** editar mis nombres, apellidos, teléfono y contraseña desde mi perfil  
**Para** mantener mi información personal actualizada.

### Criterios de Aceptación
- **Dado** que modifico mis datos en "Mi Perfil" y hago clic en **Guardar cambios**, **cuando** los datos son válidos, **entonces** el sistema los guarda y muestra confirmación.
- **Dado** que quiero cambiar mi contraseña, **cuando** ingreso mi contraseña actual correcta y la nueva contraseña válida, **entonces** se actualiza; si la contraseña actual es incorrecta, el sistema muestra error.

---

## HU20 — Seguimiento académico de estudiantes
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ23 | CU20 | 5 | Sprint 4 |

**Como** Docente o Superusuario  
**Quiero** consultar el listado de estudiantes inscritos en un curso con su módulo actual, porcentaje de avance y calificaciones  
**Para** monitorear el progreso académico y acompañar a quienes necesiten apoyo.

### Criterios de Aceptación
- **Dado** que soy Docente y abro "Seguimiento de Estudiantes" en un curso mío, **cuando** carga la pantalla, **entonces** veo cada estudiante inscrito con su membresía, módulo actual (ej. `3 de 7`), porcentaje de avance, notas y botón **Ver detalle**.
- **Dado** que soy Superusuario, **cuando** entro al seguimiento, **entonces** puedo consultar el progreso de cualquier curso de la plataforma.

---

## HU21 — Notificaciones automáticas por correo electrónico
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ24 | CU21 | 5 | Sprint 4 |

**Como** usuario de la plataforma  
**Quiero** recibir correos automáticos ante eventos importantes (pago aprobado, vencimiento Premium en 3 días, nuevo mensaje o clase en vivo próxima)  
**Para** estar informado a tiempo sin tener que revisar manualmente la plataforma todos los días.

### Criterios de Aceptación
- **Dado** que faltan 3 días para el vencimiento de mi plan Premium, **cuando** corre la tarea diaria, **entonces** recibo un correo recordatorio con enlace para renovar.
- **Dado** que se aprueba mi pago o recibo un mensaje interno, **cuando** ocurre el evento, **entonces** el envío del correo se ejecuta de forma asíncrona sin ralentizar la pantalla y con reintento ante fallos SMTP.

---

## HU22 — Configuración del monto fijo mensual y categorías
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Media | RQ25 | CU22 | 3 | Sprint 4 |

**Como** Superusuario  
**Quiero** actualizar el monto fijo mensual de la donación y las categorías de cursos desde una pantalla de configuración  
**Para** ajustar los parámetros del programa sin necesidad de modificar código ni redesplegar el servidor.

### Criterios de Aceptación
- **Dado** que ingreso un monto fijo mayor a cero y guardo, **cuando** un estudiante entre a la pantalla de donaciones, **entonces** verá inmediatamente el nuevo monto fijo base.
- **Dado** que ingreso un valor menor o igual a cero, **cuando** intento guardar, **entonces** el sistema bloquea el cambio mostrando un mensaje de error.

---

## Historias Técnicas de Prioridad MEDIA (Transversales)

### HU-T04 — Respaldos diarios de BD y logs de auditoría
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Media | RQ26 | 5 | Sprint 4 |

**Como** Superusuario  
**Quiero** contar con respaldos automáticos diarios de PostgreSQL en Ubuntu y logs de auditoría de acciones críticas  
**Para** prevenir pérdida de información y tener trazabilidad administrativa.

- **Criterios de Aceptación:** Cron diario genera respaldo comprimido de la BD con retención configurable; las acciones de creación/eliminación de usuarios, cambio Gratuito/Premium y validaciones manuales de pago quedan registradas con fecha, usuario y detalle.

### HU-T05 — Paginación y rendimiento en listados
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Media | RQ27 | 3 | Sprint 4 |

**Como** usuario de la plataforma  
**Quiero** que los listados grandes estén paginados y carguen en menos de 3 segundos  
**Para** navegar de forma ágil incluso cuando crezca el número de usuarios y cursos.

- **Criterios de Aceptación:** Todos los endpoints de listados (cursos, usuarios, donaciones, mensajes) implementan paginación en backend (`Pageable` de Spring Data).
## HU23 — Creación y administración multi-chat de IA y documentación
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Baja | RQ28 | CU23 | 8 | Sprint 5 |

**Como** Superusuario  
**Quiero** crear y administrar el chat de fonoaudiología y cualquier nuevo chat de IA, definir si es Gratuito o Solo Premium y subir su documentación oficial validada  
**Para** expandir los asistentes temáticos de la fundación manteniendo control total sobre su acceso y conocimiento.

### Criterios de Aceptación
- **Dado** que completo nombre, especialidad, descripción, tipo de acceso (`Gratuito`/`Solo Premium`), texto de descargo de responsabilidad, estado y subo archivos válidos (`PDF`, `DOCX`, `TXT`, `CSV`), **cuando** hago clic en **Crear chat**, **entonces** el chat queda guardado y sus documentos se envían a indexación.
- **Dado** que subo un archivo en formato no permitido o dejo vacío el texto de descargo, **cuando** intento guardar, **entonces** el sistema impide el guardado y muestra el error.

---

## HU24 — Consulta al chat IA / ML de Fonoaudiología con aviso obligatorio
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Baja | RQ29 | CU24 | 8 | Sprint 5 |

**Como** Estudiante con acceso autorizado al chat  
**Quiero** ingresar el rango de edad, área de consulta, síntomas, tiempo de evolución y preguntas en el chat de fonoaudiología  
**Para** recibir una valoración orientativa preliminar respaldada en documentación oficial, sabiendo siempre que no reemplaza a un especialista.

### Criterios de Aceptación
- **Dado** que abro el chat de fonoaudiología, **cuando** aún no he marcado la casilla de aceptación del aviso *"no reemplaza a un especialista"*, **entonces** el formulario permanece bloqueado para envío.
- **Dado** que acepto el aviso y envío los datos de orientación, **cuando** el microservicio responde, **entonces** veo la orientación preliminar, la respuesta basada en la documentación de la fundación y el descargo de responsabilidad al pie.
- **Dado** que soy Estudiante General y el chat está configurado como `Solo Premium`, **cuando** intento ingresar, **entonces** el sistema bloquea el acceso y ofrece ir a Donaciones.

---

## HU25 — Indexación documental (RAG) y entrenamiento de modelo ML
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Baja | RQ30 | CU25 | 13 | Sprint 5 |

**Como** Sistema (Microservicio Python) / Superusuario  
**Quiero** procesar automáticamente los documentos cargados para generar vectores (RAG) y entrenar/versionar el modelo supervisado de Machine Learning con casos anonimizados  
**Para** que las respuestas del chat se basen fielmente en el conocimiento de la fundación y la valoración preliminar sea consistente.

### Criterios de Aceptación
- **Dado** que el Superusuario hace clic en **Cargar / Reindexar documentación** con PDFs/DOCX legibles, **cuando** finaliza el proceso, **entonces** los fragmentos vectorizados se guardan en PostgreSQL (`pgvector`) y el estado del documento cambia a `INDEXED`.
- **Dado** que se carga un dataset `CSV` anonimizado y etiquetado por especialistas, **cuando** se ejecuta el entrenamiento, **entonces** se validan métricas (80/20) y se guarda una nueva versión del modelo `.joblib` sin perder la versión anterior si ocurre un error.

---

## HU26 — Descarga de certificado PDF al aprobar examen final
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Baja | RQ31 | CU26 | 5 | Sprint 5 |

**Como** Estudiante que aprobó el examen final de un curso  
**Quiero** descargar un certificado oficial en PDF con mis datos y un código único de verificación  
**Para** acreditar la finalización exitosa del curso ante terceros.

### Criterios de Aceptación
- **Dado** que mi inscripción tiene estado `COMPLETED`, **cuando** hago clic en **Descargar certificado PDF**, **entonces** se descarga un PDF con mi nombre completo, nombre del curso, fecha de aprobación, nombre de la fundación y código único.
- **Dado** que aún no apruebo el examen final, **cuando** intento acceder a la descarga, **entonces** el botón no aparece y el backend rechaza la solicitud.

---

## HU27 — Reportes administrativos y exportación CSV/Excel
| Prioridad | Req. Base | Caso de Uso | Puntos | Sprint |
| :--- | :--- | :--- | :---: | :---: |
| Baja | RQ32 | CU27 | 5 | Sprint 5 |

**Como** Superusuario  
**Quiero** consultar reportes por rango de fechas (donaciones, usuarios Generales vs. Premium, finalización de cursos y uso agregado de chats IA) y exportarlos a CSV/Excel  
**Para** tomar decisiones administrativas y rendir cuentas de la fundación.

### Criterios de Aceptación
- **Dado** que selecciono un rango de fechas válido y hago clic en **Filtrar por fechas**, **cuando** existen datos, **entonces** visualizo las métricas agregadas (sin exponer datos clínicos identificables) y puedo descargarlas con **Exportar a CSV/Excel**.
- **Dado** que la fecha inicial es mayor que la fecha final, **cuando** filtro, **entonces** el sistema muestra un mensaje de error de validación.

---

## Historia Técnica de Prioridad BAJA (Transversal)

### HU-T06 — Cumplimiento de accesibilidad web WCAG 2.1 AA
| Prioridad | Req. Base | Puntos | Sprint |
| :--- | :--- | :---: | :---: |
| Baja | RQ33 | 5 | Sprint 5 |

**Como** usuario con necesidades de accesibilidad  
**Quiero** navegar la plataforma con teclado, buen contraste visual y compatibilidad con lectores de pantalla  
**Para** aprovechar todos los cursos y servicios de la fundación sin barreras.

- **Criterios de Aceptación:** Controles interactivos accesibles mediante `Tab`, etiquetas `aria-label` en formularios/botones y contraste mínimo `4.5:1` en textos principales.


---

### HU28 — Chat IA conversacional híbrido (ML + RAG limpio + Gemini API)
- **Prioridad:** Baja | **Req.:** `RQ34` | **Caso de Uso:** `CU28` | **Puntos:** 8
- **Historia:** Como **Usuario** (Estudiante, Docente o Superusuario), quiero conversar en burbujas paso a paso con el Asistente IA y que el Superusuario pueda activar opcionalmente Google Gemini API, para recibir orientación clara, empática y respaldada en los PDFs y el modelo ML de la Fundación sin textos crudos.
- **Criterios de Aceptación:**
  - **Dado** que abro `/asistente-ia` desde `/cursos`, el aula o la barra superior, **Cuando** acepto el aviso obligatorio y envío un mensaje libre o pulso un chip sugerido, **Entonces** el asistente responde de forma breve, hace preguntas de seguimiento si falta edad o tiempo de evolución, calcula el triaje ML (`RandomForest`) y ofrece el respaldo documental en un desplegable limpio.
  - **Dado** que el Superusuario guarda su `GEMINI_API_KEY` en `6. Chats IA & RAG`, **Cuando** un usuario conversa con el chat, **Entonces** las respuestas se generan con Gemini usando el contexto RAG/ML, y si no hay clave o falla la conexión, opera automáticamente el motor conversacional guiado local.

---

### HU29 — Optimización SEO completa y páginas públicas por curso
- **Prioridad:** Baja | **Req.:** `RQ35` | **Caso de Uso:** `CU29` | **Puntos:** 5
- **Historia:** Como **Superusuario** de la Fundación, quiero administrar la identidad SEO y que cada curso publicado tenga su propia página pública indexable (`/cursos/{id}-{slug}`), `sitemap.xml`, `robots.txt` y `JSON-LD`, para que las familias encuentren la plataforma y sus cursos orgánicamente en Google.
- **Criterios de Aceptación:**
  - **Dado** que publico un curso en `2. Administración de Cursos`, **Cuando** un buscador consulta `/sitemap.xml` o un visitante abre `/cursos/{id}-{slug}`, **Entonces** el curso aparece listado en el XML, muestra su temario público sin enlaces privados e inyecta metadatos Open Graph y esquema `Schema.org Course`.
  - **Dado** que actualizo la identidad SEO o el código de Google Search Console en `4. Configuración Global`, **Cuando** guardo los cambios, **Entonces** los metadatos dinámicos y el dominio base en `/sitemap.xml` y `/robots.txt` se actualizan inmediatamente.


