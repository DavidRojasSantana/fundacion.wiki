# Casos de Uso (CU01 – CU15)

---

## CU01 — Registrar estudiante

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Registrar estudiante |
| Descripción | Permite a una persona crear su cuenta de estudiante usando su correo electrónico como usuario. Al finalizar el registro, el sistema envía un código numérico de 6 dígitos al correo ingresado para validar su identidad. |
| Datos entrada | Correo electrónico, contraseña, confirmar contraseña, nombres, apellidos, teléfono (opcional) y aceptación de términos y política de datos |
| Datos salida | Cuenta creada en estado "Pendiente de verificación" y correo electrónico con código OTP de 6 dígitos |
| Actor | Estudiante (Visitante) |
| Requerimiento base | RQ01 |
| Precondiciones | El correo electrónico no debe estar registrado previamente en la plataforma |
| Postcondiciones | Se registra el usuario en base de datos en estado pendiente y se redirige a la pantalla de verificación de correo (CU02) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla de registro y digita los datos solicitados | 1.1 Mostrar formulario con campos: correo electrónico, contraseña, confirmar contraseña, nombres, apellidos, teléfono y casilla de términos |
| 2. Hace clic sobre el botón "REGISTRARSE" | |
| | 3. Validar que los campos obligatorios no estén vacíos y que acepte términos |
| | 4. Validar formato de correo electrónico, fortaleza de contraseña y coincidencia con confirmación |
| | 5. Verificar que el correo electrónico no exista en la base de datos |
| | 6. Cifrar la contraseña, guardar el usuario en estado "Pendiente de verificación" y generar código OTP de 6 dígitos con vigencia de 15 minutos |
| | 7. Enviar código de verificación al correo electrónico y mostrar mensaje de éxito redirigiendo a pantalla de verificación |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Campos obligatorios vacíos o términos sin aceptar | 3.1 Mensaje en pantalla: "Por favor complete todos los campos obligatorios y acepte los términos y condiciones" |
| | 3.2 Permanecer en la pantalla de registro resaltando los campos faltantes |
| 4. Formato de correo inválido o contraseñas no cumplen reglas | 4.1 Mensaje en pantalla: "Correo inválido o contraseña débil/no coincidente (mínimo 8 caracteres, mayúscula, minúscula y número)" |
| | 4.2 Volver al formulario para corregir los datos |
| 5. Correo electrónico ya registrado | 5.1 Mensaje en pantalla: "El correo electrónico ya se encuentra registrado en la plataforma" |
| | 5.2 Mostrar enlace para ir a iniciar sesión o recuperar contraseña |
| 7. Error al enviar el correo electrónico | 7.1 Registrar el error en logs y mostrar mensaje: "No fue posible enviar el código en este momento, intente reenviarlo" |
| | 7.2 Redirigir a pantalla de verificación con botón "Reenviar código" habilitado |

---

## CU02 — Verificar correo electrónico con código OTP

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Verificar correo electrónico con código OTP |
| Descripción | Permite al estudiante validar que el correo electrónico registrado le pertenece ingresando el código de 6 dígitos recibido en su bandeja de entrada. |
| Datos entrada | Código de verificación de 6 dígitos |
| Datos salida | Cuenta activada en estado "Activo" con rol Estudiante General |
| Actor | Estudiante |
| Requerimiento base | RQ02 |
| Precondiciones | Haber completado el registro (CU01) y tener una cuenta en estado "Pendiente de verificación" |
| Postcondiciones | La cuenta queda activa y habilitada para iniciar sesión |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Revisa su correo y digita el código de 6 dígitos en pantalla | 1.1 Mostrar campo para código de verificación y botones "VERIFICAR CUENTA", "REENVIAR CÓDIGO" y "SALIR" |
| 2. Hace clic sobre el botón "VERIFICAR CUENTA" | |
| | 3. Validar que el campo del código no esté vacío y tenga 6 dígitos |
| | 4. Validar que el código coincida con el generado para el usuario y no haya expirado (15 min) |
| | 5. Actualizar la cuenta a estado "Activo", marcar correo verificado y asignar rol Estudiante General |
| | 6. Mostrar mensaje de éxito "Correo verificado correctamente" y redirigir a la pantalla de inicio de sesión |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Código vacío o incompleto | 3.1 Mensaje en pantalla: "Debe ingresar el código de 6 dígitos" |
| | 3.2 Permanecer en la pantalla de verificación |
| 4. Código incorrecto | 4.1 Mensaje en pantalla: "Código de verificación incorrecto, valide nuevamente" |
| | 4.2 Incrementar contador de intentos fallidos y volver a pantalla de verificación |
| 4. Código expirado | 4.1 Mensaje en pantalla: "El código ha vencido, solicite uno nuevo" |
| | 4.2 Habilitar el botón "REENVIAR CÓDIGO" (con espera de 60 segundos entre reenvíos) |

---

## CU03 — Autenticar usuarios

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Autenticar usuarios |
| Descripción | Permite la autenticación de Estudiantes, Docentes y Superusuario mediante su correo electrónico y contraseña, redirigiendo a cada usuario según su rol. |
| Datos entrada | Correo electrónico (usuario) y contraseña |
| Datos salida | Sesión iniciada (token JWT) y redirección según rol |
| Actor | Estudiante / Docente / Superusuario |
| Requerimiento base | RQ03 |
| Precondiciones | Estar registrado correctamente, tener cuenta en estado "Activo" y correo verificado |
| Postcondiciones | Cargar ventana de estado de membresía (Estudiante), panel Docente o panel Superusuario |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Digita correo electrónico y contraseña | 1.1 Mostrar campos de correo electrónico, contraseña y botones "INGRESAR", "OLVIDÉ MI CONTRASEÑA" y "CREAR CUENTA" |
| 2. Hace clic sobre el botón "INGRESAR" | |
| | 3. Validar que los datos no estén vacíos |
| | 4. Validar credenciales contra la base de datos y verificar que la cuenta esté activa y con correo verificado |
| | 5. Generar sesión/token JWT y consultar el rol y estado de membresía del usuario |
| | 6. Mostrar mensaje de bienvenida y redirigir a la pantalla correspondiente al rol |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Datos vacíos | 3.1 Mensaje en pantalla: "Debe ingresar correo electrónico y contraseña" |
| | 3.2 Volver a la pantalla de inicio de sesión |
| 4. Credenciales incorrectas | 4.1 Mensaje en pantalla: "Correo electrónico y/o contraseña incorrectos, favor validar nuevamente" |
| | 4.2 Volver a la pantalla de inicio de sesión |
| 4. Cuenta pendiente de verificación | 4.1 Mensaje en pantalla: "Su correo aún no ha sido verificado" |
| | 4.2 Redirigir a la pantalla de verificación OTP (CU02) |
| 4. Cuenta inactiva o suspendida | 4.1 Mensaje en pantalla: "Su cuenta se encuentra inactiva o suspendida, contacte al administrador" |
| | 4.2 Permanecer en la pantalla de inicio de sesión |

---

