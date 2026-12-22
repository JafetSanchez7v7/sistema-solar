# Sistema Solar

Simulación interactiva del Sistema Solar en un solo archivo HTML, con Three.js, WebGL2 y shaders GLSL propios. Las posiciones, las fases y los eclipses se calculan con datos astronómicos reales.

![Vista general](capturas/general.jpg)

| Estaciones e inclinación axial | Saturno y la sombra sobre sus anillos |
|---|---|
| ![Estaciones](capturas/estaciones.jpg) | ![Saturno](capturas/saturno.jpg) |

Eclipse solar del 2 de agosto de 2027, con la sombra de la Luna sobre el norte de África:

![Eclipse solar](capturas/eclipse.jpg)

## Cómo ejecutarlo

Descarga `index.html` y ábrelo en un navegador con WebGL2. No hay que instalar nada, pero hace falta conexión a internet para cargar Three.js desde jsDelivr.

## Qué incluye

- **Órbitas:** ecuación de Kepler con los elementos orbitales del JPL; orientación de los ejes según la IAU.
- **Luna y eclipses:** términos principales de la teoría lunar de Meeus. Un buscador salta al próximo eclipse solar o lunar.
- **Lunas:** las 460 conocidas de los planetas y Plutón según el JPL (diciembre de 2026). Las 24 mayores tienen superficie propia; las otras 436 son rocas seleccionables, con buscador, ficha y capa propia.
- **Shaders:** fotosfera y corona solar, dispersión Rayleigh y Mie, luces nocturnas, sombras de nubes y sombras analíticas en anillos y lunas.
- **Texturas:** generadas en el navegador con ruido de Perlin y Web Workers, sin imágenes externas.
- **Asteroides:** 4 000 rocas instanciadas cuya órbita se resuelve en la GPU.
- **Modo estaciones:** eje, ecuador, trópicos y horas de luz según la latitud.
- **Calidad adaptable:** ajusta el suavizado y la resolución según la gráfica.

## Controles

| Acción | Control |
|---|---|
| Seguir un cuerpo | Clic, o teclas `0` a `9` (`9` = Plutón) |
| Girar y acercar | Arrastrar y rueda |
| Pausar | `Espacio` |
| Inspeccionar el eje | `I` |
| Vista general | `V` |
| Ocultar el panel | `H` |

## Limitaciones

- Los tamaños y las distancias están comprimidos en pantalla; a escala real los planetas no se verían.
- Las órbitas planetarias son más precisas entre 1800 y 2050, aunque se aceptan fechas de los años 1000 a 3000.
- Las lunas añadidas siguen elipses con precesión ajustadas a JPL Horizons (2000–2050 aprox.). En las irregulares, que el Sol perturba mucho, el error típico es de unos grados; lejos de esas fechas crece.
- El tamaño de casi todas las lunas menores es una estimación a partir de su brillo, y su forma en pantalla es inventada.
- No incluye lunas de asteroides ni de otros planetas enanos.
- A gran velocidad, los giros rápidos se limitan para evitar parpadeos.

## Créditos

Idea y dirección de Jafet Sánchez. Código escrito con [Claude Code](https://claude.com/claude-code).

Datos: JPL (elementos orbitales, Horizons y parámetros físicos de satélites), Wikipedia (radios estimados, años de descubrimiento y nombres en español de las lunas), IAU (polos y rotación), Jean Meeus, *Astronomical Algorithms*, y [Natural Earth](https://www.naturalearthdata.com/) (costas, lagos y ciudades, dominio público). Motor 3D: [Three.js](https://threejs.org/).
