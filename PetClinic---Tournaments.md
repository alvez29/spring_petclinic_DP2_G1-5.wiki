## Descripción del problema
	
El problema a desarrollar se llevará a cabo en el contexto donde el sistema actual “PetClinic” se modificará para que solo recoja datos de perros. Además, se añadirán las funcionalidades de registrar tres tipos diferentes de competiciones o torneos: Carreras, Belleza y Habilidad donde los perros podrán apuntarse. Una vez se hayan llevado a cabo las competiciones se podrán registrar los resultados de éstas. También se pueden registrar “sponsors” para las competiciones y jueces.


## Entidades involucradas
Descripción de las entidades:

**Torneo:** Engloba todo tipos de torneos, que pueden ser de tres categorías: circuito de obstáculos, competición de belleza, y carrera. Un torneo se celebra cada cierto tiempo. Cada torneo tiene asociado un estado, una fecha, un dinero asignado a premios, un aforo, unos participantes, unos sponsors y unos jueces.

**Clínica:** Se encarga de hacer la revisión médica a los perros antes de las competiciones, esto sirve para saber si son aptos para competir.

**Veterinarios:** Cada clínica tiene asociado unos veterinarios que trabajan para ella. Estos son los encargados de evaluar a cada perro competidor.

**Especificaciones de veterinarios:** Cada veterinario tiene sus especialidades. Cada uno se encargará de valorar a los perros.

**Perro:** Competirá en los torneos y será evaluado en la clínica. Tiene asociado un dueño y una raza. Sustituye a Pet en PetClinic original.

**Raza:** Raza del perro, esta puede tener distintos valores, siendo desconocido uno de ellos. Sustituye a PetType en PetClinic original.

**Dueño:** Titular del perro, este se encargará de apuntar al perro en la categoría de competición que desee.
Sponsor: Marcas que patrocinan el evento. Gracias a ellos se puede celebrar las competiciones. Aportan dinero.

**Jueces:** Cada torneo tiene unos jueces que valoran las diferentes categorías de eventos. En los de obstáculos valoran el recorrido del perro, en los de bellezas la postura, la forma, el color y demás variables y en la de carrera, que no se cometa ninguna falta.

**Resultados:** Cada categoría de torneo debe de tener un resultado. En base a este resultado se reparten los premios.
Premios: Según la posición del perro en el ranking, el dueño se llevará un premio. Estos pueden ser descuentos o visitas gratis a las clínicas veterinarias.
 
 

## Historias de usuario y escenarios


_Los escenarios aparecen en el orden: primero el positivo y abajo el negativo en cada historia de usuario_

1. Como administrador,
Que se encarga de la organización de eventos,
Quiero registrar eventos de competición de tres tipos diferentes
Para poder distinguir entre concursos de habilidad, belleza y carreras.
Escenarios:_**(TournamentRegister)**_
+ El administrador registra un torneo de tipo carrera para poder especificar
- El administrador no podrá registrar un torneo hasta que no sepa de tipo será.
 
2. Como administrador,
Que regula las competiciones,
Quiero que el sistema permita restringir la participación de ciertas razas caninas
Para poder organizar competiciones equilibradas o específicamente centradas en razas.
Escenarios: _**(PetTypeTournament)**_
+  El veterinario da el visto bueno y apunta a un galgo a la carrera de la próxima semana
-  El veterinario da el visto bueno al estado de un beagle pero no puede estar apuntado a una carrera de galgos.

3. Como administrador
Que regula las competiciones,
Quiero que el sistema no me permita introducir dos resultados para un perro en un mismo torneo
Escenarios:_**(DuplicatedREsultForADogInTournamnet)**_
+ Añadir el resultado de Basil en el concurso de bella Beauty ConTEST con las puntuaciones: 7,7,7,7
- Forzamos en la barra de navegación a intentar añadir de nuevo el mismo resultado a Basil, pero el sistema no lo permite.


4. Como administrador,
Que gestiona el sistema,
Quiero guardar a todos los participantes, estado, sponsors, jueces, localizacion (canodromo, lugar o circuito), dinero asignado a premios y la cantidad máxima de asistentes para tener un control exhaustivo de los torneos realizados
Escenarios:_**(MinimunDataForATournamentPositive)**_
+ El torneo se podrá crear en estado DRAFT con los datos mínimos necesario, por ejemplo: una carrera con 2 participantes, 1 sponsor, 1 juez, una localizacion, con un dinero asignado a premios y una cantidad máxima de asistentes. 
- No puedo crear un torneo en DRAFT sin el dinero asignado a premios. 


5. Como administrador,
Que controla los ingresos,
Quiero que solo se puede celebrar un torneo si el dinero proporcionado por los sponsors es 7.000€
Para poder celebrar el evento con total liquidez.
Escenarios:_**(PendingSponsorAmount)**_
+ Se puede poner en estado PENDIENTE la carrera Second Race porque el la cantidad recaudada es de 10.000€.
- No se puede poner en estado PENDIENTE la carrera Second Race porque la cantidad recaudada es de 5.000€.

6. Como administrador ,
Que se encarga de organizar los torneos,
Quiero que los torneos se tengan los estados: BORRADOR, PENDIENTE y FINALIZADO dependiendo de si se cumplen los requisitos necesarios para que pueda celebrarse.
Para tener un resumen del estado del torneo sin tener que consultar todas las condiciones.
Escenarios:_**(TournamentStatus)**_
+ Se puede cambiar el estado de BORRADOR a PENDIENTE a un torneo que cumple todas las condiciones.
- Aparece como BORRADOR un torneo que no disponga de jueces.