## CU04 — Mostrar ventana de estado de membresía

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Mostrar ventana de estado de membresía |
| Descripción | Inmediatamente después de que un estudiante inicia sesión, el sistema muestra una ventana indicando si es Usuario General o Usuario Premium y las acciones disponibles según su plan. |
| Datos entrada | Sesión autenticada del estudiante |
| Datos salida | Ventana informativa con tipo de usuario (General o Premium), fecha de vencimiento (si aplica) y accesos rápidos |
| Actor | Estudiante |
| Requerimiento base | RQ04 |
| Precondiciones | El estudiante debe haber iniciado sesión correctamente (CU03) |
| Postcondiciones | El estudiante navega hacia el catálogo de cursos, módulo de donaciones, historial o cierra sesión |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Completa el inicio de sesión | 1.1 Consultar en base de datos el estado actual de membresía y fecha de vencimiento del estudiante |
| | 2. Verificar si la fecha de vencimiento Premium está vigente |
| | 3. Mostrar ventana indicando "Usuario General" (con botones "HACER DONACIÓN", "VER CURSOS", "SALIR") o "Usuario Premium" con fecha de vigencia (con botones "VER TODOS LOS CURSOS", "HISTORIAL DE DONACIONES", "SALIR") |
| 4. Hace clic en la opción deseada | 4.1 Redirigir a la pantalla seleccionada por el estudiante |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 2. Membresía Premium vencida al momento del ingreso | 2.1 Actualizar automáticamente el estado del usuario a "Usuario General" |
| | 2.2 Mostrar aviso en pantalla: "Su donación mensual ha vencido. Renueve su donación para recuperar acceso a cursos Premium" |

---

## CU05 — Crear usuarios (Estudiantes y Docentes)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Crear usuarios (Estudiantes y Docentes) |
| Descripción | Permite al Superusuario crear cuentas nuevas de Docentes o Estudiantes directamente desde el panel administrativo con toda su información específica. |
| Datos entrada | Rol (`Docente` o `Estudiante`), correo electrónico, nombres, apellidos, contraseña temporal, estado (`Activo`/`Inactivo`). Si es Docente: especialidad/área y biografía corta (opcional). Si es Estudiante: teléfono (opcional), tipo de membresía (`General`/`Premium`) y fecha fin Premium (si aplica) |
| Datos salida | Usuario creado en base de datos y mensaje de confirmación |
| Actor | Superusuario |
| Requerimiento base | RQ05 |
| Precondiciones | El Superusuario debe estar autenticado en el sistema |
| Postcondiciones | El nuevo usuario queda registrado y habilitado según el estado asignado |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona la opción "Crear usuario" y elige el rol (`Docente` o `Estudiante`) | 1.1 Desplegar formulario dinámico con los campos obligatorios y opcionales del rol seleccionado y botones "GUARDAR", "LIMPIAR" y "SALIR" |
| 2. Digita los datos del usuario y hace clic en "GUARDAR" | |
| | 3. Validar que los campos obligatorios no estén vacíos y el formato del correo sea válido |
| | 4. Validar que el correo electrónico no exista en el sistema |
| | 5. Cifrar la contraseña temporal, persistir el usuario en base de datos y registrar la acción en logs de auditoría |
| | 6. Mostrar mensaje de éxito "Usuario creado correctamente" |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Campos obligatorios vacíos o formato inválido | 3.1 Mensaje en pantalla: "Complete todos los campos obligatorios con formato válido" |
| | 3.2 Permanecer en el formulario conservando los datos ya ingresados |
| 4. Correo electrónico duplicado | 4.1 Mensaje en pantalla: "Ya existe un usuario registrado con ese correo electrónico" |
| | 4.2 Volver al formulario para corregir el correo |

---

## CU06 — Gestionar usuarios (Editar, Activar/Desactivar, Eliminar)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Gestionar usuarios (Estudiantes y Docentes) |
| Descripción | Permite al Superusuario listar, buscar, editar datos, cambiar el estado (activar/desactivar) o eliminar cuentas de Estudiantes y Docentes. |
| Datos entrada | Criterios de búsqueda/filtro, selección de usuario y nuevos datos (si edita) o confirmación de eliminación |
| Datos salida | Listado actualizado de usuarios y confirmación de la operación |
| Actor | Superusuario |
| Requerimiento base | RQ06 |
| Precondiciones | El Superusuario debe estar autenticado y deben existir usuarios registrados |
| Postcondiciones | Los cambios quedan persistidos en base de datos y registrados en auditoría |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa al módulo "Gestión de Usuarios" | 1.1 Mostrar tabla paginada de Estudiantes y Docentes con barra de búsqueda, filtros por rol/estado y botones "EDITAR", "ACTIVAR/DESACTIVAR", "ELIMINAR" y "SALIR" |
| 2. Selecciona un usuario y hace clic en "EDITAR" (o "ACTIVAR/DESACTIVAR" / "ELIMINAR") | 2.1 Si edita: cargar formulario con datos actuales. Si elimina: mostrar ventana modal de confirmación |
| 3. Modifica los datos y hace clic en "GUARDAR" (o confirma la eliminación) | |
| | 4. Validar los datos ingresados y que el Superusuario no se esté eliminando a sí mismo |
| | 5. Persistir la actualización o eliminación en base de datos y guardar log de auditoría |
| | 6. Mostrar mensaje de éxito y refrescar la tabla de usuarios |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Intento de eliminar la propia cuenta del Superusuario | 4.1 Mensaje en pantalla: "No puede eliminar su propia cuenta de Superusuario" |
| | 4.2 Cancelar la acción y volver al listado |
| 4. Datos inválidos o correo duplicado al editar | 4.1 Mensaje en pantalla: "Error en los datos ingresados o correo ya registrado" |
| | 4.2 Permanecer en el formulario de edición |

---

## CU07 — Crear curso

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Crear curso |
| Descripción | Permite al Docente crear un nuevo curso ingresando su información descriptiva y modalidad, quedando pendiente de clasificación (Gratuito o Premium) por parte del Superusuario. |
| Datos entrada | Título del curso, descripción, categoría, imagen de portada (opcional, JPG/PNG/WebP máx. 2 MB) y modalidad (`Videos YouTube`, `Videollamada en Vivo` o `Mixto`) |
| Datos salida | Curso creado en estado "Borrador / Pendiente de clasificación" |
| Actor | Docente |
| Requerimiento base | RQ07 |
| Precondiciones | El Docente debe estar autenticado con cuenta activa |
| Postcondiciones | El curso se guarda en la base de datos asociado al Docente y queda listo para agregar módulos (CU09) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona la opción "Crear curso" y digita los datos solicitados | 1.1 Mostrar formulario con campos de título, descripción, categoría, imagen de portada, modalidad y botones "GUARDAR CURSO", "AGREGAR MÓDULOS" y "SALIR" |
| 2. Hace clic sobre el botón "GUARDAR CURSO" | |
| | 3. Validar que los campos obligatorios no estén vacíos |
| | 4. Validar formato y tamaño de la imagen de portada (si se adjuntó) |
| | 5. Guardar el curso en base de datos asociado al Docente, en estado "Borrador" y sin permitir al Docente definir si es gratuito o de pago |
| | 6. Mostrar mensaje de éxito "Curso creado correctamente" y habilitar botón "AGREGAR MÓDULOS" |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Campos obligatorios vacíos | 3.1 Mensaje en pantalla: "Debe completar título, descripción, categoría y modalidad" |
| | 3.2 Volver al formulario |
| 4. Imagen con formato no permitido o peso mayor a 2 MB | 4.1 Mensaje en pantalla: "La imagen debe ser JPG, PNG o WebP y pesar máximo 2 MB" |
| | 4.2 Permitir seleccionar otro archivo sin perder el resto del formulario |

