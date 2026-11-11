[[Paquetes MODULO 1]]
@startuml Paquetes_2A_Dependencias
' Paquetes 2A: application, domain y secondary
skinparam shadowing false
skinparam nodesep 60
skinparam ranksep 60

package "com.seguridad.backend.application" as AppPkg {
  [SOS Service]
  [Auth & 2FA Service]
  [Geofencing Service]
}

package "com.seguridad.backend.secondary" as SecondaryPkg {
  [PostGIS DB Adapter]
  [FCM Push Adapter]
  [WebRTC Signaling Adapter]
}

package "com.seguridad.backend.domain" as DomainPkg {
  [Entities & Aggregates]
  [Domain Events]
}

AppPkg ..> SecondaryPkg : <<use>>
AppPkg ..> DomainPkg : <<import>>
SecondaryPkg ..> DomainPkg : <<import>>
@enduml