7. Como administrador,
Como organizador de eventos,
Quiero que el sistema no pueda registrar dos torneos el mismo día
Para no perder potenciales espectadores y participantes de  torneos  al tener que elegir.
Escenarios: _**(ReservedDate)**_
+  El administrador guarda correctamente una carrera de galgos.
-  El administrador intenta registrar un concurso de belleza el mismo día que la carrera de galgos pero el sistema no lo permite


8. Como administrador,
Como encargado del sistema,
Quiero tener la posibilidad de asignar perros a un torneo 
Para controlar la participación en el torneo.
Escenarios:_**(AddDogTournament)**_
+ Un perro es incluido en el torneo por el administrador
- El administrador intenta añadir un perro al evento pero no ha pasado la revisión obligatoria.

9. Como administrador,
Que regula los ingresos, y premios,
Quiero que los premios se calculen automáticamente con el presupuesto asignado a premios (50% para el primer puesto, 35% para el segundo y 15% para el tercero) para que la asignación, división y adjudicación de los premios sea equitativa e idéntica en todos las competiciones.
Escenarios:_**(RewardPercentage)**_
+ Los premios son consecuentes a la cantidad de dinero destinado a ello y a los porcentajes definidos
- Las asignaciones no se corresponden con los porcentajes acordados.

10. Como administrador,
Que gestiona el sistema,
Quiero almacenar de los sponsors un nombre, la cantidad de dinero que aporta a un evento y una url para tener un registro de ellos.
Escenarios:_**(AddSponsor)**_
+ El administrador puede almacenar sponsors con presupuestos standar
- No se puede asignar un nuevo sponsor porque ya hay uno en el mismo torneo con ese nombre


11. Como veterinario
Que registra las visitas,
Quiero poder comprobar si la clínica en la que se realiza un control está certificada
Para cumplir la normativa del torneo.
Escenarios:_**(PassedVisit)**_
+ Una visita con atributo "Competition Check" PASSED o NOT PASSED es registrada en una clínica Canin Vet, que está certificada.
- Una visita con atributo "Competition Check" PASSED o NOT PASSED es registrada en una clínica Invent Vet, que no está registrada


12. Como administrador,
Que organizará los resultados,
Quiero obtener los resultados de las competiciones ya realizadas,
Para poder consultar los resultados.
Escenarios:_**(ShowResults)**_
+ Hay resultados, y el sistema los devuelve. 
- Se intenta obtener resultados de una competición no celebrada, y no se devuelve un resultado.

13. Como administrador,
Que gestionará los premios,
Quiero poder visualizar los resultados de una  carrera, con el nombre del perro, tiempo y su respectiva posición.
Para poder asignar los premios a los perros  ganadores.
Escenarios:_**(ShowResultRace)**_
+ La carrera se ha disputado y los datos están disponibles.
- La carrera se ha disputado pero los datos aún no están disponibles.

14. Como administrador,
Quiero poder visualizar los resultados de una carrera de habilidad, con el nombre del perro, tiempo con penalizaciones y su respectiva posición
Para poder asignar los premios a los perros ganadores.
Escenarios: _**(ShowResultHability)**_
+ El perro ganador, sale como ganador en los resultados y se lleva el premio
- El cuarto clasificado sale como ganador en los resultados y se lleva un premio que no le corresponde.

15. Como administrador
Quiero que la revisión obligatoria del perro a participar en la competición se haga con un máximo de un mes de antelación. 
Para asegurar que el perro a competir está en condiciones óptimas
Escenarios: _**(petWithVisitPeriod)**_
+ Un perro de una competición tiene registrada una visita a una clínica dentro del periodo de un mes.
- Un perro de una competición no tiene registrado ninguna visita entre el día de realización de la competición y un mes atrás.

16. Como administrador,
Quiero ver las puntuaciones que los jueces dieron en los diferentes apartados en los concursos de belleza.
Para poder dar un resultado general.
Escenarios: _**(ShowResultBeauty)**_
+ Se obtienen los resultados, se suman y esta todo correcto.
- Se obtienen los resultados y la suma de las puntuaciones son incorrectas con el total.

17. Como administrador,
Que se encarga de la creación de los torneos
Quiero que se muestre en un mapa el lugar donde se realizará dicho torneo,
Para que quede claro de forma visual el recinto donde se realizará.
Escenarios: _**(APIFindPlace)**_
+ La API encuentra el lugar al que hacemos referencia y lo muestra en el mapa.
- La aPI no escuentra el lugar y mostrará un error en pantalla.


18. Como veterinario,
Quiero que cuando registre la visita de un perro automáticamente me muestre si la visita será gratuita o no
Para no tener que estar comprobando la lista de perros ganadores de las últimas competiciones y poder conceder el descuento rápidamente.
Escenarios:
+  El veterinario registra la visita de un perro ganador y el sistema le informa que la visita es gratuita
-  El veterinario registra la visita de un perro no ganador y el sistema lo muestra en un mensaje
	
19. Como administrador	
Quiero poder eliminar perros de forma automática de la lista de premiados si el resultado de la competición por la que accede a ella ha sido eliminado.
Para que haya siempre coherencia en la lista de premiados
Escenarios:
+  Un perro desaparece de la lista de premiados al eliminar los resultados de una competición en la que ha ganado.
-  Un perro no desaparece de la lista aunque haya sido ganador de una competición cuyos datos son borrados porque ganó en otra.


20. Como administrador 
Quiero que los tres primeros clasificados de la lista de resultados reciban sus premios correspondientes.
Para poder llevar un control sobre los premios.
Escenarios:
+ El primer clasificado de la carrera First Race tiene las visitas gratis
- El cuarto clasificado no recibe premio