---

## CU08 — Gestionar cursos propios (Editar y Eliminar)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Gestionar cursos propios |
| Descripción | Permite al Docente consultar, editar la información o eliminar únicamente los cursos de su autoría. |
| Datos entrada | Selección de curso propio, nuevos datos (si edita) o confirmación de eliminación |
| Datos salida | Curso actualizado o eliminado en base de datos |
| Actor | Docente |
| Requerimiento base | RQ08 |
| Precondiciones | El Docente debe estar autenticado y tener al menos un curso creado |
| Postcondiciones | Se reflejan los cambios en el listado de cursos del Docente |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Mis Cursos" | 1.1 Mostrar únicamente los cursos creados por el Docente con botones "EDITAR", "GESTIONAR MÓDULOS", "ELIMINAR" y "SALIR" |
| 2. Hace clic en "EDITAR" o "ELIMINAR" sobre un curso | 2.1 Si edita: cargar datos actuales del curso. Si elimina: mostrar modal de confirmación |
| 3. Guarda los cambios o confirma la eliminación | |
| | 4. Validar propiedad del curso (que pertenezca al Docente) y validez de los datos |
| | 5. Actualizar o eliminar el curso en base de datos |
| | 6. Mostrar mensaje de éxito y refrescar el listado |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Curso con estudiantes inscritos activos al intentar eliminar | 4.1 Mensaje en pantalla: "Este curso tiene estudiantes inscritos; solicite al Superusuario archivarlo" |
| | 4.2 Cancelar eliminación y volver a "Mis Cursos" |
| 4. Campos obligatorios vacíos al editar | 4.1 Mensaje en pantalla: "No puede dejar campos obligatorios vacíos" |
| | 4.2 Volver al formulario de edición |

---

## CU09 — Gestionar módulos de un curso (YouTube / Meet / Zoom)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Gestionar módulos de un curso |
| Descripción | Permite al Docente agregar, editar y eliminar los módulos ordenados (`1..N`) de un curso, adjuntando enlaces de YouTube para clases grabadas o enlaces de Google Meet / Zoom con fecha y hora para clases en vivo. |
| Datos entrada | Número de orden, título del módulo, descripción, tipo de clase (`Video YouTube` o `Videollamada en Vivo`). Si es video: enlace de YouTube y duración (opcional). Si es en vivo: plataforma (`Google Meet` o `Zoom`), enlace de reunión, fecha, hora, zona horaria y duración |
| Datos salida | Módulo guardado en orden ascendente dentro del curso |
| Actor | Docente |
| Requerimiento base | RQ09 |
| Precondiciones | El Docente debe estar autenticado y haber creado el curso (CU07) |
| Postcondiciones | El módulo queda persistido y listo para configurar su pregunta de verificación (CU12) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Accede a "Gestionar módulos" de un curso y hace clic en "Agregar módulo" | 1.1 Mostrar lista actual de módulos ordenados y formulario con botones "GUARDAR MÓDULO", "EDITAR", "ELIMINAR" y "VOLVER AL CURSO" |
| 2. Digita el orden, título, descripción, selecciona tipo de clase y llena enlace YouTube o datos Meet/Zoom | |
| 3. Hace clic en "GUARDAR MÓDULO" | |
| | 4. Validar que los campos obligatorios no estén vacíos y que el número de orden no esté duplicado en el curso |
| | 5. Validar formato del enlace (URL válida de YouTube o de Google Meet / Zoom) |
| | 6. Guardar el módulo en base de datos y mostrar mensaje de éxito |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Número de orden duplicado o campos vacíos | 4.1 Mensaje en pantalla: "Complete todos los campos y verifique que el número de orden no esté repetido" |
| | 4.2 Volver al formulario del módulo |
| 5. Enlace de YouTube, Meet o Zoom inválido | 5.1 Mensaje en pantalla: "El enlace ingresado no corresponde a una URL válida de la plataforma seleccionada" |
| | 5.2 Resaltar campo de enlace para su corrección |

---

## CU10 — Administrar cursos y definir tipo de acceso (Gratuito / Premium)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Administrar cursos y definir tipo de acceso |
| Descripción | Permite exclusivamente al Superusuario revisar todos los cursos de la plataforma, decidir cuáles son Gratuitos y cuáles son De Pago (Premium), cambiar su estado de publicación, crear, editar o eliminar cursos. |
| Datos entrada | Selección de curso, tipo de acceso (`Gratuito` o `De Pago / Premium`), estado de publicación (`Borrador`, `Publicado`, `Archivado`) |
| Datos salida | Curso clasificado y actualizado en el catálogo oficial |
| Actor | Superusuario |
| Requerimiento base | RQ10 |
| Precondiciones | El Superusuario debe estar autenticado |
| Postcondiciones | El curso refleja su clasificación (Gratuito o Premium) y visibilidad en el catálogo de estudiantes |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa al panel "Administración de Cursos" | 1.1 Listar todos los cursos con su docente, módulos, tipo de acceso actual, estado y botones "CREAR CURSO", "EDITAR", "ELIMINAR" y "SALIR" |
| 2. Selecciona un curso, asigna `Gratuito` o `Premium` y el estado (`Publicado`/`Borrador`/`Archivado`) | |
| 3. Hace clic en "GUARDAR" | |
| | 4. Validar que si el estado es `Publicado`, el curso tenga al menos un módulo y evaluaciones configuradas |
| | 5. Persistir el cambio en base de datos y registrar en log de auditoría |
| | 6. Mostrar mensaje "Configuración del curso actualizada correctamente" |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Intento de publicar un curso sin módulos o sin evaluación | 4.1 Mensaje en pantalla: "No se puede publicar el curso porque no tiene módulos o evaluaciones configuradas" |
| | 4.2 Mantener el curso en estado "Borrador" |

---

