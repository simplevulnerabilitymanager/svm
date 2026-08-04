## Simple Vulnerability Manager 3.0.0

Versión mayor centrada en seguridad, integridad de datos y estabilidad.

### 🚀 Novedades
- **Telemetría de uso anónima** al iniciar la aplicación (nuevo backend).
- **Interfaz modernizada**: controles y botones con el estilo visual actual de Windows (VBCCR16 → VBCCR18).
- **Importación de archivos grandes**: nuevo parser XML por streaming (MSXML2 SAX); ahora se importan archivos Nessus/Qualys muy grandes sin agotar memoria.

### 🔒 Seguridad
- Corregidas múltiples **inyecciones SQL (SQLi)** en Buscar/Reemplazar, Comparar y Exportar proyectos.
- **Command injection**: sanitización de parámetros al ejecutar herramientas externas.

### 🐛 Estabilidad y datos
- Corregido un **crash al iniciar** por la comprobación de nueva versión.
- Numerosos cuelgues solucionados (guardas de valores NULL al abrir proyectos, listar vulnerabilidades y estadísticas).
- Corregidas **fugas de memoria** al duplicar proyectos y navegar vulnerabilidades.
- Corregido **overflow de enteros** (IDs > 32767) que corrompía datos en proyectos grandes (Integer → Long).
- Corregida una **race condition** en importaciones concurrentes que mezclaba evidencias entre proyectos.
- Nessus/Qualys se importan en una **única transacción** (evita corrupción parcial).
- Mejor **soporte Unicode** en rutas, temp y mensajes de error.

### 🎨 Reportes, configuración y traducciones
- Mejor detección cuando Word/Excel no están instalados.
- El selector de nombre de reporte ahora es lista desplegable.
- Normalización del CVSS Score (coma/punto) según región.
- Corregido el intercambio de colores de riesgo (Crítico/Medio/Bajo).
- Sincronizadas las traducciones Español/Inglés/Ruso.
- Limpieza de código muerto y ~47 archivos huérfanos.
