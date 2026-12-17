<h1 align="center">JEZERO</h1>
<p align="center"><strong>Aprender a vivir en Marte empieza en tus manos.</strong></p>
<p align="center">Una base marciana, cuatro estaciones táctiles y un mundo compartido.</p>

<h2 align="center"><a href="https://nasa.juan.re/">Juega a JEZERO en nasa.juan.re</a></h2>
<p align="center">Ponte al mando de tu propia colonia en Marte.<br><strong>Abre la demo en el navegador, sigue el tutorial y prueba las estaciones sin instalar nada.</strong></p>

<p align="center">
  <a href="https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4"><strong>Ver el vídeo</strong></a> &nbsp; · &nbsp;
  <a href="GALERIA.md"><strong>Explorar la galería</strong></a>
</p>

<p align="center">
  <a href="https://nasa.juan.re/"><img src="assets/galeria/maqueta-vista-general.png" alt="Render de JEZERO: cuatro estaciones táctiles alrededor del centro de mando" width="960"></a>
  <br>
  <sub>Proyecto de Juan y Diego para NASA Space Apps 2026 · Build a Junior Astronaut Mission Trainer</sub>
</p>

## Una colonia que necesita de todos

<p align="justify"><strong>JEZERO es un juego educativo que une una maqueta impresa en 3D con su gemelo digital.</strong> Varios jugadores gestionan una base en Marte: producen recursos, amplían las instalaciones y resuelven averías en las pantallas de sus cuatro estaciones. Un móvil, una tableta o un ordenador actúa como centro de mando.</p>

<p align="justify">La colonia depende del equilibrio entre agua, energía, minerales, comida y oxígeno. Cada mejora abre nuevas posibilidades y aumenta las necesidades de la base. Una tormenta puede reducir la generación solar y obligar al equipo a reaccionar: las decisiones del centro de mando se combinan con las acciones en la maqueta.</p>

<table>
  <tr>
    <th width="50%">La maqueta</th>
    <th width="50%">El gemelo digital</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="assets/galeria/maqueta-primer-plano.png"><img src="assets/galeria/maqueta-primer-plano.png" alt="Primer plano del diseño 3D con las estaciones y el refugio" width="460"></a>
      <p align="left">Cuatro estaciones con pantalla táctil, carcasas impresas en 3D y un centro de mando para compartir las decisiones.</p>
      <sub>Render del diseño con las pantallas del juego.</sub>
    </td>
    <td align="center" valign="top">
      <a href="assets/galeria/software-vista-frontal.png"><img src="assets/galeria/software-vista-frontal.png" alt="Captura directa de la base marciana en el software de JEZERO" width="460"></a>
      <p align="left">La base cobra vida en el navegador: instalaciones, colonos, recursos, iluminación, tormentas y averías.</p>
      <sub>Captura directa de la demo local.</sub>
    </td>
  </tr>
</table>

## Tu primera misión empieza en nasa.juan.re

<p align="justify">La <a href="https://nasa.juan.re/"><strong>demo pública de JEZERO</strong></a> permite jugar sin maqueta y sin instalar el proyecto. Incluye tutorial, estaciones virtuales y guardado de la partida en el navegador. Puedes cambiar entre español e inglés en los ajustes.</p>

1. **Conoce la base.** Sigue el tutorial y pon en marcha tus primeros paneles solares.
2. **Actúa en las estaciones.** Utiliza sus pantallas virtuales para producir o resolver una avería.
3. **Haz crecer la colonia.** Invierte los recursos en mejoras, construye instalaciones y amplía la base.

<p align="center">
  <a href="https://nasa.juan.re/"><img src="assets/galeria/software-vista-colonia.png" alt="Perspectiva de la colonia con sus instalaciones de energía, agua y cultivo" width="960"></a>
  <br>
  <sub>Captura directa de la aplicación en modo demo local, con interfaz en español · 12-12-2026.</sub>
</p>

<p align="center"><a href="https://nasa.juan.re/"><strong>Empieza tu partida en nasa.juan.re</strong></a><br><sub>Sin maqueta ni instalación · Tutorial incluido · Español e inglés</sub></p>

## Cuatro estaciones, una misma base

<p align="justify">Los sistemas dependen unos de otros. La energía sostiene las instalaciones; el agua y la comida permiten mantener la colonia; los minerales hacen posible construir y mejorar. Cada estación tiene su propia mascota y gestos de interacción.</p>

| Estación | Su papel en la colonia |
| :--- | :--- |
| 💧 **Agua** | Abastecimiento y reserva de agua para los sistemas de la base. |
| ⚡ **Energía** | Generación y almacenamiento para mantener las instalaciones en marcha. |
| ⛏️ **Mina** | Obtención de minerales para construir y mejorar. |
| 🌱 **Invernadero** | Producción de comida, vinculada a los recursos disponibles. |

### De la avería a la recuperación

<p align="justify">Una alerta requiere algo más que esperar: los jugadores intervienen en la estación afectada. Limpiar, regar o reparar produce una respuesta visible en su pantalla y en el gemelo digital. Durante una tormenta de polvo, el equipo debe recuperar la generación solar mientras vigila el resto de recursos.</p>