## CU11 — Explorar catálogo e inscribirse a un curso

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Explorar catálogo e inscribirse a un curso |
| Descripción | Permite al estudiante visualizar los cursos publicados e inscribirse (asignarse) a las clases permitidas según su membresía (General o Premium). |
| Datos entrada | Filtros de búsqueda (opcional) y selección del curso al que desea inscribirse |
| Datos salida | Inscripción registrada con el Módulo 1 desbloqueado |
| Actor | Estudiante |
| Requerimiento base | RQ11 |
| Precondiciones | El estudiante debe estar autenticado y deben existir cursos en estado "Publicado" |
| Postcondiciones | El estudiante queda inscrito en el curso y puede iniciar el Módulo 1 (CU13) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa al "Catálogo de Cursos" | 1.1 Mostrar cursos publicados con título, descripción, docente, imagen, modalidad, cantidad de módulos, etiqueta (`Gratuito`/`Premium`) y botón "INSCRIBIRSE" |
| 2. Hace clic en "INSCRIBIRSE" sobre un curso | |
| | 3. Verificar si el estudiante ya está inscrito en ese curso |
| | 4. Verificar si el curso es `Gratuito` o si el estudiante posee membresía `Premium` vigente |
| | 5. Registrar la inscripción en base de datos y habilitar el Módulo 1 en `module_progress` |
| | 6. Mostrar mensaje "Inscripción exitosa" y redirigir a la pantalla del curso |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Estudiante ya inscrito | 3.1 Mensaje en pantalla: "Ya se encuentra inscrito en este curso" |
| | 3.2 Redirigir directamente a la pantalla del curso en su módulo actual |
| 4. Estudiante General intenta inscribirse en curso Premium | 4.1 Mensaje en pantalla: "Este curso es exclusivo para usuarios Premium. Realice una donación mensual para acceder" |
| | 4.2 Mostrar botón "IR A DONACIONES" (CU14) |

---

## CU12 — Configurar evaluaciones autocalificables y examen final

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Configurar evaluaciones autocalificables y examen final |
| Descripción | Permite al Docente crear y editar las preguntas autocalificables de verificación para cada módulo y el examen final del curso. |
| Datos entrada | Enunciado de pregunta, tipo autocalificable (`Selección múltiple única`, `Selección múltiple múltiple`, `Verdadero/Falso`), opciones de respuesta (mínimo 2), respuesta(s) correcta(s), puntaje mínimo de aprobación. Para examen final: título, instrucciones (opcional) e intentos permitidos |
| Datos salida | Banco de preguntas autocalificables guardado para el módulo o examen final |
| Actor | Docente |
| Requerimiento base | RQ12 |
| Precondiciones | El Docente debe estar autenticado y el curso/módulo debe existir |
| Postcondiciones | Las evaluaciones quedan disponibles para calificar automáticamente a los estudiantes |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona un módulo o "Examen Final" y hace clic en "Configurar evaluación" | 1.1 Mostrar formulario de preguntas autocalificables con botones "AGREGAR PREGUNTA", "EDITAR", "ELIMINAR", "GUARDAR EVALUACIÓN" y "VOLVER" |
| 2. Ingresa enunciado, tipo, opciones, marca la(s) respuesta(s) correcta(s) y puntaje mínimo | |
| 3. Hace clic en "GUARDAR EVALUACIÓN" | |
| | 4. Validar que exista al menos 1 pregunta, mínimo 2 opciones por pregunta y al menos 1 respuesta correcta marcada |
| | 5. Guardar la evaluación en base de datos y mostrar mensaje de éxito |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Pregunta sin opciones suficientes o sin respuesta correcta marcada | 4.1 Mensaje en pantalla: "Cada pregunta debe tener al menos 2 opciones y una respuesta correcta seleccionada" |
| | 4.2 Resaltar la pregunta incompleta para su corrección |

---

## CU13 — Cursar módulos secuenciales y presentar evaluaciones

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Cursar módulos secuenciales y presentar evaluaciones |
| Descripción | Permite al estudiante visualizar las clases en orden estrictamente ascendente (`1 -> 2 -> ... -> N`), responder la evaluación autocalificable de cada módulo para desbloquear el siguiente y finalmente presentar el examen final. |
| Datos entrada | Selección de módulo desbloqueado y respuestas seleccionadas en la evaluación del módulo o examen final |
| Datos salida | Calificación inmediata, desbloqueo del siguiente módulo o finalización del curso |
| Actor | Estudiante |
| Requerimiento base | RQ13 |
| Precondiciones | El estudiante debe estar inscrito en el curso (CU11); si es curso Premium, debe tener membresía vigente |
| Postcondiciones | Se actualiza el progreso del estudiante y, al aprobar el examen final, el curso pasa a estado "Completado" |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Abre un curso inscrito y selecciona el módulo actual desbloqueado | 1.1 Validar en backend que todos los módulos anteriores estén aprobados y mostrar el video embebido de YouTube o los datos de la sesión Meet/Zoom |
| 2. Visualiza la clase y hace clic en "PRESENTAR PREGUNTA / EVALUACIÓN DEL MÓDULO" | 2.1 Cargar las preguntas autocalificables del módulo |
| 3. Selecciona sus respuestas y hace clic en "ENVIAR RESPUESTAS" | |
| | 4. Calificar automáticamente comparando contra las respuestas correctas configuradas |
| | 5. Si aprueba el puntaje mínimo: marcar módulo completado y desbloquear el siguiente módulo (o el botón "PRESENTAR EXAMEN FINAL" si era el último módulo) |
| 6. Al completar el último módulo, presenta el Examen Final y envía respuestas | 6.1 Calificar automáticamente el examen final; si aprueba, marcar el curso como "Completado" y mostrar la calificación final |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 1. Intento de acceder a un módulo superior bloqueado (ej. Módulo 7 sin completar 1–6) | 1.1 Bloquear el acceso en frontend y backend y mostrar mensaje: "Debe completar y aprobar el módulo anterior para desbloquear este contenido" |
| 1. Membresía Premium vencida al intentar continuar un curso de pago | 1.1 Bloquear contenido y mostrar mensaje: "Su membresía Premium ha vencido. Renueve su donación para continuar" con botón "IR A DONACIONES" |
| 5. Estudiante no alcanza el puntaje mínimo en el módulo | 5.1 Mostrar puntaje obtenido y mensaje: "No alcanzó el puntaje mínimo. Revise nuevamente el contenido e intente de nuevo" |
| | 5.2 Mantener bloqueado el siguiente módulo |
| 6. Estudiante reprueba el examen final y supera el límite de intentos | 6.1 Mensaje en pantalla: "Ha alcanzado el límite de intentos permitidos. Contacte a su docente mediante mensajería" |

---

