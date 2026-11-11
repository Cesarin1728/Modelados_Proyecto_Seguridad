[[Clases MODULO 2]]
@startuml Clases_M1_P2B_Prevencion
' Clases M1 Parte 2B: zonas seguras, salidas planeadas y zonas rojas
skinparam classAttributeIconSize 0
skinparam shadowing false

class Usuario <<Viene de Parte 1>> {
  -idUsuario: UUID
  -nombre: String
  -rol: String
}

class ZonaSegura {
  -idZona: UUID
  -nombre: String
  -latitudCentro: Double
  -longitudCentro: Double
  -radioMetros: Double
  -activa: Boolean
  +validarGeocerca(lat: Double, lng: Double): Boolean
}

class SalidaPlaneada {
  -idSalida: UUID
  -destino: String
  -horaInicio: DateTime
  -horaEstimadaRegreso: DateTime
  -recordatorioEnviado: Boolean
  -llegadaConfirmada: Boolean
  +enviarNotificacionPreventiva(): Void
  +evaluarInactividad(): Boolean
}

class ZonaRoja {
  -idZonaRoja: UUID
  -poligonoGeoJSON: String
  -totalIncidentes: Int
  -aprobadaPorAdmin: Boolean
  -anioEvaluacion: Int
  +validarThresholdAlertas(): Boolean
  +actualizarConteoIncidentes(): Void
}

Usuario "1" -- "0..*" ZonaSegura : configura >
Usuario "1" -- "0..*" SalidaPlaneada : programa >
Usuario "0..1" -- "0..*" ZonaRoja : autoriza (Admin Gen) >

note left of Usuario
  VIENE DE PARTE 1:
  Reutiliza la entidad 'Usuario'.
end note
@enduml