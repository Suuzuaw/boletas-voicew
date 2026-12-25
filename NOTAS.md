# NOTAS — traspaso del proyecto "Boletas AXS" (Voicewave)

Léelo entero antes de tocar nada. Está pensado para empezar un chat nuevo sin releer la historia.
**No contiene contraseñas ni tokens.** Para publicar hay que pedir un token al usuario (ver §8).

## 1. Qué es
App para que los técnicos de instalación llenen las boletas de AXS (PDF) y para que el administrador las asigne y revise.
Una sola base de código: **web (PWA)** + **APK Android** (Capacitor que carga la web por internet). Idioma de todo: **español**.
Usuario: supervisor de cuadrillas (fibra y xdsl). Técnicos: Ovidio Ajchura, Eddy Mamani, Carlos Lopez (+ los que cree el admin).

## 2. Dónde está cada cosa
- Repo: `github.com/Suuzuaw/boletas-voicew` (público; rama `main`).
- Web: `https://suuzuaw.github.io/boletas-voicew/` (GitHub Pages por Actions).
- APK: Releases del repo (`apk-N`, el más nuevo). El APK solo es un contenedor: **la lógica llega por la web**, así que casi todo cambio se publica sin APK nuevo.
- Base de datos: Supabase, proyecto `liuotqpxbmfkveqdiktc` (us-east-1, **plan gratuito**: 1 GB archivos, 500 MB base, se pausa tras 1 semana sin uso). URL y llave pública están en `www/config.js` (es pública a propósito).
- Archivos: `www/index.html` (toda la app, ~95 KB), `www/sw.js` (caché offline), `www/version.json` (aviso de versión), `www/capacitor.js` + librerías locales (`supabase.js`, `pdf.min.js`, `xlsx.full.min.js`), `capacitor.config.json` (`server.url` apunta a la web), `package.json` (plugins Capacitor), `.github/workflows/build.yml`.

## 3. Cuentas y roles
- Inicio de sesión **solo con nombre + contraseña** (sin correo). La app convierte el primer nombre en `usuario@voicewave.app` (sin acentos, minúsculas). Dos técnicos con el mismo primer nombre necesitan un usuario distinto.
- Administrador: usuario `admin`, rol `supervisor` en `tecnicos`. Técnicos: rol `tecnico`.
- El admin crea técnicos y cambia contraseñas **desde la app** (funciones SQL `crear_tecnico`, `cambiar_clave_tecnico`). No guardar contraseñas en ningún archivo.
- Conviene desactivar el registro libre en Supabase (Authentication → Sign In → "Allow new users to sign up" = apagado).

