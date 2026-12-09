## 2. Diagrama de Clases UML por Paquetes

```mermaid
classDiagram
    direction TB

    namespace modelo {
        class Usuario {
            <<abstract>>
            +MIN_LONGITUD_CLAVE: int = 8$
            #id: Long
            #correo: String
            #contrasenaHash: String
            #nombres: String
            #apellidos: String
            #telefono: String
            #correoVerificado: boolean
            #estado: String
            +Usuario(correo: String, contrasenaHash: String, nombres: String, apellidos: String)
            +validarFormatoCorreo() boolean
            +marcarCorreoVerificado() void
            +estaActivo() boolean
            +obtenerRol()* String
            +puedeAccederCurso(curso: Curso)* boolean
            +getCorreo() String
            +getEstado() String
        }

        class Superusuario {
            +ROL: String = "SUPERADMIN"$
            -nivelAuditoria: int
            +Superusuario(correo: String, contrasenaHash: String, nombres: String, apellidos: String)
            +obtenerRol() String
            +puedeAccederCurso(curso: Curso) boolean
            +clasificarCurso(curso: Curso, tipoAcceso: String) void
        }

        class Docente {
            +ROL: String = "DOCENTE"$
            -especialidad: String
            -biografia: String
            +Docente(correo: String, contrasenaHash: String, nombres: String, apellidos: String, especialidad: String)
            +obtenerRol() String
            +puedeAccederCurso(curso: Curso) boolean
            +getEspecialidad() String
            +setEspecialidad(especialidad: String) void
        }

        class Estudiante {
            +ROL: String = "ESTUDIANTE"$
            +MEMBRESIA_GENERAL: String = "GENERAL"$
            +MEMBRESIA_PREMIUM: String = "PREMIUM"$
            +DURACION_PREMIUM_DIAS: int = 30$
            -tipoMembresia: String
            -fechaFinPremium: LocalDateTime
            +Estudiante(correo: String, contrasenaHash: String, nombres: String, apellidos: String)
            +obtenerRol() String
            +puedeAccederCurso(curso: Curso) boolean
            +esPremiumVigente() boolean
            +activarPremium(dias: int) void
            +revertirAGeneral() void
            +getTipoMembresia() String
            +getFechaFinPremium() LocalDateTime
        }

        class CodigoVerificacion {
            +LONGITUD_OTP: int = 6$
            +MINUTOS_VIGENCIA: int = 15$
            -id: Long
            -usuarioId: Long
            -codigo: String
            -proposito: String
            -fechaExpiracion: LocalDateTime
            -usado: boolean
            -intentosFallidos: int
            +esValido(codigoIngresado: String) boolean
            +marcarUsado() void
            +registrarIntentoFallido() void
        }

        class Curso {
            +ACCESO_GRATUITO: String = "GRATUITO"$
            +ACCESO_PREMIUM: String = "PREMIUM"$
            +MAX_PORTADA_MB: int = 2$
            -id: Long
            -docenteId: Long
            -titulo: String
            -descripcion: String
            -categoria: String
            -portadaUrl: String
            -modalidad: String
            -tipoAcceso: String
            -estadoPublicacion: String
            -modulos: List~Modulo~
            +agregarModulo(modulo: Modulo) void
            +esPremium() boolean
            +estaPublicado() boolean
            +getModulosOrdenados() List~Modulo~
            +asignarTipoAcceso(tipo: String, solicitante: Usuario) void
        }

        class Modulo {
            -id: Long
            -cursoId: Long
            -numeroOrden: int
            -titulo: String
            -descripcion: String
            -contenido: ContenidoModulo
            -evaluacion: EvaluacionModulo
            +getNumeroOrden() int
            +getContenido() ContenidoModulo
            +getEvaluacion() EvaluacionModulo
        }

        class ContenidoModulo {
            <<abstract>>
            #duracionMinutos: int
            +validarEnlace()* boolean
            +obtenerRecurso()* String
            +getDuracionMinutos() int
        }

        class ClaseVideoYouTube {
            +DOMINIO_YT: String = "youtube.com"$
            -urlYoutube: String
            +validarEnlace() boolean
            +obtenerRecurso() String
            +extraerVideoId() String
        }

        class ClaseEnVivo {
            +PLATAFORMA_MEET: String = "MEET"$
            +PLATAFORMA_ZOOM: String = "ZOOM"$
            -plataforma: String
            -enlaceReunion: String
            -fechaHoraInicio: LocalDateTime
            -zonaHoraria: String
            +validarEnlace() boolean
            +obtenerRecurso() String
            +esProxima() boolean
        }

        class ICalificable {
            <<interface>>
            +calificar(respuestas: Map~Long, List~Long~~) double
            +aprobo(puntaje: double) boolean
        }

        class EvaluacionBase {
            <<abstract>>
            #id: Long
            #puntajeMinimo: double
            #preguntas: List~Pregunta~
            +calificar(respuestas: Map~Long, List~Long~~) double
            +aprobo(puntaje: double) boolean
            +agregarPregunta(p: Pregunta) void
        }

        class EvaluacionModulo {
            -moduloId: Long
            +desbloqueaSiguiente(puntaje: double) boolean
        }

        class ExamenFinal {
            -cursoId: Long
            -titulo: String
            -intentosPermitidos: int
            +permiteNuevoIntento(intentosRealizados: int) boolean
        }

        class Pregunta {
            +TIPO_UNICA: String = "SINGLE_CHOICE"$
            +TIPO_MULTIPLE: String = "MULTI_CHOICE"$
            +TIPO_VF: String = "TRUE_FALSE"$
            -id: Long
            -enunciado: String
            -tipoAutocalificable: String
            -opciones: List~OpcionRespuesta~
            +esRespuestaCorrecta(seleccionadas: List~Long~) boolean
        }

        class OpcionRespuesta {
            -id: Long
            -texto: String
            -correcta: boolean
            +esCorrecta() boolean
            +getTexto() String
        }

        class Inscripcion {
            +ESTADO_EN_CURSO: String = "IN_PROGRESS"$
            +ESTADO_COMPLETADO: String = "COMPLETED"$
            -id: Long
            -estudianteId: Long
            -cursoId: Long
            -estado: String
            -calificacionFinal: double
            -codigoCertificado: String
            -progresoModulos: List~ProgresoModulo~
            +puedeAbrirModulo(numeroOrden: int) boolean
            +desbloquearSiguiente(ordenActual: int) void
            +marcarCompletado(notaFinal: double) void
        }

        class ProgresoModulo {
            -id: Long
            -moduloId: Long
            -numeroOrden: int
            -desbloqueado: boolean
            -evaluacionAprobada: boolean
            -puntajeObtenido: double
            +registrarResultado(puntaje: double, aprobado: boolean) void
            +estaAprobado() boolean
        }

        class Donacion {
            +ESTADO_PENDIENTE: String = "PENDING"$
            +ESTADO_APROBADO: String = "APPROVED"$
            +ESTADO_RECHAZADO: String = "REJECTED"$
            +MAX_COMPROBANTE_MB: int = 5$
            -id: Long
            -estudianteId: Long
            -montoFijoBase: double
            -montoAdicional: double
            -montoTotal: double
            -metodoPago: String
            -documentoDonante: String
            -comprobanteUrl: String
            -estado: String
            -periodoInicio: LocalDate
            -periodoFin: LocalDate
            +calcularMontoTotal() double
            +aprobar(diasVigencia: int) void
            +rechazar() void
        }

        class Mensaje {
            +MAX_CARACTERES: int = 2000$
            +MAX_ADJUNTO_MB: int = 5$
            -id: Long
            -cursoId: Long
            -remitenteId: Long
            -destinatarioId: Long
            -asunto: String
            -contenido: String
            -adjuntoUrl: String
            -leido: boolean
            -fechaEnvio: LocalDateTime
            +marcarLeido() void
        }

        class ChatIA {
            -id: Long
            -nombre: String
            -especialidad: String
            -tipoAcceso: String
            -textoDisclaimer: String
            -activo: boolean
            +permiteAcceso(est: Estudiante) boolean
        }

        class ConfiguracionSistema {
            -clave: String
            -valor: String
            -actualizadoPor: Long
            +obtenerDouble() double
        }

        class LogAuditoria {
            -id: Long
            -actorId: Long
            -accion: String
            -entidadAfectada: String
            -fechaHora: LocalDateTime
        }
    }

    namespace persistencia {
        class IGenericDao~T, ID~ {
            <<interface>>
            +guardar(entidad: T) T
            +buscarPorId(id: ID) Optional~T~
            +listarTodos() List~T~
            +eliminarPorId(id: ID) void
        }

        class UsuarioDao {
            +buscarPorCorreo(correo: String) Optional~Usuario~
            +existePorCorreo(correo: String) boolean
            +listarPremiumVencidos(fecha: LocalDateTime) List~Estudiante~
        }

        class CodigoVerificacionDao {
            +buscarUltimoVigente(usuarioId: Long, proposito: String) Optional~CodigoVerificacion~
        }

        class CursoDao {
            +listarPublicados() List~Curso~
            +listarPorDocente(docenteId: Long) List~Curso~
            +guardarModulo(modulo: Modulo) Modulo
        }

        class InscripcionDao {
            +buscarPorEstudianteYCurso(estId: Long, cursoId: Long) Optional~Inscripcion~
            +listarPorCurso(cursoId: Long) List~Inscripcion~
            +guardarProgreso(progreso: ProgresoModulo) ProgresoModulo
        }

        class DonacionDao {
            +listarPorEstudiante(estId: Long) List~Donacion~
            +buscarPorReferencia(ref: String) Optional~Donacion~
            +obtenerMontoBaseConfigurado() double
        }

        class MensajeDao {
            +listarPorCursoYUsuario(cursoId: Long, usuarioId: Long) List~Mensaje~
        }

        class ChatIADao {
            +listarActivos() List~ChatIA~
            +guardarDocumento(chatId: Long, archivoUrl: String) void
        }
    }

    namespace logica {
        class IPasarelaPago {
            <<interface>>
            +procesarPago(donacion: Donacion) String
            +verificarWebhook(payload: String, firma: String) boolean
        }

        class INotificable {
            <<interface>>
            +enviarCorreo(destino: String, asunto: String, cuerpo: String) void
        }

        class AuthCtrl {
            -usuarioDao: UsuarioDao
            -codigoDao: CodigoVerificacionDao
            -notificador: INotificable
            +registrarEstudiante(datos: Estudiante, clavePlana: String) boolean
            +verificarOtp(correo: String, codigo: String) boolean
            +iniciarSesion(correo: String, clavePlana: String) String
            +recuperarContrasena(correo: String) void
        }

        class UsuarioCtrl {
            -usuarioDao: UsuarioDao
            +crearUsuario(admin: Superusuario, nuevo: Usuario) Usuario
            +editarUsuario(admin: Superusuario, id: Long, datos: Usuario) Usuario
            +eliminarUsuario(admin: Superusuario, id: Long) void
            +listarUsuarios(rol: String, pagina: int) List~Usuario~
        }

        class CursoCtrl {
            -cursoDao: CursoDao
            -inscripcionDao: InscripcionDao
            +crearCurso(docente: Docente, curso: Curso) Curso
            +agregarModulo(docente: Docente, cursoId: Long, modulo: Modulo) Modulo
            +clasificarYPublicar(admin: Superusuario, cursoId: Long, tipoAcceso: String, estado: String) Curso
            +inscribirEstudiante(est: Estudiante, cursoId: Long) Inscripcion
        }

        class ProgresoEvaluacionCtrl {
            -inscripcionDao: InscripcionDao
            -cursoDao: CursoDao
            +obtenerModuloSiDesbloqueado(est: Estudiante, cursoId: Long, orden: int) Modulo
            +presentarEvaluacionModulo(estId: Long, moduloId: Long, respuestas: Map) double
            +presentarExamenFinal(estId: Long, cursoId: Long, respuestas: Map) double
        }

        class DonacionCtrl {
            -donacionDao: DonacionDao
            -usuarioDao: UsuarioDao
            -pasarela: IPasarelaPago
            -notificador: INotificable
            +iniciarDonacion(est: Estudiante, montoAdicional: double, metodo: String) Donacion
            +confirmarPagoWebhook(payload: String, firma: String) void
            +aprobarPagoManual(admin: Superusuario, donacionId: Long) void
            +procesarVencimientosDiarios() void
        }

        class MensajeCtrl {
            -mensajeDao: MensajeDao
            -inscripcionDao: InscripcionDao
            -notificador: INotificable
            +enviarMensaje(remitente: Usuario, mensaje: Mensaje) Mensaje
            +marcarComoLeido(mensajeId: Long, usuarioId: Long) void
        }

        class ChatIACtrl {
            -chatIADao: ChatIADao
            +crearChat(admin: Superusuario, chat: ChatIA) ChatIA
            +solicitarOrientacion(est: Estudiante, chatId: Long, aceptoDisclaimer: boolean, datos: Map) String
            +reindexarDocumentacion(admin: Superusuario, chatId: Long) void
        }

        class GeneradorPdf {
            +generarReciboDonacion(donacion: Donacion) byte[]
            +generarCertificadoCurso(inscripcion: Inscripcion) byte[]
        }

        class ReporteCtrl {
            -donacionDao: DonacionDao
            -usuarioDao: UsuarioDao
            -inscripcionDao: InscripcionDao
            +generarResumen(inicio: LocalDate, fin: LocalDate) Map
            +exportarCsvExcel(tipo: String, inicio: LocalDate, fin: LocalDate) byte[]
        }
    }

    namespace bean {
        class AuthBean {
            -correo: String
            -contrasena: String
            -codigoOtp: String
            -authCtrl: AuthCtrl
            +registrar() ResponseEntity
            +verificarCorreo() ResponseEntity
            +iniciarSesion() ResponseEntity
            +salir() ResponseEntity
        }

        class SuperusuarioBean {
            -usuarioCtrl: UsuarioCtrl
            -cursoCtrl: CursoCtrl
            -donacionCtrl: DonacionCtrl
            +gestionarUsuarios() ResponseEntity
            +clasificarCurso() ResponseEntity
            +validarPagoManual() ResponseEntity
            +actualizarMontoBase() ResponseEntity
        }

        class DocenteCursoBean {
            -cursoCtrl: CursoCtrl
            +crearCurso() ResponseEntity
            +editarCurso() ResponseEntity
            +guardarModulo() ResponseEntity
            +configurarEvaluacion() ResponseEntity
        }

        class EstudianteCursoBean {
            -cursoCtrl: CursoCtrl
            -progresoCtrl: ProgresoEvaluacionCtrl
            +verVentanaMembresia() ResponseEntity
            +listarCatalogo() ResponseEntity
            +inscribirse() ResponseEntity
            +verModulo() ResponseEntity
            +enviarRespuestas() ResponseEntity
        }

        class DonacionBean {
            -montoAdicional: double
            -metodoPago: String
            -donacionCtrl: DonacionCtrl
            +donar() ResponseEntity
            +verHistorial() ResponseEntity
            +descargarReciboPdf() ResponseEntity
            +recibirWebhook() ResponseEntity
        }

        class MensajeBean {
            -mensajeCtrl: MensajeCtrl
            +enviarMensaje() ResponseEntity
            +listarHilosPorCurso() ResponseEntity
        }

        class ChatIABean {
            -chatIACtrl: ChatIACtrl
            +administrarChats() ResponseEntity
            +consultarFonoaudiologia() ResponseEntity
        }

        class ReporteBean {
            -reporteCtrl: ReporteCtrl
            +consultarMetricas() ResponseEntity
            +exportarReporte() ResponseEntity
        }
    }

    %% Herencia e Implementacion en modelo
    Usuario <|-- Superusuario
    Usuario <|-- Docente
    Usuario <|-- Estudiante
    ContenidoModulo <|-- ClaseVideoYouTube
    ContenidoModulo <|-- ClaseEnVivo
    ICalificable <|.. EvaluacionBase
    EvaluacionBase <|-- EvaluacionModulo
    EvaluacionBase <|-- ExamenFinal

    %% Composiciones en modelo
    Curso "1" *-- "1..*" Modulo
    Modulo "1" *-- "1" ContenidoModulo
    Modulo "1" *-- "1" EvaluacionModulo
    Curso "1" *-- "1" ExamenFinal
    EvaluacionBase "1" *-- "1..*" Pregunta
    Pregunta "1" *-- "2..*" OpcionRespuesta
    Inscripcion "1" *-- "1..*" ProgresoModulo

    %% Persistencia implementa IGenericDao y usa modelo
    IGenericDao <|.. UsuarioDao
    IGenericDao <|.. CodigoVerificacionDao
    IGenericDao <|.. CursoDao
    IGenericDao <|.. InscripcionDao
    IGenericDao <|.. DonacionDao
    IGenericDao <|.. MensajeDao
    IGenericDao <|.. ChatIADao

    %% Dependencias entre capas (<<use>>)
    AuthBean ..> AuthCtrl : use
    SuperusuarioBean ..> UsuarioCtrl : use
    SuperusuarioBean ..> CursoCtrl : use
    SuperusuarioBean ..> DonacionCtrl : use
    DocenteCursoBean ..> CursoCtrl : use
    EstudianteCursoBean ..> CursoCtrl : use
    EstudianteCursoBean ..> ProgresoEvaluacionCtrl : use
    DonacionBean ..> DonacionCtrl : use
    MensajeBean ..> MensajeCtrl : use
    ChatIABean ..> ChatIACtrl : use

    AuthCtrl ..> UsuarioDao : use
    AuthCtrl ..> CodigoVerificacionDao : use
    AuthCtrl ..> INotificable : use
    UsuarioCtrl ..> UsuarioDao : use
    CursoCtrl ..> CursoDao : use
    CursoCtrl ..> InscripcionDao : use
    ProgresoEvaluacionCtrl ..> InscripcionDao : use
    ProgresoEvaluacionCtrl ..> CursoDao : use
    DonacionCtrl ..> DonacionDao : use
    DonacionCtrl ..> UsuarioDao : use
    DonacionCtrl ..> IPasarelaPago : use
    DonacionCtrl ..> INotificable : use
    MensajeCtrl ..> MensajeDao : use
    MensajeCtrl ..> InscripcionDao : use
    ChatIACtrl ..> ChatIADao : use
```