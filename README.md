# Piso Perillo – visor 3D

Visor web (solo lectura) del modelo de Blender del piso.

- `escenas/*.glb` – una exportación por cada escena de `perillo.blend` (Original, Opción península, Opción cierre cocina)
- `scenes.json` – lista de escenas, qué objeto pertenece a cada capa y colores de respaldo para los materiales procedurales
- `opciones/*.glb` – opciones activables que se superponen a cualquier escena; se exportan de estas colecciones de `perillo.blend`:
  - `suelo-porcelanico.glb` ← `10 Opcion suelo porcelanico`
  - `ventanas-estandar.glb` ← `11 Opcion ventanas estandar` (V.1 / V.2, antepecho 1,075 m)
  - `ventanas-mejora.glb` ← `12 Opcion ventanas mejora` (V.3 / V.4, a 0,25 m del suelo)
  - `puerta-terraza-oscilobatiente.glb` ← `13 Puerta terraza fijo oscilobatiente`
  - `puerta-terraza-corredera.glb` ← `14 Puerta terraza corredera elevable`
  - `encimera-bajo-ventana.glb` ← `15 Opcion encimera bajo ventana` (solo con ventana estándar; oculta `Cortina_cocina`)
  - `columna-hornos.glb` ← `16 Opcion columna hornos` (prueba: columna de 60 cm con horno y microondas junto a la ventana de la cocina)
  - `cocina-electrodomesticos.glb` ← `17 Opcion cocina electrodomesticos` (de la ventana al pasillo: columna con horno HSG7584B1 + microondas BER7321B1, fregadero VATTUDALEN 86×47 con el lavavajillas Balay 3VS5032IP bajo el escurridor, encimera libre, placa de gas PNC6B6K40, encimera libre y nevera Bosch KGN392I1F; oculta `Cocina`)
  Los objetos cuyo nombre empieza por `Estor_` se encienden/apagan con la casilla «Estores».
- `index.html` – el visor (three.js)

## Verlo en local

Abrir `index.html` con doble clic no funciona (el navegador bloquea la carga del modelo). Desde esta carpeta:

    python3 -m http.server 8000

y abrir http://localhost:8000

## Publicarlo en GitHub Pages

1. Crear un repositorio y subir el contenido de esta carpeta `web/`.
2. En el repo: Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. La web queda en `https://<usuario>.github.io/<repo>/`.

## Actualizar

Al cambiar el modelo en Blender, volver a exportar cada escena a `escenas/<escena>.glb` (File → Export → glTF 2.0, formato .glb, "Visible objects" + "Active scene", sin cámaras ni luces), regenerar `scenes.json` si cambian los objetos, y subir los cambios. Si se añade una escena nueva hay que añadirla también a `scenes.json`.

Las opciones se definen en `options` dentro de `scenes.json`. Para exportarlas: seleccionar solo los objetos de la colección y File → Export → glTF 2.0 (.glb) con "Selected objects", guardando en `opciones/<archivo>.glb`. El estado de las opciones queda en la URL (p. ej. `#original&suelo=porcelanico&ventanas=estandar&puerta=corredera&estores=0`).

Tras exportar, cambia `version` en `scenes.json` (p. ej. la fecha) para que los navegadores descarguen los modelos nuevos en lugar de los guardados en caché.

## three.js

three.js r170 se sirve desde `vendor/three/` (copia de mrdoob/three.js, licencia MIT) en lugar de un CDN, para que bloqueadores como DuckDuckGo Privacy Essentials no impidan cargar el visor.