## CU14 — Realizar donación mensual (monto fijo + adicional)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Realizar donación mensual |
| Descripción | Permite al estudiante realizar una donación mensual por el monto fijo base establecido por la fundación, con la opción de sumar un monto adicional voluntario, para obtener acceso Premium durante 30 días. |
| Datos entrada | Monto fijo base (solo lectura), monto adicional voluntario (opcional, >= 0), método de pago, nombre del donante, tipo y número de documento, correo para recibo; si es pago manual: número de referencia, fecha de pago y comprobante adjunto (PDF/JPG/PNG máx. 5 MB) |
| Datos salida | Transacción creada en pasarela de pagos o registro en estado "Pendiente de verificación" |
| Actor | Estudiante |
| Requerimiento base | RQ14 |
| Precondiciones | El estudiante debe estar autenticado |
| Postcondiciones | Se registra la intención de donación y se inicia la verificación del pago (CU15) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Donaciones / Hacerse Premium" | 1.1 Consultar el monto fijo base en `system_settings` y mostrar formulario con campo de monto adicional voluntario, cálculo de monto total y botones "PAGAR / DONAR" y "CANCELAR" |
| 2. Digita monto adicional (si desea), selecciona método de pago y completa datos del donante | 2.1 Recalcular en tiempo real `monto_total = monto_fijo_base + monto_adicional_voluntario` |
| 3. Hace clic en "PAGAR / DONAR" | |
| | 4. Validar campos obligatorios, que el monto adicional no sea negativo y (si es manual) formato/tamaño del comprobante |
| | 5. Crear registro de donación en estado "Pendiente" y redirigir a la pasarela de pagos (o confirmar recepción del comprobante manual) |
| | 6. Mostrar pantalla de estado de transacción |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Campos obligatorios vacíos o monto adicional negativo | 4.1 Mensaje en pantalla: "Verifique los datos obligatorios; el monto adicional debe ser mayor o igual a cero" |
| | 4.2 Volver al formulario |
| 4. Comprobante manual inválido o mayor a 5 MB | 4.1 Mensaje en pantalla: "El comprobante debe ser PDF, JPG o PNG con peso máximo de 5 MB" |
| | 4.2 Permitir cargar otro archivo |
| 5. Error de comunicación con la pasarela de pagos | 5.1 Mensaje en pantalla: "No fue posible conectar con la pasarela de pagos, intente nuevamente más tarde" |

---

## CU15 — Verificar pago y gestionar vigencia mensual Premium

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Verificar pago y gestionar vigencia mensual Premium |
| Descripción | Valida automáticamente las transacciones recibidas desde el webhook de la pasarela de pagos (o manualmente por el Superusuario) para activar el estado Premium por 30 días, y revierte automáticamente a General cuando finaliza el periodo sin renovación. |
| Datos entrada | Notificación webhook firmada de la pasarela de pagos (ID transacción y estado) o decisión manual del Superusuario (`Aprobar`/`Rechazar`) |
| Datos salida | Membresía actualizada (`Premium` por 30 días o revertida a `General` al vencer) |
| Actor | Sistema (Pasarela / Scheduler) y Superusuario |
| Requerimiento base | RQ15 |
| Precondiciones | Debe existir un registro de donación en estado "Pendiente" (CU14) |
| Postcondiciones | El usuario obtiene acceso inmediato a los cursos de pago durante 30 días y queda registrado en su historial |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. La pasarela envía notificación webhook (o el Superusuario revisa pagos manuales pendientes) | 1.1 Validar autenticidad/firma del webhook (o rol Superusuario) |
| 2. Se recibe confirmación de pago `Aprobado` | |
| | 3. Actualizar la donación a estado `Aprobado`, fijar `period_start` (hoy) y `period_end` (+30 días) |
| | 4. Actualizar al usuario a membresía `Premium` con fecha de expiración +30 días |
| | 5. Disparar correo de confirmación de pago (CU21) |
| | 6. Proceso diario automático (`@Scheduled`): revisar usuarios Premium con `premium_expires_at < hoy` y cambiarlos automáticamente a `General` |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 1. Firma de webhook inválida | 1.1 Rechazar solicitud con HTTP 401 y registrar alerta en logs de seguridad |
| 2. Pago rechazado o cancelado | 2.1 Marcar la donación como `Rechazado` sin modificar el estado `General` del usuario y notificar al estudiante |

## CU16 — Consultar historial de donaciones y descargar recibo

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Consultar historial de donaciones y descargar recibo |
| Descripción | Permite al estudiante revisar todas las donaciones mensuales que ha realizado, ver su estado y vigencia, y descargar el recibo en formato PDF de los pagos aprobados. |
| Datos entrada | Sesión del estudiante y clic en "Descargar recibo PDF" (opcional) |
| Datos salida | Tabla paginada con historial de donaciones y archivo PDF descargable |
| Actor | Estudiante |
| Requerimiento base | RQ19 |
| Precondiciones | El estudiante debe estar autenticado |
| Postcondiciones | El estudiante visualiza sus transacciones o descarga su comprobante PDF |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Historial de Donaciones" | 1.1 Consultar las donaciones del estudiante y mostrar tabla con: ID transacción, fecha/hora, monto fijo, monto adicional, monto total, método de pago, periodo cubierto, estado y botones "DESCARGAR RECIBO PDF" y "SALIR" |
| 2. Hace clic en "DESCARGAR RECIBO PDF" en una donación aprobada | |
| | 3. Validar que la donación pertenezca al estudiante y esté en estado `Aprobado` |
| | 4. Generar y descargar el comprobante en formato PDF |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 1. El estudiante no ha realizado donaciones | 1.1 Mensaje en pantalla: "Aún no registra donaciones" con botón "HACER DONACIÓN" |
| 4. Error al generar el archivo PDF | 4.1 Mensaje en pantalla: "No se pudo generar el recibo en este momento, intente nuevamente" |

---

## CU17 — Enviar y responder mensajes asíncronos por curso

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Enviar y responder mensajes asíncronos por curso |
| Descripción | Permite la comunicación interna por mensajes entre estudiantes inscritos y el docente del curso mediante hilos organizados por curso (sin requerir chat en vivo). |
| Datos entrada | Curso relacionado, destinatario (docente o estudiante inscrito), asunto (máx. 120 caracteres), cuerpo del mensaje (máx. 2000 caracteres) y archivo adjunto opcional (PDF/JPG/PNG máx. 5 MB) |
| Datos salida | Mensaje almacenado en el hilo del curso con estado "No leído" para el destinatario |
| Actor | Estudiante / Docente |
| Requerimiento base | RQ20 |
| Precondiciones | El actor debe estar autenticado; el estudiante debe estar inscrito en el curso del docente |
| Postcondiciones | El mensaje queda visible en la bandeja de ambos usuarios y dispara aviso por correo (CU21) |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Mensajes" y selecciona "Nuevo mensaje" o un hilo existente | 1.1 Mostrar lista de hilos por curso (indicando `Leído`/`No leído`) y botones "ENVIAR MENSAJE", "RESPONDER" y "SALIR" |
| 2. Selecciona curso, destinatario, escribe asunto, contenido y adjunta archivo (opcional) | |
| 3. Hace clic en "ENVIAR MENSAJE" (o "RESPONDER") | |
| | 4. Validar que el estudiante esté inscrito en ese curso y que asunto/cuerpo no estén vacíos |
| | 5. Validar formato y tamaño del adjunto (si existe) |
| | 6. Guardar el mensaje en base de datos, mostrar mensaje "Mensaje enviado" y notificar por correo al destinatario |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Campos obligatorios vacíos o límite de caracteres excedido | 4.1 Mensaje en pantalla: "Debe ingresar asunto y mensaje dentro del límite permitido" |
| | 4.2 Permanecer en la pantalla de redacción |
| 5. Archivo adjunto no permitido o mayor a 5 MB | 5.1 Mensaje en pantalla: "Solo se permiten archivos PDF, JPG o PNG de máximo 5 MB" |

---

