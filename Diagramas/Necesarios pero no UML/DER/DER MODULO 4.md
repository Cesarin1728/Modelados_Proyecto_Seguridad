// Sección 4: alertas SOS, ubicaciones, expedientes, contactos, notificaciones y zonas rojas
Enum estado_alerta {
  CREADA
  CANCELADA
  EN_ATENCION
  ESCALADA_911
  RESUELTA
  FALSA_ALARMA
}

Enum tipo_alerta {
  CHAT
  LLAMADA
  LLAMADA_SILENCIOSA
  VIDEOLLAMADA
}

Enum clasificacion_incidente {
  FALSA_ALARMA
  ACCIONES_PREVENTIVAS
  TRANSFERIDO_911
  ASISTENCIA_CONCLUIDA
}

Enum estado_zona_roja {
  PROPUESTA
  APROBADA
  RECHAZADA
  ELIMINADA
}

Enum tipo_notificacion {
  SOS_CHAT
  SOS_LLAMADA
  SOS_SILENCIOSA
  SOS_VIDEOLLAMADA
  SALIDA_ZONA_SEGURA
  ENTRADA_ZONA_SEGURA
  SALIDA_ZONA_ROJA
  ENTRADA_ZONA_ROJA
  INACTIVIDAD
}

Table usuario {
  id_usuario uuid [pk]
  nombre varchar
  Note: 'Viene de la Sección 1 (usuario, operador y administrador general)'
}

Table alerta_sos {
  id_alerta uuid [pk]
  id_usuario uuid
  id_operador uuid [note: 'Operador que la tomó']
  tipo_alerta tipo_alerta
  estado estado_alerta
  prioridad_calculada int [note: 'Edad + salud, +1 por cada reenvío']
  num_reenvios int [default: 0]
  modo_offline_ble boolean
  fecha_hora_inicio timestamp
  fecha_hora_atencion timestamp [note: 'Hora en que el operador la tomó']
  fecha_hora_cierre timestamp
}

Table ubicacion_gps {
  id_ubicacion uuid [pk]
  id_usuario uuid
  id_alerta uuid [note: 'Vacío si es ubicación de uso normal']
  ubicacion geography(Point,4326)
  precision_metros float
  nivel_bateria int
  desconectado boolean [note: 'Estatus de desconexión antes del apagado']
  marca_tiempo timestamp
  Note: 'Cada 10 min en uso normal; cada 30 s con alerta activa o batería menor a 5 %'
}

Table expediente_incidente {
  id_expediente uuid [pk]
  id_alerta uuid [unique]
  id_operador uuid
  folio_oficial varchar
  notas_campo text
  clasificacion clasificacion_incidente
  fecha_registro timestamp
}

Table contacto_emergencia {
  id_usuario uuid
  id_contacto uuid [note: 'Usuario de cualquiera de sus comunidades']
  orden_llamada int [note: 'Orden de la llamada en cascada']

  indexes {
    (id_usuario, id_contacto) [pk]
  }
}

Table notificacion {
  id_notificacion uuid [pk]
  id_usuario_destino uuid
  id_usuario_origen uuid
  id_alerta uuid
  tipo tipo_notificacion
  mensaje varchar
  fecha_envio timestamp
}

Table zona_roja {
  id_zona_roja uuid [pk]
  id_operador uuid [note: 'Operador que la propone o modifica']
  id_admin uuid [note: 'Administrador general que la autoriza']
  area geography(Polygon,4326)
  total_alertas int [note: 'Alertas verificadas; zona roja si supera 400']
  estado estado_zona_roja
  generada_automatica boolean
  anio_evaluacion int
  fecha_actualizacion timestamp
}

Ref: alerta_sos.id_usuario > usuario.id_usuario
Ref: alerta_sos.id_operador > usuario.id_usuario
Ref: ubicacion_gps.id_usuario > usuario.id_usuario
Ref: ubicacion_gps.id_alerta > alerta_sos.id_alerta
Ref: expediente_incidente.id_alerta - alerta_sos.id_alerta
Ref: expediente_incidente.id_operador > usuario.id_usuario
Ref: contacto_emergencia.id_usuario > usuario.id_usuario
Ref: contacto_emergencia.id_contacto > usuario.id_usuario
Ref: notificacion.id_usuario_destino > usuario.id_usuario
Ref: notificacion.id_usuario_origen > usuario.id_usuario
Ref: notificacion.id_alerta > alerta_sos.id_alerta
Ref: zona_roja.id_operador > usuario.id_usuario
Ref: zona_roja.id_admin > usuario.id_usuario