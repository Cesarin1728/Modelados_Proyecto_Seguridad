[[Opcionales]]
@startuml Paquetes_1_Capas
' Paquetes 1/2: clientes y capas internas del backend (hexagonal)
skinparam shadowing false
skinparam nodesep 50
skinparam ranksep 50

package "Capa de Presentacion (Clientes)" {
  package "com.seguridad.mobile" as MobilePkg {
    [UI & Composables]
    [Local DB & Mesh BLE]
  }
  package "com.seguridad.web" as WebPkg {
    [Dashboard & Mapas UI]
    [RxJS Streaming Client]
  }
}

package "Capa Backend Core (Arquitectura Hexagonal)" {
  package "com.seguridad.backend.primary" as PrimaryPkg {
    [REST Controllers]
    [WebSocket Gateway]
  }
  package "com.seguridad.backend.application" as AppPkg {
    [SOS Service]
    [Auth & 2FA Service]
    [Geofencing Service]
  }
  package "com.seguridad.backend.domain" as DomainPkg {
    [Entities & Aggregates]
    [Domain Events]
  }
  package "com.seguridad.backend.secondary" as SecondaryPkg {
    [PostGIS DB Adapter]
    [FCM Push Adapter]
    [WebRTC Signaling Adapter]
  }
}

MobilePkg ..> PrimaryPkg : <<use>> (REST / WS)
WebPkg ..> PrimaryPkg : <<use>> (REST / WS)
PrimaryPkg ..> AppPkg : <<import>>
AppPkg ..> DomainPkg : <<import>>
AppPkg ..> SecondaryPkg : <<use>>
SecondaryPkg ..> DomainPkg : <<import>>
@enduml