## CU18 — Recuperar contraseña

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Recuperar contraseña |
| Descripción | Permite a cualquier usuario restablecer su contraseña olvidada mediante un código temporal enviado a su correo electrónico registrado. |
| Datos entrada | Paso 1: correo electrónico. Paso 2: código temporal, nueva contraseña y confirmar nueva contraseña |
| Datos salida | Contraseña actualizada y cifrada en base de datos |
| Actor | Estudiante / Docente / Superusuario |
| Requerimiento base | RQ21 |
| Precondiciones | El usuario debe tener una cuenta registrada en el sistema |
| Postcondiciones | El usuario puede iniciar sesión con su nueva contraseña |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Hace clic en "Olvidé mi contraseña" y digita su correo electrónico | 1.1 Mostrar formulario con campo correo y botones "ENVIAR CÓDIGO" y "CANCELAR" |
| 2. Hace clic en "ENVIAR CÓDIGO" | 2.1 Validar formato del correo; si existe, generar código temporal (15 min) y enviarlo por correo |
| | 2.2 Mostrar mensaje genérico de confirmación y pasar a pantalla de restablecimiento |
| 3. Digita código recibido, nueva contraseña, confirmación y hace clic en "RESTABLECER CONTRASEÑA" | |
| | 4. Validar código vigente, fortaleza de la contraseña y coincidencia |
| | 5. Actualizar contraseña cifrada, invalidar el código y mostrar mensaje de éxito redirigiendo a login |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 4. Código incorrecto o vencido | 4.1 Mensaje en pantalla: "El código es inválido o ha expirado, solicite uno nuevo" |
| 4. Contraseña débil o no coincidente | 4.1 Mensaje en pantalla: "La contraseña debe tener mínimo 8 caracteres, mayúscula, minúscula y número, y coincidir en ambos campos" |

---

## CU19 — Actualizar perfil de usuario

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Actualizar perfil de usuario |
| Descripción | Permite al usuario consultar y modificar sus datos personales básicos (nombres, apellidos, teléfono y contraseña). |
| Datos entrada | Nombres, apellidos, teléfono y opcionalmente contraseña actual + nueva contraseña |
| Datos salida | Perfil actualizado en base de datos |
| Actor | Estudiante / Docente / Superusuario |
| Requerimiento base | RQ22 |
| Precondiciones | El usuario debe estar autenticado |
| Postcondiciones | Los nuevos datos quedan guardados y visibles en la cuenta |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Mi Perfil" | 1.1 Cargar los datos actuales del usuario y mostrar botones "GUARDAR CAMBIOS" y "SALIR" |
| 2. Edita nombres, apellidos, teléfono o contraseña y hace clic en "GUARDAR CAMBIOS" | |
| | 3. Validar campos obligatorios y (si cambia contraseña) verificar contraseña actual y fortaleza de la nueva |
| | 4. Persistir cambios en base de datos y mostrar mensaje "Perfil actualizado correctamente" |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Contraseña actual incorrecta | 3.1 Mensaje en pantalla: "La contraseña actual ingresada no es correcta" |
| | 3.2 Volver a la pantalla de perfil |
| 3. Campos obligatorios vacíos | 3.1 Mensaje en pantalla: "Nombres y apellidos son obligatorios" |

---

## CU20 — Consultar seguimiento académico de estudiantes

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Consultar seguimiento académico de estudiantes |
| Descripción | Permite al Docente (en sus cursos) y al Superusuario (en todos los cursos) consultar el listado de estudiantes inscritos, su avance módulo a módulo y sus calificaciones. |
| Datos entrada | Selección de curso y filtros opcionales |
| Datos salida | Tabla de progreso académico por estudiante (membresía, módulo actual, porcentaje de avance, calificaciones y estado final) |
| Actor | Docente / Superusuario |
| Requerimiento base | RQ23 |
| Precondiciones | El actor debe estar autenticado y el curso debe existir |
| Postcondiciones | El actor visualiza el desempeño de los estudiantes inscritos |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona un curso y entra a "Seguimiento de Estudiantes" | 1.1 Validar permisos del actor sobre el curso |
| | 2. Consultar inscripciones, progreso por módulo y resultados de examen final |
| | 3. Mostrar tabla con botones "VER DETALLE" y "SALIR" |
| 4. Hace clic en "VER DETALLE" de un estudiante | 4.1 Mostrar el desglose de módulos completados y calificaciones obtenidas |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 2. El curso aún no tiene estudiantes inscritos | 2.1 Mensaje en pantalla: "Este curso aún no tiene estudiantes inscritos" |

---

## CU21 — Enviar notificaciones automáticas por correo

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Enviar notificaciones automáticas por correo |
| Descripción | El sistema envía correos electrónicos automáticos ante eventos clave: pago aprobado, aviso de vencimiento Premium (3 días antes), nuevo mensaje interno y recordatorio de clase en vivo. |
| Datos entrada | Evento disparador, destinatario (correo) y datos de la plantilla |
| Datos salida | Correo electrónico enviado y registro en log de envíos |
| Actor | Sistema |
| Requerimiento base | RQ24 |
| Precondiciones | Servicio SMTP configurado correctamente en variables de entorno |
| Postcondiciones | El usuario recibe el aviso oportuno en su correo electrónico |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ocurre un evento del sistema (pago aprobado, nuevo mensaje o tarea programada diaria) | 1.1 Identificar usuarios destinatarios y seleccionar la plantilla de correo correspondiente |
| | 2. Construir el asunto y cuerpo del correo con los datos del evento |
| | 3. Enviar el correo de forma asíncrona mediante Spring Mail |
| | 4. Registrar resultado del envío en los logs del sistema |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Falla temporal del servidor SMTP | 3.1 Registrar el error en logs y programar reintento automático (hasta 3 intentos) sin bloquear la operación principal del usuario |

---

## CU22 — Configurar monto base de donación y categorías

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Configurar monto base de donación y categorías |
| Descripción | Permite al Superusuario definir o actualizar el valor del monto fijo mensual de la donación y administrar las categorías de cursos disponibles en la plataforma. |
| Datos entrada | Monto fijo mensual base (numérico > 0) y lista de categorías de cursos |
| Datos salida | Configuración global actualizada en `system_settings` |
| Actor | Superusuario |
| Requerimiento base | RQ25 |
| Precondiciones | El Superusuario debe estar autenticado |
| Postcondiciones | Todas las nuevas donaciones tomarán el nuevo monto fijo base actualizado |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa a la pantalla "Configuración Global" | 1.1 Mostrar monto fijo mensual actual, categorías y botones "GUARDAR CONFIGURACIÓN" y "SALIR" |
| 2. Modifica el monto base o agrega/edita categorías y hace clic en "GUARDAR CONFIGURACIÓN" | |
| | 3. Validar que el monto sea numérico y mayor que cero, y que las categorías no estén vacías ni duplicadas |
| | 4. Persistir cambios en base de datos, registrar en auditoría y mostrar mensaje de éxito |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Monto menor o igual a cero o categoría vacía | 3.1 Mensaje en pantalla: "El monto fijo mensual debe ser mayor a cero y las categorías no pueden estar vacías" |
| | 3.2 Permanecer en la pantalla de configuración |


