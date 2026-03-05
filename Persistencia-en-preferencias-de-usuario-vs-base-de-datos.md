| Característica | SharedPreferences / UserDefaults | Base de datos (Room / SwiftData) |
| ---- | ---- | ---- |
| Tipo de almacenamiento | Clave-valor simple | Estructurado (tablas/entidades) |
| Datos recomendados | Configuraciones, flags, tokens | Datos complejos, colecciones, relaciones |
| Tamaño de datos | Pequeño | Mediano a grande |
| Consultas | No soportadas | Soportadas (queries, filtros) |
| Relaciones entre datos | No | Sí |
| Persistencia | Sí, entre sesiones | Sí, entre sesiones |
| Rendimiento | Muy rápido para pocos datos | Eficiente para grandes volúmenes, más lento que prefs para 1 dato |
| Ejemplo de uso | Tema oscuro, idioma, token | Usuarios, mensajes, historial, inventario |
| Curva de aprendizaje | Baja | Media |