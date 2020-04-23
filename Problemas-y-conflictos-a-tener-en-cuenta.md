Esta pagina servirá para registrar problemas que nos encontramos en la realización de las historias de usuario.

* **Problema con la validación de Tournament de la edición**: No eramos capaces de conseguir una validación que incluyera una petición en la base de datos para comprobar las fechas dentro de la clase Validator. Optamos por realizar una excepción en vez de controlar esa validación en Validator.

* **Problema con la API de Google Maps**: En un principio implementamos la API de Google Maps para mostrar el mapa en la aplicación. Nos dimos cuenta que Google Maps nos hacía cargos en nuestra cuenta por hacer peticiones a la API. Debido a este "problema" optamos por utilizar la API LocationIQ.

* **Problema con los tests de servicios**: Nos topamos con errores de persistencia de la base de datos y las relaciones de entidades a la hora de hacer pruebas de servicios de los tres tipos de Torneos.

* **Errores detectados gracias a las pruebas**: Falta de validación de la clase Judge y ResultTime

* **Algunos escenarios negativos no pueden ser representados en pruebas de interfaz**: Esto ocurre las historias de usuario 1 y 9. En la historia 1 no tiene sentido un caso negativo, ya que con la implementación con botones solo puedes crear un torneo si clicas en una de sus tres opciones, no dando posibilidad a crear un torneo de otra modalidad. En la 9 tampoco tiene sentido una prueba de interfaz negativa, ya que los cálculos se almacenan como propiedades derivadas que se calculan automáticamente.