## CU23 — Crear y administrar chats de IA y documentación

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Crear y administrar chats de IA y documentación |
| Descripción | Permite exclusivamente al Superusuario crear, editar, activar/desactivar y eliminar asistentes de IA (iniciando con Fonoaudiología y futuros chats), definir si su acceso es Gratuito o Solo Premium y cargar la documentación oficial validada. |
| Datos entrada | Nombre del chat, especialidad/temática, descripción, tipo de acceso (`Gratuito / Todos` o `Solo Premium`), texto obligatorio de descargo de responsabilidad, archivos de documentación (`PDF`, `DOCX`, `TXT`, `CSV` anonimizados) y estado (`Activo`/`Inactivo`) |
| Datos salida | Chat de IA creado/actualizado y documentos enviados a proceso de indexación (CU25) |
| Actor | Superusuario |
| Requerimiento base | RQ28 |
| Precondiciones | El Superusuario debe estar autenticado y contar con documentación validada y anonimizada |
| Postcondiciones | El chat queda disponible para los usuarios según el tipo de acceso definido |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa al módulo "Gestión de Chats IA" y selecciona "Crear chat" (o edita uno existente) | 1.1 Mostrar formulario con campos del chat, selector de acceso (`Gratuito`/`Premium`), cargador de documentos y botones "CREAR CHAT", "EDITAR", "CARGAR/REINDEXAR DOCUMENTACIÓN", "ELIMINAR" y "SALIR" |
| 2. Digita los datos, adjunta la documentación oficial y hace clic en "CREAR CHAT" | |
| | 3. Validar campos obligatorios, texto de descargo de responsabilidad y formato de archivos adjuntos |
| | 4. Guardar la configuración del chat en base de datos y almacenar los documentos |
| | 5. Invocar al microservicio Python para indexar la documentación (CU25) y mostrar mensaje de éxito |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 3. Campos obligatorios vacíos o falta texto de descargo | 3.1 Mensaje en pantalla: "Complete todos los campos obligatorios incluyendo el aviso de descargo de responsabilidad" |
| 3. Archivo en formato no soportado | 3.1 Mensaje en pantalla: "Solo se permiten archivos PDF, DOCX, TXT o CSV" |

---

## CU24 — Consultar chat con IA / ML (Fonoaudiología y otros)

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Consultar chat con IA / ML (Fonoaudiología) |
| Descripción | Permite al usuario autorizado interactuar con el asistente de IA en fonoaudiología (u otros chats creados por el Superusuario) para recibir orientación preliminar y respuestas basadas en la documentación oficial, dejando siempre claro que no reemplaza a un especialista. |
| Datos entrada | Aceptación obligatoria del aviso de no diagnóstico, rango de edad del paciente, área de consulta (`Habla/Pronunciación`, `Lenguaje`, `Voz`, `Deglución`, `Audición`, `Otro`), síntomas principales, tiempo de evolución y pregunta adicional |
| Datos salida | Valoración orientativa preliminar (nivel de prioridad sugerido) y respuesta conversacional respaldada en documentación oficial con aviso de descargo al pie |
| Actor | Estudiante (según acceso Gratuito o Premium definido por Superusuario) |
| Requerimiento base | RQ29 |
| Precondiciones | El usuario debe estar autenticado, el chat debe estar activo y el usuario debe cumplir el tipo de acceso (`Gratuito` o `Premium`) |
| Postcondiciones | Se guarda el historial privado de la conversación y se entrega la orientación al usuario |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Selecciona el chat (ej. "Asistente de Fonoaudiología") | 1.1 Validar que el usuario tenga permiso según membresía (`General`/`Premium`) |
| | 2. Mostrar aviso obligatorio indicando que la herramienta es solo orientativa y **no reemplaza a un especialista**, con casilla de aceptación |
| 3. Marca la casilla de aceptación, llena los datos de orientación (edad, área, síntomas, tiempo de evolución, pregunta) y hace clic en "OBTENER ORIENTACIÓN" | |
| | 4. Validar aceptación del aviso y campos obligatorios |
| | 5. Enviar solicitud desde Spring Boot al microservicio Python (ML + RAG) |
| | 6. Mostrar la orientación preliminar y respuesta basada en la documentación oficial, incluyendo el descargo de responsabilidad al pie y botones "ENVIAR CONSULTA", "NUEVA CONVERSACIÓN" y "SALIR" |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 1. Usuario General intenta abrir un chat configurado como `Solo Premium` | 1.1 Mensaje en pantalla: "Este asistente es exclusivo para usuarios Premium" con botón "IR A DONACIONES" |
| 4. Usuario no marca la casilla de aceptación del descargo | 4.1 Bloquear envío y mostrar mensaje: "Debe aceptar el aviso informativo antes de utilizar el asistente" |
| 5. Microservicio de IA temporalmente no disponible | 5.1 Mensaje en pantalla: "El asistente no está disponible en este momento, intente nuevamente más tarde" |

---

## CU25 — Indexar documentación (RAG) y entrenar modelo ML

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Indexar documentación (RAG) y entrenar modelo ML |
| Descripción | Procesa los documentos oficiales subidos por el Superusuario para generar vectores semánticos (RAG) en PostgreSQL (`pgvector`) y entrena/actualiza el modelo supervisado de Machine Learning a partir de casos estructurados anonimizados. |
| Datos entrada | Documentos oficiales (`PDF`, `DOCX`, `TXT`) para RAG y/o tabla `CSV` de casos anonimizados etiquetados por especialistas para ML |
| Datos salida | Fragmentos vectorizados en `ai_document_chunks` y archivo de modelo ML versionado (`.joblib`) con métricas de validación |
| Actor | Sistema (Microservicio Python) / Superusuario |
| Requerimiento base | RQ30 |
| Precondiciones | El Superusuario ha cargado documentación válida desde CU23 |
| Postcondiciones | El chat queda actualizado con el nuevo conocimiento documental y/o modelo ML |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Superusuario hace clic en "CARGAR / REINDEXAR DOCUMENTACIÓN" | 1.1 Spring Boot notifica al microservicio Python el ID del chat y los archivos cargados |
| | 2. Extraer texto limpio de los documentos, dividir en fragmentos (*chunks*) y generar vectores (*embeddings*) |
| | 3. Almacenar vectores en PostgreSQL (`pgvector`) y marcar documento como `INDEXED` |
| | 4. Si se cargó dataset `CSV` de casos etiquetados: dividir 80/20, entrenar modelo supervisado (`scikit-learn`), evaluar métricas y guardar versión del modelo |
| | 5. Devolver estado de finalización al panel del Superusuario |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 2. PDF escaneado sin texto legible o archivo corrupto | 2.1 Marcar documento en estado `ERROR` y mostrar mensaje: "No se pudo extraer texto del archivo; verifique que no esté protegido o dañado" |
| 4. Dataset CSV sin columnas requeridas o con muy pocos registros | 4.1 Mantener la versión anterior del modelo activa y mostrar detalle de las columnas faltantes |

---