## 4. La app (`www/index.html`)
Un solo script. Convenciones: funciones globales, strings con plantillas, sin framework. Estado en memoria + `localStorage` (`boletas_v2` borradores, `ord_v1` lista de órdenes, `tema`, `bp`, etc.) + IndexedDB `boletas/bg` (imágenes de fondo).
Mapa de funciones por tema:
- **Pantallas:** `login`, `lista` (técnico), `admin`, `detalle`/`fichaHTML`/`pageHTML` (boleta), `paint` (re-render general), `modal`/`modalH` (ventanas).
- **Formularios sobre el PDF:** la constante `C` (JSON dentro del script) define, por tipo de boleta, una lista de campos `[clave, x, y, ancho, alto, tipo, etiqueta, fuente, extra?]` en **puntos PDF** (595×842). Tipos: `t` texto, `n` número, `ta` párrafo (extra `{b,l}` = línea base y salto para escribir sobre las líneas punteadas), `tm` hora, `dt` fecha, `dd/mo/hh/mi` partes de fecha/hora, `mat` material, `sg` firma, `cq` croquis, `ck` casilla ✕, `cv` círculo, `sel` sí/no, `tx` texto fijo. Para calibrar: renderizar el PDF con `pdftoppm`, dibujar las cajas con PIL y mirar la imagen. `openEd`/`okEd` editan, `exportar` pinta todo sobre el fondo y genera JPG (el doble de resolución).
- **Tipos de boleta (`forms`):** `pex` (instalación fibra), `inst` (formulario rojo), `baja`, `pexT` (traslado: sin "Equipo"), `axs` (Instalación Axs+, TS), `bajaT` (baja traslado). El tipo se detecta al cargar el PDF en `leer`. Baja traslado = baja cuyo OT termina en B **y** cuyo OT base es un traslado (`convBajaUP`, y al asignar se consulta la base). Combos (Axs+ ↔ fibra, baja ↔ traslado) se enlazan por `datos_tecnicos.enlace`; `heredar` copia nombre y firma del cliente.
- **Lectura de PDF:** `extraer` (cliente, dirección, teléfono, ruta, OT, enlace) y `extraerAcceso` (datos de la boleta roja) usan posiciones de texto de pdf.js; `parseMaestro` lee el PDF maestro de ODN/NAP (Rutas AXS). Probados con los PDF reales en Node con `pdfjs-dist` (build legacy).
- **Admin:** `cargarAdmin`, `subir` (asignar), `rojo` (cargar formulario rojo diario), `maestro`, `verBoleta` (editable), `cambiarEstado`, `cambiarFecha`, `guardarTel`, `guardarComentario`, `crearTecnico`, `descargarExcel`, `sinAzul`/`elimSin`, `eliminar`.
- **Sincronización:** ver §6. Progreso visible: `PRG`, `progOn`, `setP`.
- **Nativo (solo APK):** `PLUGS()` usa `Capacitor.registerPlugin` (Share, Filesystem, Media). `descargar` guarda en galería (álbum "Boletas") con el plugin Media; si el APK es antiguo (`hayMedia()` falso) avisa.
- **Otros:** tema claro/oscuro/auto (`temaAct`, `applyTema`), aviso de versión (`aviso`, `APP_VER`, `CHANGES`), latido de dispositivos (`beat`).

## 5. Base de datos (Supabase)
Tablas `public`: `tecnicos` (id=auth.users.id, nombre, rol, activo, usuario), `ordenes` (ot único, tipo, cliente, teléfono, ruta olt/odn/nap/po, plan, distancias, `estado` ∈ asignada|en_proceso|cerrada|suspendida, `motivo_suspension`, `comentario_admin`, `estado_manual`, `asignada_en`, `tecnico_id`, `fondos` {forma→ruta en Storage}, `croquis_path`, `datos_tecnicos` (acceso + enlace), `etiqueta`), `materiales_catalogo` (nombres exactos de la app; usar `activo`), `materiales_usados`, `bajas_detalle`, `equipos`, `cierres` (datos del cierre + `datos` jsonb), `borradores` (`datos`+`ts` por campo, para sincronizar), `red_nodos` (ODN/NAP con lat/lon), `dispositivos` (versión de la app por teléfono). Vistas viejas `v_planilla_*` (el Excel real se arma en la app).
Funciones: `private.es_supervisor()`, `crear_tecnico`, `cambiar_clave_tecnico`, `mergear_borrador` (fusiona por campo, gana el `ts` mayor).
**RLS:** técnico ve solo lo suyo (`tecnico_id = auth.uid()`); `supervisor` ve y edita todo; solo el supervisor sube archivos y crea órdenes.
Storage: bucket privado `boletas`, rutas `OT/pex.jpg`, `OT/inst.jpg`, `OT/baja.jpg`, `OT/croquis.jpg`… El técnico solo lee las carpetas de sus órdenes.
Realtime activo en `borradores` y `ordenes`.
Para probar RLS sin ensuciar: bloque `DO $$ … set local role authenticated … raise exception 'resultado' $$` (se revierte solo).

