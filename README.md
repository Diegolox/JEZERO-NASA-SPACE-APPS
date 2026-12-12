<div align="center">

# JEZERO

### Aprender a vivir en Marte empieza en tus manos.

Un juego educativo que conecta una base marciana impresa en 3D, cuatro pantallas táctiles y un gemelo digital para gestionar recursos y resolver averías entre varios jugadores.

**[Jugar a la demo](https://nasa.juan.re/) · [Ver el vídeo de presentación](https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4) · [Explorar la maqueta](#la-maqueta-en-3d) · [Galería original](GALERIA.md)**

![Render de JEZERO: cuatro estaciones alrededor del centro de mando](assets/galeria/maqueta-vista-general.png)

*Proyecto de Juan y Diego para NASA Space Apps 2026 · Build a Junior Astronaut Mission Trainer.*

</div>

## Una colonia que necesita de todos

En JEZERO, una base en Marte depende del equilibrio entre agua, energía, minerales, comida y oxígeno. Cada mejora abre nuevas posibilidades, pero también aumenta las necesidades de la colonia. Una tormenta de polvo puede reducir la generación solar y obligar al equipo a reaccionar.

La experiencia combina las decisiones del centro de mando con acciones en las pantallas de la maqueta: producir recursos, limpiar, regar o reparar. El gemelo digital muestra cómo esas acciones cambian la base. El objetivo es que los jugadores exploren la relación entre sus sistemas mientras juegan juntos.

## Pruébalo en el navegador

**[Abrir la demo de JEZERO →](https://nasa.juan.re/)**

La versión web permite jugar sin tener la maqueta ni instalar el proyecto. Incluye tutorial, estaciones virtuales y guardado de la partida en el navegador. El idioma se puede cambiar entre español e inglés en los ajustes.

1. Sigue el tutorial para conocer la base y sus primeros paneles solares.
2. Acércate a una estación y utiliza su pantalla virtual para producir o resolver una avería.
3. Invierte los recursos en mejoras, construye instalaciones y amplía la colonia.

![Captura directa del gemelo digital de JEZERO sobre Marte](assets/galeria/software-vista-frontal.png)

*Captura directa de la aplicación en modo demo local, con interfaz en español (12-12-2026). Los recursos corresponden al estado de demostración.*

## Cómo funciona

| Parte | Qué hace |
| --- | --- |
| **Maqueta física** | Reúne cuatro estaciones con ESP32 y pantallas táctiles de 2,8 pulgadas, dentro de carcasas impresas en 3D. |
| **Centro de mando** | En móvil, tableta u ordenador, permite consultar recursos, comprar mejoras y gestionar la colonia. |
| **Gemelo digital** | Representa la base en 3D: instalaciones, colonos, ciclo de iluminación, tormentas y averías. |
| **Sistema de juego** | En la instalación física, un servidor coordina el estado de la partida y las placas por Wi-Fi. La demo pública ejecuta el juego en el navegador con estaciones virtuales. |

Las cuatro estaciones dan forma a las necesidades de la base:

| Estación | Papel en la colonia |
| --- | --- |
| 💧 **Agua** | Abastecimiento y reserva de agua para los sistemas de la base. |
| ⚡ **Energía** | Generación y almacenamiento para mantener las instalaciones en marcha. |
| ⛏️ **Mina** | Obtención de minerales para construir y mejorar. |
| 🌱 **Invernadero** | Producción de comida, vinculada a los recursos disponibles. |

### De la avería a la recuperación

Una alerta requiere algo más que esperar: los jugadores intervienen en la estación afectada. Cada módulo tiene su propia mascota y gestos de interacción. Las pantallas ofrecen indicaciones y respuesta visual durante la reparación.

![Animación de las interacciones y reparaciones de las estaciones](assets/reparaciones.gif)

En el caso de la tormenta, el polvo reduce la generación solar. El equipo debe atender la energía y recuperar el funcionamiento de la base mientras vigila el resto de recursos.

![Tormenta de polvo en el gemelo digital y caída de la generación de energía](assets/tormenta.jpg)

El juego utiliza situaciones inspiradas en la exploración espacial y ofrece datos con sus fuentes en su sección NASA. Los tiempos, los costes y las reparaciones se simplifican para jugar; JEZERO es un prototipo educativo y no se presenta como un simulador científico ni como un método de aprendizaje con eficacia medida.

## La maqueta en 3D

El diseño integra las cuatro estaciones, un terreno modular, conexiones entre edificios y un soporte central para el dispositivo de mando. Cada estación se reconoce tanto por su edificio como por su pantalla.

[![Vista animada de la maqueta 3D de JEZERO](assets/maqueta-jezero.gif)](assets/maqueta-jezero.mp4)

**[Ver la animación 3D en MP4](assets/maqueta-jezero.mp4)**

Estas imágenes y la animación son renders del diseño. El siguiente fotograma muestra la maqueta física en uso:

![Interacción con una pantalla táctil de la maqueta física de JEZERO](assets/maqueta-en-uso.jpg)

*Fotograma del vídeo de presentación.*

Los modelos se muestran mediante renders y vídeo. Los archivos CAD, STL y de fabricación se mantienen privados.

### Galería de imágenes originales

[![Primer plano del diseño 3D original de JEZERO](assets/galeria/maqueta-primer-plano.png)](GALERIA.md)

**[Ver las cinco imágenes a resolución completa →](GALERIA.md)**

Renders originales de la maqueta y capturas nuevas del software, sin extraer imágenes de vídeo. La galería identifica su procedencia y reúne material para la presentación del proyecto y las webs de Diego y del IEEE.


## Vídeo de presentación

[![Abrir el vídeo de presentación de JEZERO](assets/gemelo-digital.jpg)](https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4)

**[Ver el vídeo de 30 segundos →](https://github.com/Diegolox/JEZERO-NASA-SPACE-APPS/releases/download/presentacion/video_30s.mp4)**

Voz en inglés y subtítulos en español. Combina secuencias de ambientación generadas con IA, imágenes del gemelo digital y tomas de interacción con la maqueta real.

## Autores y derechos

**Juan · [@juanre7](https://github.com/juanre7)**  
**Diego · [@Diegolox](https://github.com/Diegolox)**

Este repositorio es la presentación pública de JEZERO. El código fuente, el firmware, los diseños de fabricación y la documentación de desarrollo se mantienen en el repositorio privado del equipo.

**© 2026 Juan y Diego. Todos los derechos reservados sobre el contenido original de JEZERO.** No se concede una licencia de código abierto ni una autorización general para reutilizar, modificar, fabricar o comercializar nuestros materiales. Para solicitar permisos o hablar del proyecto, contacta con sus autores a través de sus perfiles de GitHub. Consulta el [aviso de derechos](RIGHTS.md).

Los recursos de terceros conservan sus propios derechos y condiciones. La referencia a NASA Space Apps describe el contexto del proyecto y no implica respaldo oficial de NASA.
