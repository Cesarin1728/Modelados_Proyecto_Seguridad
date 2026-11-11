[[Paquetes MODULO 2]]
@startuml Paquetes_2B_Externos
' Paquetes 2B: adaptadores secundarios y servicios externos
skinparam shadowing false
skinparam nodesep 60
skinparam ranksep 80

package "com.seguridad.backend.secondary" as SecondaryPkg {
  [PostGIS DB Adapter]
  [FCM Push Adapter]
  [WebRTC Signaling Adapter]
}

database "Supabase / PostgreSQL" as DB
node "Firebase Cloud Messaging" as FCM
node "Servicios Cloud (SES, Stripe, Mapbox)" as ExternalNode

SecondaryPkg ..> DB : <<use>>
SecondaryPkg ..> FCM : <<use>>
SecondaryPkg ..> ExternalNode : <<use>>
@enduml