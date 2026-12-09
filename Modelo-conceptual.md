## Diagrama Conceptual

```mermaid
classDiagram
    direction TB

    class Usuario {
        id: Long
        correo: String
        contrasena: String
        nombres: String
        apellidos: String
        telefono: String
        correoVerificado: boolean
        estado: String
    }

    class Superusuario {
        permisosTotales: boolean
    }

    class Docente {
        especialidad: String
        biografia: String
    }

    class Estudiante {
        tipoMembresia: String
        fechaFinPremium: LocalDateTime
    }

    class CodigoVerificacion {
        codigo: String
        proposito: String
        fechaExpiracion: LocalDateTime
        usado: boolean
    }

    class Donacion {
        idTransaccion: String
        montoFijoBase: double
        montoAdicional: double
        montoTotal: double
        metodoPago: String
        documentoDonante: String
        comprobanteUrl: String
        estado: String
        periodoInicio: LocalDate
        periodoFin: LocalDate
    }

    class Curso {
        titulo: String
        descripcion: String
        categoria: String
        portadaUrl: String
        modalidad: String
        tipoAcceso: String
        estadoPublicacion: String
    }

    class Modulo {
        numeroOrden: int
        titulo: String
        descripcion: String
        tipoClase: String
        urlYoutube: String
        plataformaVivo: String
        enlaceReunion: String
        fechaHoraInicio: LocalDateTime
        duracionMinutos: int
    }

    class Evaluacion {
        tipo: String
        titulo: String
        puntajeMinimo: double
        intentosPermitidos: int
    }

    class Pregunta {
        enunciado: String
        tipoAutocalificable: String
        opciones: List~String~
        respuestaCorrecta: String
    }

    class Inscripcion {
        fechaInscripcion: LocalDateTime
        estado: String
        calificacionFinal: double
        codigoCertificado: String
    }

    class ProgresoModulo {
        desbloqueado: boolean
        contenidoVisto: boolean
        evaluacionAprobada: boolean
        puntajeObtenido: double
    }

    class HiloMensaje {
        asunto: String
        fechaCreacion: LocalDateTime
    }

    class Mensaje {
        contenido: String
        adjuntoUrl: String
        leido: boolean
        fechaEnvio: LocalDateTime
    }

    class ChatIA {
        nombre: String
        especialidad: String
        tipoAcceso: String
        textoDisclaimer: String
        estado: String
    }

    class DocumentoIA {
        nombreArchivo: String
        formato: String
        estadoIndexacion: String
    }

    class ConsultaIA {
        aceptoDisclaimer: boolean
        mensajesHistorial: List~MensajeTurno~
        rangoEdad: String
        areaConsulta: String
        sintomas: String
        tiempoEvolucion: String
        nivelPrioridadML: String
        motorConversacional: String
        orientacionGenerada: String
    }

    class ConfiguracionSistema {
        clave: String
        valor: String
        montoDonacionBase: double
        categoriasCursos: String
        geminiApiKeyModel: String
        identidadSeoYSearchConsole: String
    }

    Usuario <|-- Superusuario
    Usuario <|-- Docente
    Usuario <|-- Estudiante

    Usuario "1" *-- "0..*" CodigoVerificacion : genera
    Superusuario "1" --> "0..*" Usuario : administra
    Superusuario "1" --> "0..*" Curso : clasifica Gratuito/Premium
    Superusuario "1" --> "0..*" ChatIA : crea y configura

    Docente "1" --> "0..*" Curso : crea
    Curso "1" *-- "1..*" Modulo : contiene en orden
    Curso "1" *-- "1" Evaluacion : examen final
    Modulo "1" *-- "1" Evaluacion : pregunta verificacion
    Evaluacion "1" *-- "1..*" Pregunta : incluye

    Estudiante "1" *-- "0..*" Donacion : realiza mensual
    Estudiante "1" *-- "0..*" Inscripcion : se asigna
    Curso "1" -- "0..*" Inscripcion : registra
    Inscripcion "1" *-- "1..*" ProgresoModulo : controla avance
    Modulo "1" -- "0..*" ProgresoModulo : evalua

    Curso "1" *-- "0..*" HiloMensaje : agrupa
    Estudiante "1" -- "0..*" HiloMensaje : participa
    Docente "1" -- "0..*" HiloMensaje : responde
    HiloMensaje "1" *-- "1..*" Mensaje : contiene

    ChatIA "1" *-- "1..*" DocumentoIA : entrena RAG/ML
    ChatIA "1" -- "0..*" ConsultaIA : atiende en burbujas
    Usuario "1" -- "0..*" ConsultaIA : conversa
    Superusuario "1" --> "0..*" ConfiguracionSistema : administra monto, Gemini y SEO
```
