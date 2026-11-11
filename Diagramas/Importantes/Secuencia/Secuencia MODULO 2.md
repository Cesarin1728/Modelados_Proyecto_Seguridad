[[Secuencia MODULO 1]]
@startuml Sec_SOS_2_Rastreo
' Secuencia SOS 2/3: rastreo GPS y atención del operador (pasos 14-20)
autonumber 14
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 150
actor "Usuario (App Kotlin)" as App
participant "API / Node.js" as Backend
participant "WebSocket Server" as WS
database "PostgreSQL / PostGIS" as DB
actor "Operador (Panel Angular)" as Panel

== 2. Rastreo GPS y Audio/Video P2P ==
loop Cada 30 segundos durante SOS Activo
  App -> WS: Stream Coordenadas GPS (lat, lng, nivelBateria)
  WS -> Panel: Actualizar marcador en Mapa en tiempo real
end
Panel -> Backend: PUT /api/sos/id/atender (Operador acepta y bloquea la alerta)
activate Backend
Backend -> DB: Actualizar AlertaSOS (Estado: EN_ATENCION, idOperador)
Backend -> WS: Broadcast ALERTA_TOMADA
deactivate Backend
App -> Panel: Iniciar canal P2P WebRTC (Audio / Video en vivo)
Panel -> App: Confirmar conexion WebRTC
@enduml