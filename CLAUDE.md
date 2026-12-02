# CLAUDE.md — Inspección Final de Costura (inspeccion-final-costura)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
- `index.html` — **formulario diario** de la inspectora de costura: fecha, inspectora, línea, estilo, carga, primeras, defectos por prenda, hora de inicio y fin, horas improductivas y observaciones. Tabla de registros con editar y eliminar (eliminar = queda ANULADO, con el usuario). Se pueden agregar defectos nuevos y el T. STD de un estilo. Botón "📊 Ver tablero" abre el tablero en una ventana; con `#tablero` abre directo en modo solo consulta.
- `dashboard.html` — el mismo **tablero**, solo de consulta (`SOLO_LECTURA`): pestañas Inspectoras, Defectos, Detalle, Tendencia y Reporte; período semanal, mensual, anual o por día; filtros de línea e inspectora; comparación con el período anterior. En Semanal, el desplegable va igual que el de Acabados: agrupado por año, "Semana N — desde D mes" (semana ISO, lunes a domingo) y la semana en curso como "📡 Semana actual (en vivo)". Excel LIVES (Resumen con numerador y denominador de cada indicador, por inspectora, por línea, defectos; y Detalle).
- `dashboard.html` lleva el botón **＋ Registrar** (desde el 05/11/2026) en la barra del tablero: abre `index.html?embebido=1` en una ventana encima (completa en celular). Consulta `ifc_puede_escribir_`; sin permiso sale gris "Solo para quien registra". El tablero se actualiza solo tras cada guardado y al cerrar; pide "¿Salir sin guardar?" si hay datos escritos. Christian (ctalepcio) siempre puede registrar (está dentro de `ifc_puede_escribir_`).
- Los dos permiten descargar una copia HTML del tablero o del reporte.

## Indicadores (suma primero, divide después)
- % Primeras = Σ primeras ÷ Σ carga. % Con defecto = 100 − % Primeras.
- % Segundas = prendas con defectos de la categoría segundas ÷ Σ carga.
- % Eficiencia = minutos producidos ÷ (horas asistidas × 60). Minutos producidos = (carga + re-inspección) × T. STD (lo calcula la base). Horas asistidas = turno − improductivas − 45 min de refrigerio por turno de 4 h o más; el turno se arma por fecha e inspectora. Solo cuentan los turnos con hora de inicio y final válidas (final mayor que inicio): los minutos de un turno sin horas válidas no entran en el numerador (desde el 23/10/2026; antes inflaban la eficiencia). En el formulario, bajo "Datos de la inspección", salen la eficiencia acumulada de la semana y del mes de la inspectora elegida.
- Primeras, defecto y segundas excluyen la prenda de SERVICIO; eficiencia la incluye. La re-inspección con carga 0 suma minutos pero no entra en los %.

## Base de datos (Supabase lives-datos)
- Todo pasa por la puerta única `ifc_api` (`p_accion`):
  - Leer: `catalogos` (inspectoras, líneas, estilos, defectos, categorías, T. STD) y `datos` (registros; desde el mes anterior en el formulario, completo en el tablero).
  - Registrar: `guardar`, `editar`, `eliminar`, `nuevoDefecto`, `guardarSTD`.
- Tablas: `ifc_registros`, `ifc_defectos`, `ifc_estilos`, `ifc_inspectoras`, `ifc_lineas`, `ifc_std`; historial de cambios en `ifc_bitacora`.
- No usa Storage.

## Quién la usa
Según las entradas por el portal de los últimos 30 días al 21/10/2026: 3 personas (Gerencia de Producción, supervisor de planta, supervisora de Mejoras), además de la inspectora que registra.

## Quién puede registrar
- Lo decide la base dentro de `ifc_api`: `ifc_puede_escribir_` para registrar; sin permiso, "Este usuario solo puede consultar". `dashboard.html` nunca registra.
- A Sistemas: `ifc_puede_escribir_` es la pieza que reemplazan con su seguridad.

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `dashboard.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `IFC-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.
