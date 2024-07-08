# Resumen
**Desoído** es una aplicación móvil diseñada para ofrecer una experiencia inmersiva en la exploración y comprensión de sonidos extintos, enfocándose en la conservación y su representación espacial. Al integrar descripciones textuales y relatos personales, la aplicación transforma la interacción con los paisajes sonoros en un viaje íntimo, conectando la identidad sonora de su entorno.
## Audiencia
La aplicación **Desoído** está dirigida a un público amplio y diverso, abarcando desde jóvenes adultos hasta personas mayores, con un rango de edad aproximado entre 18 y 65 años. Los usuarios interesados en esta aplicación suelen ser aquellos con inclinaciones hacia la historia, la antropología, la conservación del patrimonio cultural, la música, y el arte sonoro.

Además, se espera que la aplicación atraiga a académicos, investigadores, y estudiantes de disciplinas relacionadas con las ciencias sociales y humanas, así como a entusiastas del sonido y la tecnología.

La aplicación será utilizada en diversas circunstancias a lo largo del día, ya sea durante momentos de ocio, en ambientes educativos, o como parte de proyectos de investigación y conservación. "Desoído" ofrece una plataforma para aquellos que buscan una conexión más profunda con su entorno sonoro y desean explorar la riqueza auditiva de su cultura y espacio geográfico. Al responder a las preguntas "¿A quién le importa?" y "¿por qué?", la aplicación destaca su relevancia para cualquier persona interesada en preservar y entender la identidad sonora, proporcionando un recurso valioso para la educación y la apreciación cultural. 

## Experiencia
Un usuario típico de "Desoído" abre la aplicación con la curiosidad de explorar los sonidos extintos de su entorno. Imaginemos a Clara, una estudiante de antropología de 22 años, que inicia la aplicación durante una tarde tranquila en su casa. Intrigada por la posibilidad de conectar con el pasado auditivo de su ciudad, selecciona su barrio como punto de partida.

La pantalla inicial le da la bienvenida con una interfaz intuitiva y cálida, utilizando una paleta de colores terrosos que evocan nostalgia y conexión con el pasado. Clara sigue las instrucciones de la aplicación, que son claras y concisas, guiándola hacia la selección de un nivel. En el nivel uno, se le presenta una pista sonora acompañada de una imagen del barrio. Moviendo la imagen, Clara busca diferentes frecuencias hasta que encuentra el sonido correcto. Al lograrlo, un mensaje de "nivel superado" aparece, brindándole una sensación de logro y motivación para continuar.

Al avanzar, Clara encuentra desafíos más complejos que requieren mayor atención y exploración. Cada sonido descubierto no solo es un logro, sino también una pieza del rompecabezas histórico y cultural de su entorno. A través de estas interacciones, Clara siente una profunda conexión con las historias y las vivencias de generaciones pasadas, transformando su percepción del entorno urbano en el que vive.

Por otro lado, imaginemos a Alejandro, un investigador de 40 años, que utiliza la aplicación durante sus recorridos por la ciudad. Alejandro, usuario avanzado, abre "Desoído" varias veces al día, utilizando sus características para documentar y analizar sonidos extintos. Aprovecha la función de recopilación de descripciones sonoras para añadir sus observaciones y contribuciones, enriqueciendo la base de datos de la aplicación. La posibilidad de interactuar con el entorno sonoro en cualquier momento y lugar le proporciona una herramienta invaluable para su trabajo de campo y sus investigaciones académicas.

En ambos casos, los usuarios de "Desoído" no solo experimentan la satisfacción de descubrir y preservar sonidos extintos, sino que también desarrollan una apreciación más profunda por la historia y la identidad sonora de su comunidad. La aplicación proporciona un medio para que las personas se conecten emocionalmente con su entorno, fomentando un sentido de pertenencia y responsabilidad hacia la conservación del patrimonio sonoro.



# Tecnico

## Modelo de Sonido
* id: Int
* nombre: String
* descripcion: String
* ubicacion: String
* fechaRegistro: Date
* archivoSonoro: Data
* etiquetas: [String]

## Modelo de Usuario
* id: Int
* nombre: String
* correoElectronico: String
* contraseña: String
* fechaRegistro: Date
* nivelActual: Int
* sonidosDescubiertos: [Int] (referencias a id en Modelo de Sonido)

## Modelo de Nivel
* id: Int
* nombre: String
* descripcion: String
* sonidosRequeridos: [Int] (referencias a id en Modelo de Sonido)
* dificultad: Int

## Modelo de Mapa
* id: Int
* nombre: String
* descripcion: String
* zonas: [Zona]

## Modelo de Zona
* id: Int
* nombre: String
* descripcion: String
* coordenadas: [Double] (latitud y longitud)

## Puntos de Vista
Para ofrecer una experiencia de usuario intuitiva y atractiva, se crearán diversas vistas personalizadas en "Desoído". Estas son algunas de las vistas necesarias:

Pantalla de Inicio: Presenta al usuario y proporciona acceso a la navegación principal.
* Vista de Instrucciones: Proporciona una guía paso a paso para nuevos usuarios.
* Vista de Mapa: Muestra un mapa interactivo con zonas desbloqueadas y bloqueadas.
* Vista de Nivel: Presenta los detalles del nivel actual, incluyendo las pistas y objetivos.
* Vista de Juego: Donde los usuarios interactúan con la aplicación para encontrar y reconocer sonidos.
* Vista de Resultados: Muestra los resultados de cada nivel, incluyendo mensajes de éxito y sugerencias.

## Controladores
Cada vista estará gestionada por su correspondiente controlador para manejar la lógica y las interacciones del usuario:

* InicioViewController: Controlador para la pantalla de inicio.
* InstruccionesViewController: Controlador para la vista de instrucciones.
* MapaViewController: Controlador para la vista de mapa.
* NivelViewController: Controlador para la vista de nivel.
* JuegoViewController: Controlador para la vista de juego.
* ResultadosViewController: Controlador para la vista de resultados.

# Hitos semanales
### Semana 4 - Versión Usable
* Configuración del Storyboard
* UITabBarController
* Dos View Controllers
* Diseño de MovieTableViewCell
* Implementación del modelo de Película
* Implementación de NetworkingLayer
* Implementación de PopularTableViewController
* Implementación de DetailedMovieViewController
### Semana 5 - Finalización de Funciones
* Implementación de PersistenceLayer
* Implementación de WishListTableViewController
* Implementación de la funcionalidad para agregar películas a la lista de deseos desde DetailedMovieViewController
### Semana 6 - Pulido Final
* Finalización del diseño y layout para DetailedMovieViewController
* Publicación en la App Store
* Descripción de la App
* Capturas de pantalla
* Nombre final de la App