## 6. Sincronización (lo más delicado)
- Cada boleta tiene un estado local `D(id)`; `save()` marca la hora de cada campo cambiado (`stamp`, claves planas: `m:Material`, `k:idMarca`, resto). `flat`/`canon`/`hash` evitan falsos cambios.
- `draftSync` empuja solo los campos modificados con `mergear_borrador` y trae lo nuevo (`borradores` desde el puntero `bp`). Gana el cambio más reciente por campo (depende del reloj del teléfono).
- Estado del servidor manda: si el admin pone Cerrada/Reabre, el teléfono lo aplica en `pull`. `hid()` rellena boletas cerradas desde `cierres.datos` (cierres hechos con versiones antiguas).
- Cierre: `pushCierre` escribe `cierres`, `materiales_usados`, `equipos`, `bajas_detalle`. El admin también puede usarlo (`adminCierre`, botón "Guardar cierre").
- Disparadores: al guardar (0,7 s), Realtime (`rtStart`), cada 20 s, al volver a la pestaña, al reconectar. Candado `syncing`/`again` evita sincronizaciones simultáneas.
- Al cambiar de cuenta en un teléfono se borran los datos locales (`wipeLocal`).

## 7. Flujo diario del administrador
Cargar PDF (PEX/bajas/Axs+/traslados) → asignar técnico → cargar el formulario rojo del día (se une por OT) → el técnico llena y cierra → el admin revisa (Ver boleta, editable), comenta, cambia estado/fecha/teléfono → Excel (solo boletas cerradas con cierre; hojas Instalaciones y Bajas, sin firmas).

## 8. Publicar un cambio
1. Pedir al usuario un **token clásico** de GitHub (permisos `repo` + `workflow`, 7 días). Debe borrarlo al terminar. Nunca guardarlo en archivos.
2. Editar `www/index.html`. **Subir versión**: `APP_VER`, `CHANGES` (lista que verán los técnicos) y `www/version.json`. Si cambia `sw.js`, subir el nombre de la caché (`boletas-vN`).
3. Probar: `node --check` del script, pruebas de lógica en Node (sincronización, extracción de PDF), y para posiciones de formularios, imagen con cajas dibujadas.
4. `git push` a `main` → corre `Construir app` (APK + web). Mirar con la API de Actions el resultado de cada trabajo y el estado del despliegue.
5. Un push **solo de documentación** debe llevar `[skip ci]` en el mensaje para no generar un APK inútil.
- **Fallo conocido:** el paso `deploy-pages` a veces falla ("No artifacts named github-pages" / "Deployment failed, try again later"), a veces durante horas. No es el código. Reintentar con una **ejecución nueva** (`workflow_dispatch`), no con "re-run"; si falla, publicar otro commit. El APK a veces falla en Gradle por red: `rerun-failed-jobs`.
- Plugins nativos nuevos (galería, etc.) exigen **APK nuevo** (se construye en la misma ejecución).
- Si un teléfono "no se actualiza": ver la versión al pie de pantalla; botón "Actualizar ahora" borra caché; APK anteriores al 4 traen la web adentro y no se actualizan.

## 9. Decisiones y trampas ya vividas
- Los PDF de AXS: no cambiar coordenadas sin mirar la imagen; los de la boleta azul y roja cambian poco.
- `localStorage` aguanta ~5 MB (~100 boletas con firmas por teléfono): **pendiente** limpiar boletas cerradas y enviadas con más de unos días. Si se llena, no avisa.
- Excel solo incluye boletas con `cierres`; una boleta cerrada por el admin sin cierre no sale hasta "Guardar cierre" o hasta que el teléfono la envíe.
- El complemento Media de Android no pide permisos (guarda en su carpeta de medios).
- Firma: se guarda como trazos (`firmaS`) y PNG; también se puede pegar desde foto. La firma ya no es obligatoria para cerrar.
- Eliminar sin Azul: no borra Axs+, traslados ni bajas (revisa `fondos.pex|pexT|axs`).
- Ocultas para el admin: formularios rojos que aún no tienen boleta azul (`tecnico_id` nulo).

## 10. Ideas pendientes (no pedidas aún)
Limpieza automática de datos locales; cuadro de almacenamiento en el admin; dividir `index.html` en archivos (`sync`, `admin`, `formularios`) para que cada cambio lea menos código; botón de tema dentro de la boleta abierta.

## 11. Preferencias del usuario
Respuestas en español. Prefiere que se resuelva y se verifique, y que se le diga con claridad qué probar. Está preocupado por el consumo de uso de Claude: agrupar cambios, no releer lo ya sabido, mensajes cortos.
