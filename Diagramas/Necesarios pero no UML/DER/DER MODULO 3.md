// Sección 3: zonas seguras, salidas planeadas y ubicaciones guardadas de miembros
Enum estado_salida {
  EN_CURSO
  RECORDATORIO_ENVIADO
  COMPLETADA
  NO_AUTORIZADA
  CANCELADA
}

Table usuario {
  id_usuario uuid [pk]
  nombre varchar
  Note: 'Viene de la Sección 1'
}

Table comunidad {
  id_comunidad uuid [pk]
  nombre_grupo varchar
  Note: 'Viene de la Sección 2'
}

Table zona_segura {
  id_zona uuid [pk]
  id_comunidad uuid
  id_creador uuid [note: 'Administrador de la comunidad']
  nombre varchar
  centro geography(Point,4326)
  radio_metros float [note: 'Entre 50 y 3000']
  activa boolean
  fecha_creacion timestamp
  fecha_eliminacion timestamp [note: 'Al borrar se espera 2 días para crear otra']
}

Table salida_planeada {
  id_salida uuid [pk]
  id_usuario uuid
  id_zona uuid
  motivo varchar [note: 'Mandado, tarea externa, compras, etc.']
  hora_inicio timestamp
  hora_fin_estimada timestamp
  num_extensiones int [default: 0]
  estado estado_salida
  Note: 'Se cancela si el usuario activa un SOS'
}

Table ubicacion_guardada {
  id_guardada uuid [pk]
  id_usuario uuid [note: 'Quien guarda la ubicación']
  id_miembro_origen uuid [note: 'Miembro de quien se guardó, si aplica']
  nombre varchar
  ubicacion geography(Point,4326)
  fecha_guardado timestamp
}

Ref: zona_segura.id_comunidad > comunidad.id_comunidad
Ref: zona_segura.id_creador > usuario.id_usuario
Ref: salida_planeada.id_usuario > usuario.id_usuario
Ref: salida_planeada.id_zona > zona_segura.id_zona
Ref: ubicacion_guardada.id_usuario > usuario.id_usuario
Ref: ubicacion_guardada.id_miembro_origen > usuario.id_usuario