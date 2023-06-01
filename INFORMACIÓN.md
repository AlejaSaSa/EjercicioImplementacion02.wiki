***
Ver: [DIAGRAMA UML](https://app.genmymodel.com/api/projects/_pisZgP83Ee2JlLbgf0QSMg/diagrams/_pisZg_83Ee2JlLbgf0QSMg/svg)
***
**Contexto**: En este momento existe un auge de las plataformas digitales de generación de contenido, especialmente plataformas de streaming, donde personas comparten en tiempo real con una audiencia diferentes actividades.

Se quiere construir una aplicación que permita explorar todos los canales de todas las plataformas de streaming en un solo lugar.

Una plataforma tiene un nombre, un logo, una descripción y una empresa que la patrocina. Cada plataforma tiene un conjunto de canales. De cada canal se requiere su nombre, un banner, el nombre del streamer, y un espacio para agregar una descripción detallada.

Un streamer tiene un nickname, una descripción y una lista de redes sociales. Cada stream realizado por un streamer en un canal tiene una lista de categorías que facilitan la búsqueda. Las categorías se refieren a actividades que ocurren durante un stream como juegos; espacios en los que se realiza el stream (en estudio. o en un espacio abierto); y temas que se abordan (música, política) Las categorías tienen un nombre, una descripción y una imagen.

***
> # Clases, atributos y otros
* Aplicación: Cuenta con el atributo nombre y esta unida a plataforma.
* Plataforma: Tiene los atributos nombre,logo y descripción unida a empresa y a canal ademas de la opción de añadir una nueva plataforma.
* Empresa:Quien patrocina las plataformas con atributos nombre y nit.
* Canal: Tiene los atributos nombre, banner y descripción, la función de agregar un nuevo canal y conectada a stremer y categoria.
* Categoria: Tiene atributos de nombre,descripción e imagen que va unido a actividad con opcion de añadir una nueva categoria.
* Actividad:Se añade el tema,el espacio, si involucra un juego y una opción de otro .
* Streamer: Contine descripción y avatar más la operación de añadir un nuevo streamer unido a stream,persona y red social.
* Stream:Contiene nombre e imagen y la operación de añadir Stream.
* Persona: Tiene los atributos nombre y nickname y el poder de añadir una nueva persona.
* Audiencia: De atributo si es seguidor o no.
* Red social:Los atributos son nombre(de la red social),username (del streamer) y link de su pagina y el poder añadir una nueva red social,

***

> # Relaciones
* Plataforma es agregación de Aplicación
* Plataforma y empresa son una asociacion
* Canal es composicion de Plataforma 
* Streamer es agregación de Canal y Stream
* Streamer es herencia de Persona
* Categoria es agregación de Canal
* Actividad es herencia de Categoria
* Persona es asociación de Stream
* Audiencia es herencia de Persona
* Red Social es agregación de Streamer
***