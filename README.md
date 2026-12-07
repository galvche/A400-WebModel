# Maqueta 3D A400M Atlas

Visor web interactivo para explorar la malla STL y consultar datos públicos del A400M. Los esquemas, la secuencia de montaje y la visualización de flujo son recursos ilustrativos, no herramientas de ingeniería.

## Estructura

```text
.
├── index.html
├── README.md
└── assets/
    ├── branding/
    │   └── airbus-logo.png
    └── models/
        └── test_avioncompleto.stl
```

## Tecnologias

- HTML, CSS y JavaScript, sin proceso de compilación.
- Three.js r128 para renderizar la escena 3D.
- `STLLoader` para cargar la geometría original y OrbitControls para inspeccionarla.
- La interfaz de escritorio incluye una ficha de portada desplegable y el control «Vista libre», que oculta los paneles y el HUD sin cambiar el modelo.
- La presentación usa una identidad visual independiente y un panel de recorrido ligado a la fase visible; no representa un producto oficial de Airbus.
- El encabezado usa el PNG transparente del logo de Airbus guardado localmente en `assets/branding/airbus-logo.png`.
- La pantalla de carga muestra el progreso del STL y acompaña su entrada en escena. El recorrido guiado desplaza la página a velocidad constante y alterna la entrada lateral de las tarjetas.
- Un indicador de escritorio muestra en vivo los FPS de renderizado 3D, con colores según el ritmo de frames y un estado de pausa en las vistas 2D.
- El archivo STL se centra y escala automáticamente para ajustarse a las dimensiones del visor.
- El STL se muestra en el expositor, el inspector y la visualización de flujo; las líneas de flujo y los datos CFD/FEA son ilustrativos y no proceden de un solver.
- Al cargar el STL, se aíslan geométricamente sus cuatro hélices y un panel lateral del fuselaje. Las hélices se animan desde la malla original; el panel se puede ocultar para abrir un corte reversible. El archivo fuente no se modifica.
- El corte revela una bodega aproximada con suelo, cuadernas y carriles. Esa geometría es independiente y está etiquetada como reconstrucción visual, no como contenido recuperado del STL. Al abrir el corte, la cámara enfoca la zona; al cerrarlo, restaura la vista previa.
- El Inspector permite alternar entre el STL original y el modelo paramétrico desmontable; este último es una reconstrucción aproximada, no una segmentación del STL.
- Las hélices extraídas mantienen la geometría y los colores del STL; sus sentidos de giro son una decisión visual de la maqueta.
- Los segmentos de la malla reutilizan los atributos originales mediante índices para evitar reordenar y duplicar los datos completos del STL.
- La animación de entrada empieza cuando el STL está listo; el modelo paramétrico queda como respaldo si falla la carga.
- El fondo se mantiene neutro; el renderer limita la resolución interna y omite dibujar la escena 3D cuando una vista 2D la cubre.
- La malla STL no participa en el cálculo de sombras para reducir trabajo gráfico redundante.
- Los esquemas 2D de bodega/rampa y motor incluyen elementos conceptuales y se identifican como aproximados; la vista general es vectorial, no una proyección automática del STL.

Las librerías de Three.js se cargan desde CDN, por lo que el navegador necesita conexión a internet. El modelo permanece como archivo local.

## Fuente pública y precisión

La fuente técnica pública consultada es la [página del A400M de Airbus](https://www.airbus.com/en/products-services/defence/military-aircraft/a400m). De ella proceden las cifras mostradas en la web para carga útil máxima (37 t), sección de carga (4 × 4 m), volumen de bodega (340 m³), velocidad máxima (Mach 0,72), combustible interno (hasta 51 t), lanzamiento de carga (hasta 25 t) y capacidad de paracaidistas (hasta 116).

El STL fuente contiene una sola malla de aproximadamente 172 MB y 3,43 millones de triángulos. No incluye una jerarquía de piezas ni geometría interior identificable. En tiempo de carga se separan cuatro regiones de hélice y una sección lateral del fuselaje, validadas visualmente; el resto de la superficie conserva la geometría original. El interior de bodega (suelo, marcos y carriles) es una reconstrucción aproximada, no una geometría recuperada ni un plano de fabricación. Las regiones se detectan por coordenadas de este archivo; si se reemplaza el STL, los límites deberán revisarse.

Los esquemas 2D no son planos oficiales ni tienen tolerancias de fabricación. La visualización de flujo no ejecuta cálculos CFD/FEA, y la secuencia por fases no es una instrucción de montaje o mantenimiento.

## Ejecutar en local

No abras `index.html` directamente como archivo: el navegador bloquea la carga del STL local. Desde la carpeta del proyecto, inicia un servidor estatico:

```powershell
python -m http.server 8000
```

Abre `http://localhost:8000` en el navegador. El estado y el progreso de descarga de la maqueta aparecen en la parte superior de la escena.

## Publicar

Publica la carpeta completa y conserva la ruta `assets/models/test_avioncompleto.stl`. El STL original ocupa aproximadamente 172 MB; comprueba el límite de subida y transferencia de tu alojamiento. Para una web pública con carga más rápida, conviene generar una versión optimizada en GLB y conservar este STL como fuente de alta resolución.
