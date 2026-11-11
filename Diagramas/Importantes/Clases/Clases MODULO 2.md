[[Clases MODULO 1]]
@startuml Clases_M1_P2A_Alertas
' Clases M1 Parte 2A: alertas SOS, ubicación y expediente
skinparam classAttributeIconSize 0
skinparam shadowing false

enum EstadoAlerta {
  CREADA
  EN_ATENCION
  ESCALADA_911
  RESUELTA
  FALSA_ALARMA
}

enum PrioridadAlerta {
  BAJA
  MEDIA
  ALTA
  CRITICA
}

class Usuario <<Viene de Parte 1>> {
  -idUsuario: UUID
  -nombre: String
  -rol: String
}

class AlertaSOS {
  -idAlerta: UUID
  -fechaHoraInicio: DateTime
  -fechaHoraCierre: DateTime
  -latitud: Double
  -longitud: Double
  -prioridadCalculada: PrioridadAlerta
  -estado: EstadoAlerta
  -modoOfflineBLE: Boolean
  +calcularPrioridad(edad: Int, puntajeSalud: Int): Int
  +cambiarEstado(nuevoEstado: EstadoAlerta): Void
}

class UbicacionGPS {
  -idUbicacion: UUID
  -latitud: Double
  -longitud: Double
  -precisionMetros: Float
  -nivelBateria: Int
  -timestamp: DateTime
}

class ExpedienteIncidente {
  -idExpediente: UUID
  -folioOficial: String
  -resumenOperador: String
  -clasificacionCategorizada: String
  -derivado911: Boolean
  -fechaRegistro: DateTime
  +generarPDF(): Byte[]
}

Usuario "1" -- "0..*" AlertaSOS : emite >
Usuario "0..1" -- "0..*" AlertaSOS : atiende (Operador) >
AlertaSOS "1" *-- "1..*" UbicacionGPS : registra >
AlertaSOS "1" -- "0..1" ExpedienteIncidente : genera >
Usuario "0..1" -- "0..*" ExpedienteIncidente : redacta (Operador) >
AlertaSOS ..> EstadoAlerta
AlertaSOS ..> PrioridadAlerta

note left of Usuario
  VIENE DE PARTE 1:
  Reutiliza la entidad 'Usuario'
  para vincular la identidad y
  salud con el flujo de emergencias.
end note
@enduml