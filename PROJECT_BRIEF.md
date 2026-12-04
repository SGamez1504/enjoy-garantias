# Enjoy Videogames — Control de garantías (Brief del proyecto)

> Documento de referencia para todos los agentes. Leer ANTES de trabajar. Mantener corto.
> Detalle de uso y puesta en marcha: `README.md`.

## Objetivo
Llevar cada caso de garantía desde que el cliente deja el producto en la tienda hasta que se le entrega,
con evidencia (guías en PDF y fotos), historial de estados y una constancia en PDF para el cliente.

## En producción
- **Página:** https://sgamez1504.github.io/enjoy-garantias/ (GitHub Pages, rama `main`, carpeta raíz). Todo push a `main` se publica en ~1 min.
- **Base de datos y archivos:** Supabase, proyecto **Enjoy Garantias** (`rhryxqwefbeallwudhlz`), plan gratis.
- **Repositorio:** `SGamez1504/enjoy-garantias` (público: no debe contener datos de clientes ni claves secretas).
- **Usuarios:** cuentas compartidas por área (`ventas`, `community`). El registro público está desactivado; los usuarios se crean en Supabase > Authentication.
- **Hay casos reales.** No crear, editar ni borrar datos de prueba en producción sin permiso; probar con `npm run demo`.

## Principios
- **Sin build:** HTML + CSS + JS planos. Librerías copiadas en `vendor/` (supabase-js, jsPDF), sin CDN.
- **La base de datos manda:** cada regla del flujo existe como `check constraint` en Postgres; la página solo la repite para dar mejores mensajes. Un error de constraint se traduce en `MENSAJES` (`app.js`).
- **Escritorio y celular:** tabla en pantallas anchas; tarjetas hasta 1100 px; formularios a pantalla completa en celular. El texto se ajusta, no se corta.
- **Seguridad:** RLS en todo. Solo usuarios con sesión leen o escriben. Buckets privados con URLs firmadas. La sesión se cierra cada día a las 00:00 (hora Colombia).

## Flujo del caso
| Paso | Se pide | Estado |
|---|---|---|
| Abrir caso | Pedido, cliente, número, fecha de recibido, quién recibe, producto, serial, falla | Recibido en tienda |
| Registrar envío | Fecha + **guía PDF** + **1 a 5 fotos** de evidencia (obligatorios) | Enviado a fábrica |
| Registrar regreso | Fecha + **veredicto**: ¿se reparó?, ¿cuál es el daño?, ¿funciona total/parcial/no? | Devuelto a tienda |
| Entregar | Confirmación | Entregado al cliente |

**Excepcionales** (desde el detalle del caso):
- **Pedido producto reposición:** solo cambia el estado.
- **Cambio de producto:** nuevo producto + nuevo serial + casilla "Ya hice el cambio en el ERP de ENJOY" (obligatoria).
- **Reparación local:** lugar + fecha de envío + ¿por mensajería? (si sí, guía PDF). Luego "Registrar regreso" con veredicto.

Desde Devuelto, Reposición y Cambio sigue **Entregar**.

## Convenciones
- **Número de caso:** `G-EVG-<pedido>`, lo asigna un trigger (`asignar_numero_caso`). Si un pedido tiene varios casos, los siguientes llevan `-2`, `-3`, etc. No se fija a mano.
- **Colores de estado** (uno por estado, en `styles.css`): azul recibido, ámbar enviado, cian devuelto, verde entregado, magenta reposición, violeta cambio, rojo reparación local.
- **Archivos:** bucket `guias` (PDF, 10 MB; guía de fábrica y `reparacion-*.pdf`) y bucket `evidencias` (JPG, 5 MB; las fotos se reducen a 2000 px en el navegador). Carpeta = id interno del caso.
- **Constancia PDF** (`constancia.js`): datos del caso, recibido y quién recibió, resumen de la política de garantía. **Sin estado y sin firmas.** La política resume https://enjoyvideogames.com.co/garantia/ (revisada 2026-11-04); si cambia, actualizar `POLITICA`.
- **Eliminar caso:** confirmación y borrado definitivo del caso, historial y archivos.

## Mapa del código
| Archivo | Contenido |
|---|---|
| `index.html` | Vistas y diálogos (nuevo/editar, envío, regreso, reparación, cambio, detalle, eliminar) |
| `app.js` | Lógica de la página: carga, tabla, formularios, subidas, sesión |
| `constancia.js` | PDF de la constancia (jsPDF) |
| `styles.css` | Estilos, colores de estado, versión móvil |
| `supabase/schema.sql` | Base completa para un proyecto nuevo |
| `supabase/migraciones/` | Cambios para el proyecto existente, en orden (`002`…`004` ya aplicadas) |
| `tests/schema.test.mjs` | Pruebas de reglas y permisos en Postgres embebido (`npm test`) |
| `tests/demo-*.js(mjs)` | Demo local con base falsa en memoria (`npm run demo`, contraseña `demo`) |
| `.github/workflows/mantener-activa.yml` | Consulta cada 6 horas para que el plan gratis no pause Supabase (no garantizado: ver decisiones abiertas) |

## Cómo cambiar la base de datos
1. Editar `supabase/schema.sql` y crear `supabase/migraciones/00N_*.sql` (solo cambios aditivos; constraints nuevas sobre datos existentes con `not valid`).
2. Probar con `npm test` y aplicando la migración sobre el schema anterior.
3. Actualizar `tests/demo-supabase.js` para que la demo respete las mismas reglas.
4. Publicar (push a `main`) y **aplicar la migración enseguida** en Supabase > SQL Editor: hasta entonces la página nueva falla al guardar los campos nuevos.

## Decisiones tomadas
- 2026-11-04: GitHub Pages + Supabase (plan gratis). Datos y PDFs en Supabase, nunca en el repositorio.
- 2026-11-04: los casos se eliminan desde la página, con confirmación, y el borrado es definitivo.
- 2026-11-04: "Recibido por" es texto libre y obligatorio (las cuentas son por área, no por persona).
- 2026-11-14: la fecha de reparación local se pide siempre; la guía solo si fue por mensajería.
- 2026-11-14: los casos que regresaron antes del veredicto se conservan sin él; al editarlos se pide completarlo.

## Decisiones abiertas
- [ ] Respaldos: el plan gratis no los incluye; definir exportación periódica o plan pago.
- [ ] Pausa del plan gratis: el 2026-12-04 llegó un aviso de suspensión pese a la consulta de lunes y jueves (sin uso real desde el 2026-11-27). Se pasó a cada 6 horas; si vuelve a llegar, la solución segura es el plan Pro.
- [ ] ¿NIT u otros datos legales en la constancia?
- [ ] ¿Limitar quién puede eliminar casos? Hoy cualquier usuario con sesión puede, sin registro de quién lo hizo.
- [ ] Probar el flujo completo en un celular físico (cámara, PDF, descarga de la constancia).