## CU26 — Descargar certificado PDF de finalización

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Descargar certificado PDF de finalización |
| Descripción | Permite al estudiante generar y descargar un certificado oficial en formato PDF una vez aprobado el examen final de un curso. |
| Datos entrada | Selección de curso completado y clic en "DESCARGAR CERTIFICADO PDF" |
| Datos salida | Archivo PDF con nombre del estudiante, curso, fecha de aprobación, nombre de la fundación y código único de verificación |
| Actor | Estudiante |
| Requerimiento base | RQ31 |
| Precondiciones | El estudiante debe estar autenticado y haber aprobado el examen final del curso (CU13) |
| Postcondiciones | El estudiante obtiene su certificado descargado en PDF |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Abre un curso en estado "Completado" y hace clic en "DESCARGAR CERTIFICADO PDF" | 1.1 Verificar en base de datos que la inscripción tenga estado `COMPLETED` |
| | 2. Generar (o recuperar) código único de verificación del certificado |
| | 3. Construir el documento PDF con los datos oficiales y entregarlo para descarga |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 1. El estudiante intenta descargar certificado sin aprobar el examen final | 1.1 Bloquear descarga y mostrar mensaje: "Debe completar todos los módulos y aprobar el examen final para obtener el certificado" |

---

## CU27 — Consultar y exportar reportes administrativos

### Identificación

| Campo | Información |
| :--- | :--- |
| Autor | David Rojas |
| Nombre | Consultar y exportar reportes administrativos |
| Descripción | Permite al Superusuario consultar indicadores clave de la fundación (donaciones mensuales, usuarios Generales vs. Premium, finalización de cursos y uso agregado de chats IA) y exportarlos a CSV/Excel. |
| Datos entrada | Rango de fechas (`fecha_inicio`, `fecha_fin`) y tipo de reporte |
| Datos salida | Tablas/gráficos de métricas en pantalla y archivo descargable en formato CSV/Excel |
| Actor | Superusuario |
| Requerimiento base | RQ32 |
| Precondiciones | El Superusuario debe estar autenticado |
| Postcondiciones | El Superusuario visualiza los indicadores o descarga el reporte filtrado |

### Flujo

| Actor | Sistema |
| :--- | :--- |
| 1. Ingresa al panel "Reportes" | 1.1 Mostrar filtros de fecha, selector de reporte y botones "FILTRAR POR FECHAS", "EXPORTAR A CSV/EXCEL" y "SALIR" |
| 2. Selecciona el rango de fechas y hace clic en "FILTRAR POR FECHAS" | 2.1 Consultar métricas agregadas en base de datos (sin exponer datos clínicos identificables del chat) y mostrar resultados en pantalla |
| 3. Hace clic en "EXPORTAR A CSV/EXCEL" | 3.1 Generar y descargar el archivo con los datos filtrados |

### Excepciones

| Paso | Solución |
| :--- | :--- |
| 2. Fecha inicial mayor a fecha final | 2.1 Mensaje en pantalla: "La fecha inicial no puede ser posterior a la fecha final" |
| 2. No existen datos en el rango seleccionado | 2.1 Mensaje en pantalla: "No se encontraron registros para el rango de fechas seleccionado" |


---

## CU28 — Conversar con el Asistente IA Híbrido y configurar motor Gemini

| Campo | Detalle |
| :--- | :--- |
| **Código / Requerimiento** | `CU28` / `RQ34` (Prioridad Baja — Fase 3) |
| **Autor** | David Rojas |
| **Actores** | Estudiante, Docente, Superusuario |
| **Descripción** | Permite mantener una conversación interactiva por burbujas con cualquier asistente IA activo (desde el catálogo de Cursos, Aula Virtual o barra superior), combinando triaje Machine Learning (`RandomForest`), búsqueda documental RAG limpia (`pgvector`) y motor híbrido (Google Gemini API configurable por el Superusuario o respaldo conversacional local). |
| **Precondiciones** | Usuario autenticado; al menos un asistente IA activo. |

### Flujo Principal
| Actor | Sistema |
| :--- | :--- |
| 1. Accede al asistente desde `/cursos`, el aula del curso o `/asistente-ia` y selecciona el chat deseado. | 2. Muestra la ventana de chat con el aviso de responsabilidad obligatorio y saludo inicial. |
| 3. Pulsa **"Acepto el aviso · Iniciar chat ahora"**. | 4. Habilita el campo de texto y los chips de respuesta rápida. |
| 5. Escribe su consulta o pulsa un chip sugerido. | 6. Extrae contexto (edad, área, evolución), consulta fragmentos limpios en `pgvector`, ejecuta el modelo `RandomForest` cuando hay contexto suficiente y redacta una respuesta breve y empática (vía Gemini API o motor guiado local) con pregunta de seguimiento y respaldo documental desplegable. |
| 7. *(Superusuario)* En `6. Chats IA & RAG`, configura o limpia la `GEMINI_API_KEY` y el modelo Gemini. | 8. Persiste la clave en `configuracion_sistema` (mostrándola enmascarada), registra `LogAuditoria` y activa el motor en tiempo real sin reiniciar contenedores. |

### Excepciones
- **E1 (Sin aceptar aviso):** El backend rechaza el envío con `DISCLAIMER_REQUERIDO`.
- **E2 (Chat Premium y Estudiante General):** Devuelve `REQUIERE_PREMIUM` y ofrece botón **"Hacerme Premium"**.
- **E3 (Fallo de red o sin API Key Gemini):** Aplica automáticamente el motor conversacional guiado local sin interrumpir al usuario.

---

## CU29 — Administrar identidad SEO, sitemap dinámico y vista pública de cursos

| Campo | Detalle |
| :--- | :--- |
| **Código / Requerimiento** | `CU29` / `RQ35` (Prioridad Baja — Fase 3) |
| **Autor** | David Rojas |
| **Actores** | Superusuario, Visitante / Buscadores (Googlebot) |
| **Descripción** | Permite al Superusuario administrar en caliente los parámetros SEO y Google Search Console, mientras el sistema expone `/sitemap.xml`, `/robots.txt` y páginas públicas individuales por curso (`/cursos/{id}-{slug}`) con metadatos Open Graph y datos estructurados `JSON-LD Schema.org`. |
| **Precondiciones** | Cursos publicados (`PUBLICADO`) para figurar en el sitemap y vista pública. |

### Flujo Principal
| Actor | Sistema |
| :--- | :--- |
| 1. *(Superusuario)* Ingresa a `4. Configuración Global` y actualiza nombre oficial, URL pública, descripción SEO, palabras clave, ciudad/país y código de Google Search Console. | 2. Valida los campos obligatorios, guarda en `configuracion_sistema` y registra `ACTUALIZAR_CONFIG_SEO` en `logs_auditoria`. |
| 3. *(Buscador / Visitante)* Solicita `/robots.txt`, `/sitemap.xml` o `/cursos/{id}-{slug}`. | 4. Nginx sirve el XML/TXT dinámico desde Spring Boot con compresión `gzip`; React renderiza el temario público del curso inyectando `title`, `description`, `canonical`, Open Graph y `JSON-LD Course`. |

### Excepciones
- **E1 (Curso en BORRADOR o inexistente):** La vista pública informa que el curso no está publicado y enlaza de regreso a `/cursos`.