<p align="center">
  <img src="assets/reparaciones.gif" alt="Animación de las mascotas y los gestos de reparación de las cuatro estaciones" width="640">
  <br>
  <sub>Indicaciones, gestos y respuesta visual en las pantallas de las estaciones.</sub>
</p>

<details>
<summary><strong>Cómo se conectan la maqueta y el software</strong></summary>

| Parte | Función |
| :--- | :--- |
| **Estaciones físicas** | Cuatro placas ESP32 con pantallas táctiles de 2,8 pulgadas se conectan por Wi-Fi. |
| **Centro de mando** | Permite consultar recursos, comprar mejoras y gestionar la colonia desde móvil, tableta u ordenador. |
| **Gemelo digital** | Representa el estado de la base y muestra la respuesta a las acciones de los jugadores. |
| **Sistema de juego** | En la instalación física, un servidor coordina la partida y las placas. La demo pública ejecuta el juego en el navegador con estaciones virtuales. |

</details>

<details>
<summary><strong>La tormenta de polvo en acción</strong></summary>

<p align="justify">El polvo reduce la generación solar. La imagen muestra ese cambio de energía en el gemelo digital durante la presentación del proyecto.</p>

<p align="center">
  <img src="assets/tormenta.jpg" alt="Tormenta de polvo y caída de la generación de energía en JEZERO" width="900">
  <br>
  <sub>Fotograma del vídeo de presentación.</sub>
</p>

</details>

<p align="justify"><sub>JEZERO se inspira en la exploración espacial y ofrece datos con sus fuentes en la sección NASA del juego. Los tiempos, los costes y las reparaciones están simplificados para jugar. Es un prototipo educativo; no se presenta como un simulador científico ni como un método de aprendizaje con eficacia medida. Las capturas de la demo local muestran un estado de demostración sin conexión a placas físicas.</sub></p>

## El diseño de la maqueta

<p align="justify">El diseño reúne las cuatro estaciones sobre un terreno modular, con conexiones entre edificios y un soporte central para el dispositivo de mando. Cada estación se reconoce por su edificio, su color y su pantalla: ocre en la Mina, azul en Agua, paneles solares en Energía y verde en el Invernadero.</p>

<p align="center">
  <a href="assets/maqueta-jezero.mp4"><img src="assets/maqueta-jezero.gif" alt="Vista animada del diseño 3D de la maqueta JEZERO" width="800"></a>
  <br>
  <sub>Render animado del diseño con las pantallas del juego · <a href="assets/maqueta-jezero.mp4">Ver en MP4</a></sub>
</p>

<table>
  <tr>
    <th width="50%">El centro de mando</th>
    <th width="50%">La maqueta en uso</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="assets/galeria/centro-de-mando.png"><img src="assets/galeria/centro-de-mando.png" alt="Render del dispositivo de mando en horizontal entre las estaciones" width="460"></a>
      <br><sub>Render con el juego abierto en horizontal.</sub>
    </td>
    <td align="center" valign="top">
      <a href="assets/galeria/prototipo-en-uso.webp"><img src="assets/galeria/prototipo-en-uso.webp" alt="Foto de JEZERO en uso: las cuatro estaciones táctiles y la colonia virtual en una tableta" width="460"></a>
      <br><sub>Foto del prototipo en uso · <a href="https://diegolop.es/blog">Blog de Diego</a>.</sub>
    </td>
  </tr>
</table>

<p align="center"><a href="GALERIA.md"><strong>Ver la galería de imágenes originales</strong></a><br><sub>Una foto del prototipo, tres renders y dos capturas directas del software a resolución completa.</sub></p>

## La presentación, en 30 segundos

<p align="center">
  <a href="https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4"><img src="assets/gemelo-digital.jpg" alt="Abrir el vídeo de presentación de JEZERO" width="680"></a>
  <br><br>
  <a href="https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4"><strong>Ver el vídeo de presentación</strong></a>
  <br>
  <sub>Voz en inglés · Subtítulos en español</sub>
</p>

<p align="justify">El vídeo combina secuencias de ambientación generadas con IA, imágenes del gemelo digital y tomas de interacción con la maqueta real.</p>

## Juan y Diego

<p align="center">
  <strong>Juan</strong> · <a href="https://github.com/juanre7">@juanre7</a>
  &nbsp;&nbsp; / &nbsp;&nbsp;
  <strong>Diego</strong> · <a href="https://github.com/Diegolox">@Diegolox</a>
</p>

<p align="justify">Este repositorio es la presentación pública de JEZERO. El código fuente, el firmware, los diseños CAD, los STL, los archivos de fabricación y la documentación de desarrollo se mantienen privados.</p>

<p align="justify"><strong>© 2026 Juan y Diego. Todos los derechos reservados sobre el contenido original de JEZERO.</strong> No se concede una licencia de código abierto ni una autorización general para reutilizar, modificar, fabricar o comercializar nuestros materiales. Para solicitar permisos o hablar del proyecto, contacta con sus autores. Consulta el <a href="RIGHTS.md">aviso de derechos</a>.</p>

<p align="justify"><sub>Los recursos de terceros conservan sus propios derechos y condiciones. La referencia a NASA Space Apps describe el contexto del proyecto y no implica respaldo oficial de NASA.</sub></p>
