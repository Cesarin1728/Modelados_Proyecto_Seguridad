[[Secuencia MODULO 2]]
@startuml Sec_SOS_3_Escalacion
' Secuencia SOS 3/3: reglas de escalación por tiempo (pasos 21-23)
autonumber 21
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 150
participant "API / Node.js" as Backend
participant "WebSocket Server" as WS
database "PostgreSQL / PostGIS" as DB
actor "Contactos / 911" as RedAuxilio

== 3. Reglas de Escalacion por Tiempo ==
note over Backend: Alerta sin operador asignado
alt Alerta NO atendida en 5 minutos
  Backend -> WS: Incrementar Prioridad (+1) y reemitir
else Alerta NO atendida en 15 minutos
  Backend -> RedAuxilio: Disparar llamada/enlace automatico a servicios 911
  Backend -> DB: Actualizar Estado: ESCALADA_911
end
@enduml