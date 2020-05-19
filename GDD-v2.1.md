# DoppleGanger
## Resumen
- **Género**: Action Rpg
- **Modos**: Un jugador
- **Plataformas**: PC - Teclado y ratón
- **Lenguaje de programación**: C++

Desarrollado por ***CPlusPlusTas***
## Descripción

*Action RPG* con vista isométrica de temática pirata consistente en visitar, superar y saquear equipamiento y tesoros de distintos niveles visitables por el jugador siguiendo la estructura fundamental del género establecido. En el proceso se encontrará una variedad de enemigos que deberán ser derrotados por el jugador para llegar al objetivo. Cada nivel jugable será una isla con una dificultad progresiva de manera que cada zona dentro de la misma será más difícil que la anterior. La dificultad de las islas también aumentará de manera progresiva.

El juego se centrará especialmente en la acción y en la destreza y habilidad del jugador para superar las adversidades, teniendo una historia ligera que servirá de contexto para dar lugar a la aventura. Se conservarán muchos aspectos típicos del género como el concepto del inventario limitado, los objetos utilizables y la personalización del equipamiento.

Desarrollado con C++ y bibliotecas del mismo como SDL. Narrativa original del equipo. Recursos propios o adquirido de lugares libres de derechos de copyright (artistas ajenos acreditados).

### 0.1.- Versiones del documento
- Versión 1.0 22/02/2020
- Versión 1.1 01/03/2020
- Versión 1.2 14/03/2020
- Versión 2.0 08/05/2020
- Versión 2.1 19/05/2020
## 1.- Menús e interfaz
### 1.1.- Menú de inicio
El menú de inicio del juego consiste en una pantalla donde se observarán los siguientes botones:

- **Nueva partida:** al pulsarlo dará comienzo el **StoryBoard**.
- **Cargar partida:** muestra la **pantalla de selección de partida** para cargar una partida creada. En caso de no existir partidas guardadas el botón estará deshabilitado.
- **Controles:** muestra la **pantalla de controles**.
- **Créditos:** muestra la **pantalla de créditos**.
- **Salir:** para salir del juego.
- **Música:** para activar o desactivar la música.(Está representado con una corchea).
- **Sonido:** para activar o descativar efectos de sonido. (Icono de altavoz).

![MainMenu](https://i.imgur.com/ryX6iKT.png)
#### <a name = "storyState"></a>1.1.1.- StoryBoard
Es la interfaz que sirve de transición entre el **Menú principal** y el juego. A través de diversas viñetas con imagénes y textos se cuenta la historia principal del juego. Se muestra un botón para saltar por completo la historia. Al acabar, comenzará el [**Tutorial**](#tuto).

![StoryImage](https://i.imgur.com/RUAVJp9.png)
#### 1.1.1.- Pantalla de selección de partida
En caso de existir al menos una partida guardada, se mostrará lo siguiente: 

     3 botones que contienen información de la partida guardada en caso de la hubiera. 
     Si no hay partida guardada, entonces el botón estará deshabilitado.
     Una vez se seleccione uno de los botones se cambiará la interfaz para mostrar el 
     contenido del juego.

Hay un botón para volver al menú principal además de un fondo (gráfico y musical) coherente a la temática del juego.

Este menú no tiene estética pixel-art.

![LoadState](https://i.imgur.com/cxPDRDR.png)
####  1.1.1.- Pantalla de controles
Muestra una imagen con los controles.
Hay un botón para volver al menú anterior (puede ser el menú principal o el menú de pausa) además de un fondo (gráfico y musical) coherente a la temática del juego.

![ControlState](https://i.imgur.com/zjnosks.png)
#### 1.1.2.- Pantalla de créditos
Muestra una lista de los nombres de los desarrolladores.

Hay un botón para volver al menú principal además de un fondo (gráfico y musical) coherente a la temática del juego.

Este menú no tiene estética pixel-art.

### <a name = "mapa"></a>1.2.- Interfaz de selección de nivel
Muestra una pantalla en la que se observa el [_Mapatata_](#map_tata), mapamundi accesible solo desde el [barco](#barco), concretamente al pulsar el timón. Muestra las islas disponibles y al hacer click izquierdo en una de ellas se reanudará partida en la isla pulsada y se quitará el mapa de la pantalla, permaneciendo en el barco.

Este menú no tiene estética pixel-art.

![SelectLevelState](https://i.imgur.com/o7IAuN4.png)
### 1.3.- Interfaz durante el *gameplay*
El HUD está compuesto por los siguientes elementos y será visible únicamente fuera del barco y en el [nivel tutorial](#tuto):

- **1:** muestra la cantidad de maná disponible. 
- **2:** indica la vida restante del jugador.
- **3:** indica la configuración de las habilidades activas y su atajo de teclado.
- **4:** indica la configuración de botones de los objetos y su atajo de teclado.
- **5:** muestra los puntos de hazaña totales.
- **6:** cuenta atrás de la poción utilizada.
- **7:** barra visible cuando se luche contra un [enemigo final](#finalBoss). Muestra la cantidad de vida restante del enemigo final contra el que se lucha.

El HUD tiene estética pixel-art.

![HUD](https://i.imgur.com/1xbNWFX.png)

### <a name = "pause_state"></a>1.4.- Menú de pausa
Muestra el menú de pausa donde se observan los siguientes botones:
- **Reanudar:** reanuda la partida actual
- **Menú principal:** se sale de la partida actual sin guardar y vuelve al menú inicial.
- **Controles:** muestra la pantalla de controles.
- **Música:** para activar o desactivar la música.(Está representado con una corchea).
- **Sonido:** para activar o descativar efectos de sonido. (Icono de altavoz).

Este menú no tiene estética pixel-art.

![Pausa](https://i.imgur.com/mryA9Ge.png)
### <a name = "puerta"></a>1.5.- Menú de guardado
Muestra una pantalla similar a la **pantalla de selección de partida** donde el jugador podrá guardar su progreso pulsando uno de los 3 botones habilitados para ello. Una vez se pulse, si existe partida guardada, se advertirá al jugador de va a sobreescribir una partida existente.

Hay un botón para volver al menú principal y otro para reanudar la partida además de un fondo (gráfico y musical) coherente a la temática del juego.

Este menú no tiene estética pixel-art.

![SaveState](https://i.imgur.com/I6zMOkr.png)
### <a name = "skill_menu"></a>1.6.- Menú de habilidades
Este menú está dividido en dos partes: 
- **Árbol:** situado en la parte izquierda, muestra las distintas ramas de habilidades mejorables. En caso de que el jugador posea los puntos de hazaña suficientes para usar en alguna habilidad y ésta no haya sido desbloqueada, el botón para su mejora estará habilitado y posteriormente podrá ser equipada en una de las teclas de habilidad disponibles.

- **Descripción:** situado en la parte derecha, muestra una descripción sobre la habilidad pulsada en la parte superior. Encima suya se muestra la cantidad de [puntos de hazaña](#puntos_h) totales y en la parte inferior se mostrará la configuración de controles de las habilidades (Q, W, E, R), que pueden ser modificados (todos menos la 'R') desde este menú.

Hay también un botón para ir al **Inventario** en la parte superior izquierda y un botón para salir del menú en la parte superior derecha en forma de cruz.

Este menú tiene estética pixel-art.

![SkillsMenu](https://i.imgur.com/Mw44FBH.png)

### 1.7.- Menú de Inventario
Este menú está dividido en dos partes:
- **Equipamiento:** ocupa la parte izquierda de la pantalla y muestra los objetos que se hayan equipado. Justo de bajo se puede observar información sobre el estado del jugador(vida, maná, velocidad de movimiento...).

- **Lista de objetos:** ocupa la parte derecha de la pantalla  mostrando los objetos no equipados en forma de lista distribuida en páginas que contienen 6 objetos cada una. Justo encima aparece un panel que muestra el oro actual del jugador.

- **Descripción:** es el panel que aparece en la parte inferior derecha de la pantalla y muestra información útil sobre el objeto, que describe brevemente el efecto que tendrá sobre el jugador y una pequeña historias sobre él. El botón verde que aparece a la derecha del panel sirve para equipar objetos de la lista, de manera que si hay un objeto ya equipado, se intercambiará, por lo que no se pueden desequipar objetos, solo intercambiar entre objetos de la lista. Y, por último, el botón azul a la derecha del panel sirve para destruir el objeto.

También hay un botón en la parte superior derecha para ir al **Menú de habilidades** y debajo un botón en forma de cruz para salir del menú.

![InventoryMenu](https://i.imgur.com/BuChSIp.png)

### 1.8.- Menú de Alijo
- **Alijo:** la lista de objetos del alijo se muestra en la parte izquierda, distribuida en páginas 8 objetos cada una. Justo encima se muestra el dinero almacenado en el alijo, junto a un botón con el símbolo del dólar para pasar el dinero al inventario.
- **Inventario:** la lista de objetos del inventario se muestra en la parte derecha, distribuida en páginas con 4 páginas cada una. justo encima se observa el oro del inventario, junto a un botón con el símbolo del dólar para pasar el dinero al alijo.
- **Descripción:** al darle click izquierdo sobre un objeto de cualquiera de las dos listas, se muestra información sobre él en este panel. A la derecha, se observan dos botones: el azul sirve para pasar un objeto del inventario al alijo o viceversa y el rojo para destruir el objeto.

En la esquina superior derecha del menú hay un botón con una cruz para salir del alijo.

![StashState](https://i.imgur.com/Yo9fVha.png)
### 1.9.- Menú de la tienda
- **Tienda:** en la parte izquierda se muestra una lista distribuida en páginas con 10 objetos cada una, donde aparecen los objetos que se pueden comprar.

- **Inventario:** en la parte derecha se muestra la lista de objetos del inventario, distribuida en páginas de 4 objetos cada una. Debajo aparece el oro actual y un botón para comprar o vender el objeto seleccionado.
- **Descripción:** muestra información sobre el objeto seleccionado.

En la parte superior derecha aparece un botón con una cruz para salir de la tienda.

![ShopState](https://i.imgur.com/88DnZ74.png)

### 1.10.- Pantalla de muerte
Cuando el jugador muera se cambiará la escena y se mostrará la interfaz de muerte, donde habrá dos botones:

- **Volver al barco:** el jugador vuelve al barco de la partida acutal, perdiendo el oro y los objetos no equipados del inventario.

- **Menú principal:** al darle click se le pregunta al jugador si estás seguro de su elección, pues si vuelve al menú principal perderá su progreso que no haya guardado, por lo que se habilitan dos botones **Sí**/**No** para que el jugador responda.

![GameOver1](https://i.imgur.com/UXJauai.png)
![GameOver2](https://i.imgur.com/dqlMban.png)

## 2.- Jugabilidad
La jugabilidad gira en torno a la superación de zonas plagadas de enemigos, haciendo uso de distintos tipos de habilidades y ataques para lograrlo. Según se avance en el juego se proveerá de nuevo y mejorado equipamiento al jugador para dar sensación de progreso y refrescar el _gameplay_ con estilos de juego distintos, también irán apareciendo nuevos y más fuertes enemigos conforme se avance en las islas.

### 2.1.- Mecánicas
- **Click izquierdo:** movimiento y ataque cuerpo a cuerpo (sobre un enemigo).
- **Click derecho del ratón:** ataque a distancia.
- **Teclas de habilidad:** utiliza una [habilidad](#skills). Se usarán 3 teclas por defecto (Q, W, E y R), no configurables, que se pueden asignar a distintas habilidades. Además existe una cuarta tecla que solo podrá asignar habilides de la rama del clon.
- **Tecla de grito:** ejecuta un efecto sonoro diciendo _YAAARR_.
- **Teclas de objeto:** utiliza un [objeto](#items). Se usarán 2 teclas por defecto (numpad 1 y 2), no configurables, que se pueden asignar a distintos objetos desde el menú de inventario.
- **Tecla de inventario:** abre el [inventario](#inventario).
- **Tecla del menú de habilidades::** habilita un [menú](#skill_) donde se pueden ver las habilidades equipadas, desbloqueadas y bloqueadas.
- **Tecla de pausa:** habilita el [menú de pausa](#pause_state).

#### <a name = "puntos_h"></a>2.1.1.- Puntos de hazaña
Son puntos que sirven para subir de nivel las [habilidades](#skills).
Se consiguen matando enemigos y completando [misiones secundarias](#quest_2).
Se usan desde el menú de habilidades.

#### <a name = "stats"></a>2.1.2.- Características y propiedades del personaje
    
Las características varían en función de los [objetos](#items) encontrados a lo largo del juego, partiendo de una base (sin objetos equipados). Algunas pueden aumentar con las ramas de habilidades.

- **Vida:** representa los puntos de vida del jugador. Se pierde vida cuando se reciben ataques de los enemigos y se recupera usando [pociones de vida](#poc_vida) o al entrar en el [barco](#barco). La vida máxima puede variar con [pechera](#pechera) y aumentar de forma permanente con la misión [**Gallega en problemas**](#quest_coc).

- **Maná:** representa la cantidad de maná del jugador. Se gasta al usar [habilidades](#skills) y se recupera en función del tiempo y con [pociones de maná](#poc_mana). Puede aumentar de forma permanente con la misión [**Papeles Siniestros**](#quest_morty).

- **Regeneración de maná:** es la cantidad de maná que recupera el jugador en función del tiempo. Se recupera un porcentaje cada segundo.

- **Defensa:** representa la reducción del daño del jugador. Puede variar con [armaduras](#armaduras) y [pociones de defensa](#poc_defensa).

- **Daño melee:** es el daño que inflige el jugador con los ataques básicos melee. Puede aumentar con [_Invencible_](#invencible) y variar con [armas cuerpo a cuerpo](#arma_melee) y [pociones de daño](#poc_dmg).

- **Daño distancia:** es el daño que inflige el jugador con los ataques básicos a distancia. Puede aumentar con [_Invencible_](#invencible) y variar con [armas a distancia](#arma_dist) y [pociones de daño](#poc_dmg).

- **Crítico:** probabilidad de infligir una cantidad mayor de daño al realizar ataques básicos (melee y a distancia). Puede aumentar con [_Invencible_](#invencible) y variar con [guantes](#guantes) y [pociones de crítico](#poc_critico).

- **Rango a melee:** distancia a la que puede atacar cuerpo a cuerpo.

- **Rango a distancia:** tiempo de vida de los proyectiles disparados. Varía en función del [arma a distancia](#arma_dist).

- **Velocidad de movimiento:** representa la velocidad a la que el jugador se podrá mover durante el juego. Puede variar con [calzado](#calzado) y con [pociones de velocidad](#poc_vel) y aumentar de forma permanente con la misión [**Arlong Park**](#quest_nami).

- **Velocidad melee:** es la velocidad de ataque cuerpo a cuerpo.

- **Cadencia:** es la velocidad de ataque a distancia. Puede aumentar con [_Pistolero raudo_](#pistolero) y variar con [armas a distancia](#arma_dist).

Mirar [Tabla de características](#tab_stats).
#### <a name = "skills"></a>2.1.3.- Habilidades

Se distinguen dos tipos de habilidades:

    Activa: Necesitan la intervención del jugador para su activación.
    Pasiva: Se ejecutan automáticamente al desbloquearse. 

Todas las habilidades activas gastan [maná](#stats).

|Rama|Mejora 1|Mejora 2|Mejora 3|
|-|-|-|-|
|Clon|Liberación I (pasiva)|Autodestrucción (activa)|Liberación II (pasiva)|
|Combate|Golpe fuerte (activa)|Invencible (pasiva)|Torbellino (activa)| 
|Precisión|Perforación (activa)|Pistolero raudo (pasiva)|Rebote (activa)|

Cada vez que el jugador mate a un enemigo conseguirá [puntos de hazaña](#puntos_h) que puede invertir en tres ramas, cuyo máximo de puntos es **300**:

- **Rama clon:** habilidad que se tiene desde el principio del juego. Al ejecutar esta habilidad se invoca a un fantasma inmóvil que atrae a los enemigos (como señuelo). Es la rama que se centra en la mejora del fantasma. 
    - **Liberación I:** ataca a distancia con los stats al 50% del jugador.
        - **Puntos de hazaña necesarios:** 100
    - **Autodestrucción:** inflige una cantidad concreta de daño a los enemigos dentro del área de efecto. Tras ello, el fantasma desaparece.
        - **Puntos de hazaña necesarios:** 200 
    - **Liberación II:** ataca a distancia con lo stats al 100% del jugador.
        - **Puntos de hazaña necesarios:** 300
- **Rama combate:** se centra en el combate cuerpo a cuerpo.
    - **Golpe fuerte:** carga daño al siguiente ataque básico.
        - **Puntos de hazaña necesarios:** 100
    - <a name = "invencible"></a>**Invencible:** aumenta el [daño](#stats) y el [crítico](#stats) del jugador de manera permanente.
        - **Puntos de hazaña necesarios:** 200
    - **Torbellino:** realiza un ataque circular infligiendo daño a los enemigos que se encuentren cerca.
        - **Puntos de hazaña necesarios:** 300

- **Rama precisión:** se centra en el combate a distancia.
    - **Perforación:** el siguiente disparo con el arma a distancia atraviesa unidades infligiendo daño a todos los enemigos que haya en el recorrido de la bala.
        - **Puntos de hazaña necesarios:** 100
    - <a name = "pistolero"></a>**Pistolero raudo:** aumenta la [cadencia](#stats) de disparo del jugador de manera permanente.
        - **Puntos de hazaña necesarios:** 200
    - **Rebote:** durante un tiempo los disparos rebotan un número limitado de veces entre los enemigos cercanos, si no hay se acaba el rebote del proyectil.
        - **Puntos de hazaña necesarios:** 300

### 2.2.- Dinámicas

#### 2.2.1.- Objetivo principal
El objetivo es encontrar el tesoro que se encuentra en la última isla, tras derrotar al jefe final que se encuentra en ella, para acceder a esta isla es necesario completar primero el mapa a través del recorrido de las islas anteriores.

#### 2.2.3. Ganar
El jugador ganará cuando cumpla el objetivo.

#### <a name = "perder"></a>2.2.2. Perder
Cuando los puntos de salud del jugador llegan a cero, se pierde todo el oro, lo que lleves en el inventario (a excepción de lo que lleves equipados) y vuelves al [barco](#barco) (atracado en la isla actual). El dinero que hubiese guardado en el barco se mantiene, así como los objetos del alijo.

#### 2.2.4.- Guardar y cargar
Para guardar partida es necesario estar en el barco, pulsando en la trampilla de la habitación, se guardará el estado actual del juego, eso incluye: la isla actual, el alijo, el inventario, habilidades equipadas, las teclas asignadas a las habilidades y objetos (atajos de teclado), misiones completadas, islas desbloqueadas y la rama de habilidades y puntos de hazaña no usados.

Se podrán crear 3 partidas distintas sobre el juego, en el menú de selección de partida se preguntará cual de las tres se quiere cargar y se jugará sobre ella.

#### <a name = "stash"></a>2.2.5.- Alijo
Está situado en el barco y sirve para guardar los objetos y el oro que no quiera llevar encima el jugador, de esta manera, si el jugador es derrotado no se pierde el oro ni objetos del alijo.

#### <a name = "inventario"></a>2.2.6.- Inventario
Lleva una lista de los objetos que haya conseguido el jugador y el equipamiento actual (pechera, calzado, guantes, arma cuerpo a cuerpo, arma a distancia, habilidades y objetos consumibles). Cada vez que el jugador adquiere un objeto se añade inmediatamente al invertario. El inventario se puede abrir en cualquier momento de la partida, así como hacer uso de sus objetos.

Se podrán mover objetos del inventario al alijo y viceversa cuando se esté en el barco.

#### <a name = "chest"></a>2.2.7.- Cofres
A lo largo del juego se podrán encontrar baúles que contengan [objetos](#items) útiles para el jugador, además de oro. Los baúles se generan en posiciones aleatorias de la zona cuando se haya acabado con todos los enemigos. Los objetos también serán aleatorios acordes al nivel de la [isla](#isla) y de la zona.

#### <a name = "map_tata"></a>2.2.8.- Mapatata
Mapamundi accesible solo desde el barco. En un principio estará incompleto y cada isla terminada desbloquea un cacho nuevo del mapa, siendo un total de 3 trozos. El último trozo del mapa muestra una isla desconocida en la que se encuentra el tesoro final.

#### <a name = "shop"></a>2.2.9.- Tienda
Es la zona del [barco](#items) en la que se pueden comprar diversos [objetos](#items) en función de la última isla desbloqueada, de manera que los objetos se actualicen cada vez que se desbloquee una nueva isla. Además, todos los objetos del juego se pueden vender a cambio de oro.

- **Oro:** el oro se consigue matando enemigos, mediante [cofres](#chest) y vendiendo objetos. Se usa para poder comprar [objetos](#items) en la tienda.

## 3.- Estética
En general el arte del juego será pixelart, a excepción de los siguientes elementos:

    Menú principal, menú de selección de nivel (Mapatata), pantalla de crédito, 
    Storyboard, personaje que habla, botones de las interfaces anteriormente nombradas.

Por otro lado, la música será animada y los efectos de sonido serán coherentes a la temática y a la ambientación del juego.

## 4.-Contenido
### 4.1.- Historia
Este es el comienzo de una legendaria pirata que dejó su huella el mundo tras años y años de saqueos, pillajes y violencia desmedida. Era una joven muchacha cuando encontró su primer tesoro, el comienzo de todo. Además de recibir un gran botín de armas y oro, encontró un mapa incompleto que le llevaría hasta su primera gran aventura, pero lo más importante que consiguió es un anillo misterioso. Sin saber para qué servía, lo probó pensando en él como no más que una baratija, sin embargo, empezó a oír voces en su cabeza, incomprensibles, y al cabo de unos segundos apareció una sombra, un figura, que copiaba su forma; un döppleganger. Asustada tras lo sucedido, se lo quitó del dedo, pero motivada por la misteriosa naturaleza del espectro decidió volver a ponérselo. Empezó a descubrir los poderes de su doble, y conforme lo hacía surgían en su mente pensamientos de grandeza y poder, tal vez no desencaminados. Así pues, gracias al oro del botín, decidió comprarse un barco para ir en busca del tesoro marcado en el mapa. Al vendedor del barco, un viejo erudito y curtido en mil batallas llamado Venancio, le llama la atención la joven pirata y la convence para que lo deje viajar con ella; al fin y al cabo podría resultar útil que un experto en barcos forme parte de la tripulación. Éste también sugiere la busca de algún que otro camarada con el objetivo de lograr sus fines.

Tras unos días encontró por las calles de la ciudad a una vendedora ambulante que llama su atención. Pese a no tener mucho éxito en sus ventas por la zona debido al "cuestionable" origen de su mercancía, parecía una persona capaz y ruda que podría servir en su aventura. Unas cervezas más tarde, y debido a que la mayor parte de su clientela son piratas y en alta mar puede que sus servicios fueran más agradecidos, acepta unirse a la tripulación, pero deja clara una cosa: a pesar de tener una capitana, ella también tendría que pagar por sus productos porque "los negocios son negocios".

Venancio y la mercader parecían ya suficientes personas para navegar un barco, y con el anillo la capitana estaba segura de que no había campo de batalla que no pudiera conquistar, así que decidió embarcarse en su aventura.

Tras unos días llegaron a la isla marcada en el trozo del mapa. Ni esta ni ninguna de las islas visibles del archipiélago aparecen en ningún mapa que nadie en el barco haya visto. Esto, junto a la peculiar geografía de esta isla, le permite especular sobre su historia. Venancio no conocía de primera mano la isla caribeña, pero había leído y oído sobre ella. Se lleva siglos hablando de la leyenda de un capitán infame conocido por su tremenda riqueza, saqueos, sádica violencia y brutales carnicerías y masacres llamado Cleón, quien mató a cada cartógrafo que conociera el archipiélago donde se encontrara su base y quemó cada mapa que lo tuviera dibujado. Para cuando el pirata murió ya nadie conocía la existencia de estas islas más allá de una leyenda que describe sus costas abruptas y plagadas de acantilados, justo como estas. Dejando a la limitada tripulación a cargo de proteger el barco, la capitana desembarca sola, valiente y poseedora de una nueva poderosa habilidad. Tras una serie de mortales desafíos, la pirata llega hasta el punto marcado solo para encontrar a una criatura enorme, un kraken temible, que se interponía entre ella y su camino. Tras un breve pero intenso combate, el kraken es derrotado y se descubre el tesoro. Ansiosa e impaciente abre el cofre del merecido botín, solo para encontrar otro trozo del mapa que aún sigue incompleto. Aunque decepcionada, con un nuevo objetivo renueva su moral y decide ir al siguiente punto marcado.

La segunda isla, pese a pertenecer al mismo archipiélago que la anterior, era distinta, más lúgubre y siniestra, estremecedora e intimidante. El camarada de la capitana le había hablado de la leyenda del capitán Cleón, pero desconocía el final de la historia. Siglos atrás, cuando la leyenda del infame pirata se estaba formando, existían ciertas personas con un profundo conocimiento sobre fuerzas que a día de hoy solo existen en canciones, cuentos y leyendas. Cleón y sus seguidores representaban tal amenaza y temor que se recurrió al contrato de un caza-recompensas con estos poderes para remediar la situación. El problema con estas habilidades es que eran peligrosas, tanto para el enemigo como para el portador y todo aquel en su influencia. Por este motivo se rechazaba y perseguía a sus usuarios, por lo que era una medida drástica que el estado contratara a uno. El caza-recompensas logró encontrar la ubicación de la isla, probablemente gracias a algún marinero que todavía conocía esa zona del mar, y a partir de aquí el final de la historia depende de quién la esté contando. El más frecuente es que el caza-recompensas, llamado Magordito, antes de ser desmembrado por Cleón y sus piratas, invocó todas su fuerzas con el fin de maldecir toda la isla como venganza, maldiciéndose a sí mismo en el proceso, para hacerles sufrir por toda la eternidad en una isla olvidada. 


El desarrollo de los eventos fue similar al de la isla anterior, pero esta vez con amenazas mayores, como lobos, esqueletos vivientes, bombas y explosiones. Tras luchas de vida o muerte la capitana llegó a lo más profundo de la isla, encontrando en el corazón de la misma al poderoso caza-recompensas que encantó las tierras y maldijo a sus habitantes antes de morir, condenándose a sí mismo en el proceso: Magordito.

Con gran temple, destreza en armas blancas y de fuego y un poder cada vez más controlado, logró vencer al caza-recompensas, llegando así al cofre del tesoro. En él encontró nada menos que otro fragmento del mapa, con la diferencia de que esta vez el mapa se completaba, guiando a la pirata a la última isla del archipiélago.

Esta isla era distinta a las demás. A diferencia de las anteriores, que a parte de ser mayores en tamaño y que mostraban formas de vida naturales o aborrecibles, esta parecía desolada y hueca. No tardó mucho la pirata en explorarla, encontrando en lo más profundo al enemigo más temible y peligroso de su aventura hasta el momento: el capitán Cleón, delante suya en carne y hueso, o lo que quedaba de él tras la maldición del caza-recompensas y tantos años de decadencia. Cleón parecía haber decidido pasar la eternidad en soledad, acompañado solo por su tesoro. Cleón se lanza a la batalla, no solo por defender su botín, sino también por el placer de escuchar una vez más la dulce agonía de sus enemigos. Una vez acabado el duelo, y el temible pirata derrotado, la capitana se alza vencedora reclamando así el infame botín de Cleón y forjando así su propia leyenda.

### <a name = "personajes"></a>4.2.- Personajes
- <a name = "player"></a>**Chrissy (jugador):** es el personaje principal de la historia. Una chica joven, fuerte y con hambre de comerse el mundo y conquistar y saquear todo lo que pueda. Quiere vivir grandes aventuras junto a su tripulación, su gente de confianza que la admiran por su valentía, ambición y poder.

#### 4.2.1.- NPC
Todos los _NPC_ tienen algo que decir, por lo que al colisionar con ellos se habilitarán bocadillos donde aparecerán frases únicas para cada uno. Algunos cuentan con misiones especiales que compensarán al jugador tras completarlas.

- <a name = "viejo"></a>**Venancio:** es el que te vendió el barco y te hizo buen precio si a cambio le dejabas ver mundo en él. Cada vez que descubres una isla te habla sobre la historia de la misma y sobre algún ítem raro en cada una de ellas. Aparece desde el inicio del juego y es el guía del [tutorial](#tuto).

- <a name = "lizardMan"></a>**Mercader:** En la ciudad el negocio no le fue bien dado el cuestionable origen de sus productos, así que pensó que piratas podrían apreciar más sus buenos precios. Se encarga de la [tienda](#shop). Aparece desde el inicio del juego. 

- <a name = "cocinero"></a>**La cocinera:** aparece en la primera isla al principio del nivel. Trabajaba de chef en un crucero de lujo hasta que la ascendieron a “cocinera prescindible ejecutiva” y la dejaron en la isla. Al completar [_Gallega en problemas_](#quest_coc) se une a la tripulación.

- **El loro:** Se encuentra en la zona 2 de la [isla caribeña](#caribe) y, automáticamente, tras entrar en este zona se empezará a salir en el barco. Es un loro y quiere un pirata que no dejará al jugador insatisfecho.

- <a name = "ghost"></a>**Morty, el fantasma:** Aparece en la [isla fantasmal](#fantasmal) Es un tío tan chill que casi no lo maldicen pero pensaron que maldecir a todos menos uno estaba feo. Murió siendo un pirata pero solo porque sus padres lo presionaron para serlo. Promete recompensas a cambio de hacerle un favor, completando [_Papeles siniestros_](#quest_morty), además de unirse a la tripulación.

- <a name = "nami"></a>**La cartógrafa:** Aparece en la isla fantasmal. Se encuentra antes de la zona del enemigo final, tumbada en el suelo, herida. Vino al archipiélago con la intención de encontrar la isla donde se encontraba la base del infame capitán pirata Cleón, para así dibujar un mapa con el que ganaría una pequeña fortuna. Fue dibujando cada isla en su libreta pero cuando llegó a ésta algo la atacó que la dejó hecha un cristo.

<!-- - **La pirata:** Da igual en qué isla aparezca, supongo que la cuarta. Era una pirata intrépida dispuesta a saquear la isla pero le metieron un flechazo en la rodilla y ahora necesita quedarse en un lugar seguro hasta que se recupere. Su misión va de mates a todos los arqueros para que pueda vengarse. -->

### 4.3.- Enemigos

<a name = "respawn"></a>
   **Reiniciable:** cuando un enemigo es derrotado puede volver a aparecer una vez se pase por el barco.

<a name = "enem-comun"></a> **Enemigo común:** se trata de un tipo de enemigo que puede aparecer en diversas zonas e islas. Reiniciable.

<a name = "enem_power"></a> **Enemigo poderoso:** se trata de un tipo de _Enemigo común_ con más poder y mayor tamaño. Aparece tras acabar con todos los enemigos de una zona. Reiniciable.

<a name = "finalBoss"></a> **Enemigo final:** se trata de un tipo de enemigo único que se encuentra sólo al final de cada isla. Derrotarlo desbloquea el acceso al siguiente nivel si lo hubiere. No reiniciable.

- <a name = "crab"></a>**Cangrejo:** animal caribeño salvaje y hostil que ataca cuerpo a cuerpo con sus pinzas para proteger su territorio. Se trata de un [enemigo común](#enem-comun) que se encuentra en la isla 1 y se convierte en [enemigo poderoso](#enem_power) de la zona 1 de la isla 1. Realiza movimientos en triángulo, de manera que si el jugador choca con él pierde vida.

- <a name = "monkey"></a>**MonkeyCocó:** peculiar primate que utiliza los cocos como arma lanzándolos, con gran potencia, deja chichones y alguna que otra hemorragia. Se trata de un [enemigo común](#enem-comun) que se encuentra en la isla 1 a partir de la zona 2 y se convierte en [enemigo poderoso](#enem_power) de la zona 2 de la isla 1.

- <a name = "pirate_enem"></a>**Pirata náufrago:** pirata de Cleón que sobrevivió y está por estas islas viviendo como puede; se hizo compañero de las demás criaturas a excepción del Kraken. Sin embargo, cuando detecta una amenaza no se lo piensa antes de atacar con su espada o disparar con su pistola. Se trata de un [enemigo común](#enem-comun) que aparece en la isla 1 a partir de la zona 2 y en la isla 2 a partir de la zona 3.

- <a name = "boss1"></a>**Kraken:** ser de grandes dimensiones que habita el puerto de la isla, lo que hace que sea imposible atracar allí. Es muy hostil y lo arrasa todo a su paso, ninguna criatura se atreve a estar cerca de su territorio. Si alguien se acerca demasiado, el kraken atacará cuerpo a cuerpo con sus tentáculos, pero si se está lo suficientemente lejos arrojará tinta ralentizando el movimiento e infligiendo daño al impactar. El puerto, además, está constituido por diversos huecos por los que se mueve la criatura. Se trata del [enemigo final](#finalBoss) de la isla 1.
Estos son los ataques y las habilidades del enemigo:
    - **Azote:** ataca cuerpo a cuerpo con los tentáculos.
    - **Barrido:** ataca cuerpo a cuerpo con los tentáculos infligiendo daño en un área determinada.
    - **Splash:** ataca a distancia lanzando un chorro de tinta, la cual disminuye la velocidad de movimiento durante un 
      tiempo y además inflige daño al jugador.
    - **Nado rápido:** el Kraken se desplaza a uno de los puntos restantes del puerto, de manera que si está lejos del 
      jugador, se desplazará al punto más cercano y si está cerca, se desplazará al punto más lejano, realizará _Splash_ y 
      se moverá nuevamente al punto más cercano.

- <a name = "wolves"></a>**Lobo leproso:** moribundo y hambriento se lanza al cuello de la presa para desgarrar la piel con sus afilados dientes. Se trata de un [enemigo común](#enem-comun) que aparece en la isla 2 y se convierte en [enemigo poderoso](#enem_power) de la zona 1 de la isla 2.

- <a name = "bones"></a>**Esqueleto:** son los restos de las personas que han muerto en la isla, que por alguna razón han vuelto a la vida, pero solo en forma de huesos. Utiliza una de sus costillas para atacar a distancia y con magia consigue que el proyectil vuelva hacia él infligiendo daño en la ida y en la vuelta (solo una vez por recorrido de ida o vuelta). Se trata de un [enemigo común](#enem-comun) que aparece en la isla 2 y se convierte en [enemigo poderoso](#enem_power) de la zona 2 de la isla 2.

 <!-- Lanza una de sus costillas en forma de boomerang, infligiendo daño en la ida y en la vuelta. Aparece en la zona 1 de la isla 2. Cheto de la zona 2. -->

- <a name = "pumpkin"></a>**Calabaza:** uno de los efectos de la magia es que pueden existir hechizos para que las bayas sean hostiles. La calabaza es un ser que ha sido afectado por uno de estos hechizos, por lo que atacará a distancia lanzando semillas de calabaza a los que entren en su radio de disparo, que aunque parezcan pequeñas pueden crear agujeros en las piedras y si te acercas demasiado correrá hacia el objetivo y explotará causando gran daño. Se trata de un [enemigo común](#enem-comun) que aparece a partir de la zona 2 de la isla 2 y se convierte en [enemigo poderoso](#enem_power) de la zona 3 de la isla 2.

- <a name = "boss2"></a>**Magordito:** el famoso caza-recompensas y mago que persiguió a Cleón hasta ser afectado por su propio hechizo, yace ahora en la _Isla fantasmal_, pues su alma se ha ligado a ésta para así atormentar a aquellos aventureros que osen poner un pie en este territorio. Vive en el punto más alto de la isla, donde se encuentra un enorme cráter alrededor del cual realiza sus rituales satánicos. Hay 5 altares colocados alrededor del foso formando un pentágono regular, centrados en pequeñas zonas circulares a los cuales se puede teletransportar. Además es un nigromante que puede revivir a aquellos humanos que hayan muerto cerca de los altares en forma de esqueletos. También es capaz de invocar rayos que infligen daño dentro de un área.  Se trata del [enemigo final](#finalBoss) de la isla 2. Estos son los ataques y las habilidades del enemigo:
    - **Viaje astral:** Magordito se teletransporta en el ritual más lejado al jugador. En el primer teletransporte invoca a 10 [esqueletos](#bones) para que ataquen al jugador en la zona teletransportada; tras esto, los esqueletos que hayan muerto dentro de una de las zonas circulares de los altares podrán ser revividos en el siguiente teletransporte de Magordito en la zona teletransportada.
    - **Kirin:** invocación de un meteorito de rayos que infligen daño al jugador si se encuentra dentro del área circundante.

- <a name = "boss3"></a>**Cleón:** infame pirata de las leyendas que, pese a todas las adversidades, ha conseguido vivir durante mucho mucho tiempo. Ahora es protector y dueño del archipiélago. Posee una gran destreza con las espadas. Ágil y rápido puede desplazarse en línea recta en un abrir y cerrar de ojos cortando todo a su paso, será mejor moverse. Ha aprendido algunos hechizos de invocación, pero solo de objetos, sin embargo, no necesita nada más, ya que tiene la capacidad de hacer aparecer barriles explosivos que estallan pasado un tiempo. Además, cuenta con una excelente defensa que impide que reciba daño alguna que otra vez. Se trata del [enemigo final](#finalBoss) de la isla 3. Estos son sus ataques y habilidades:
     - **Bloqueo:** de manera aleatoria, Cleon puede reducir el daño recibido a 0.
     - **Estocada:** golpea con la espada atacando directamente con su punta e infligiendo daño al impactar.
    - **Barrido:** golpea con la espada en un área delante de él en forma de abanico.
    - **Combo:** realiza _Estocada_ seguida de _Barrido_.
    - **Barril explosivo:** de forma aleatoria invoca un barril en su posición, el cual explotará al cabo de un tiempo infligiendo daño en área. También explotará si el jugador, el clon o las balas del jugador colisionan con él. Además, Cleon recibirá daño de la explosión del barril si se encuentra en su área de efecto.
    - **Carga de pirata:** se desplaza en línea recta hasta que se acabe el recorrido de la carga o se choque, infligiendo daño al jugador si le impacta. Tras el desplazamiento realizará _Estocada_ y al acabar, _Barrido_. Esta habilidad la realizará cuando el jugador se encuentre lejos del alcance del pirata. Además, soltará un barril al iniciar el ataque.

Mirar [Tabla de recompensas de enemigos](#reward_Enem) y [Tabla de características](#tab_stats) para ver más información sobre las estadísticas de los enemigos.
### <a name = "tab_stats"></a>4.4.- Tabla de características
Cada atributo de la tabla es una estadística básica que puede variar en función de [objetos](#item) en el caso del jugador.

- [**Vida**](#stats): se mide en puntos de vida.
- [**Maná**](#stats): se mide en puntos de maná.
- [**Regeneración de maná**](#stats): se mide en porcentaje de maná cada segundo.
- [**Defensa**](#stats): se mide en porcentaje (0-100%).
- [**Daño melee**](#stats): se mide en puntos de vida.
- [**Daño distancia**](#stats): se mide en puntos de vida.
- [**Crítico**](#stats): se mide en porcentaje (0-100%).
- [**Rango melee**](#stats): se mide en píxeles.
- [**Rango distancia**](#stats): se mide en milisegundos.
- [**Velocidad de movimiento**](#stats): se mide en píxel / segundo.
- [**Velocidad ataque melee**](#stats): se mide en ataque / segundo.
- [**Cadencia**](#stats): se mide en disparo / segundo.

**Nota:** en el caso del jugador (**Chrissy**) los stats serán los de el equipamiento básico con el que se empieza, de manera que podrá variar según se consigan objetos de equipamiento.
| Nombre| Vida| Maná| Regeneración de maná| Defensa(%)| Daño melee| Daño distancia| Crítico(%)| Rango melee| Rango distancia| Velocidad de movimiento| Velocidad ataque melee| Cadencia| 
|-|-|-|-|-|-|-|-|-|-|-|-|-|
|[Chrissy](#player)| 1500| 1000| 1| 5| 200| 150| 1| 50| 1000| 250| 1| 0.5| 
|[Cangrejo](#crab)| 750| 0| 0| 10| 150| 0| 5| 50| 0| 300| 0.75| 0|
|[MonkeyCocó](#monkey)| 500| 0| 0| 5| 0| 250| 5| 0| 1000| 0| 0| 0.75|
|[Pirata náufrago](#pirate_enem)| 1000| 0| 0| 15| 300| 350| 10| 50| 1500| 300| 1| 1|
|[Lobo leproso](#wolves)| 1500| 0| 0| 0|  450| 0| 10| 50| 0| 350| 1.5| 0| 
|[Esqueleto](#bones)| 1200| 0| 0| 5| 0| 500| 0| 0| 2100| 300| 0| 0.5| 
|[Calabaza](#pumpkin)| 1200| 0| 0| 0| 1000| 300| 0| 50| 1200| 400| 0| 0.75|
#### <a name = "tab_bosses"></a>4.4.1- Tabla de características de los Jefes Finales
##### <a name = "tab_kraken"></a>4.4.1.1-Kraken
##### <a name = "tab_magordito"></a>4.4.1.2-Magordito
##### <a name = "tab_cleon"></a>4.4.1.3-Cleon
##### <a name = "reward_Enem"></a>4.4.2.- Tabla de recompensas de enemigos
|Nombre | Oro| Puntos de hazaña(Poderoso)|
|-|-|-|
|[Cangrejo](#crab)| 100| 3(8)|
|[MonkeyCocó](#monkey)| 120| 4(10)|
|[Pirata náufrago](#pirate_enem)| 140| 5(x)|
|[Lobo leproso](#wolves)|160| 4(10)|
|[Esqueleto](#bones)|200| 4(10)|
|[Calabaza](#pumpkin)| 230| 5(12)|
|[Kraken](#boss1)| 300| 100(x)|
|[Magordito](#boss2)| 350| 100(x)|
|[Cleón](#boss3)| 400| 200(x)|

### 4.5.- Tutorial e instancias
Las instancias son los lugares accesibles por el jugador; habrá un total de 4 instancias: 3 islas y el barco. 
#### <a name = "tuto"></a>4.5.1.- Tutorial
El tutoral será accesible únicamente una vez al empezar **Nueva Partida** e iniciará una vez se haya acabado el [**Storyboard**](#storyState). 

Una vez haya comenzado, el jugador aparecerá en el barco y se podrán observar dos personajes: [Venancio](#viejo) y [Mercader](#lizardman).

- **Comienzo del tutorial:** Venancio aparecerá al lado de la rampa de salida del barco, de manera que el jugador tiene libertad para moverse por el barco, aunque no podrá interactuar con nada, excepto con Venancio. Al acercarse a éste, aparecerá un bocadillo en el que comenta algo respecto al movimiento del jugador y luego se le pregunta al jugador si quiere escuchar una historia. En caso de decir que sí, se procede a la siguiente etapa del tutorial, y en caso de decir que no, se dará por terminado el tutorial y se procederá al cambio de escena para que el jugador comience el juego.

- **Segunda etapa - Disparo:** Tras acceder a escuchar la historia de Venancio, se le explicará al jugador cómo funciona el disparo, de manera que aparecerá una botella en otro extremo del barco para que el jugador la destruya con una bala. Tras destruirla se desbloquea la habilidad **Golpe Fuerte**, dando lugar a la siguiente etapa.

- **Tercera etapa - Habilidades y Ataque melee:** Ahora el jugador deberá abrir el menú de habilidades para comprender su funcionamiento y cómo equipar la nueva habilidad. Tras esto, hay que salir del menú y se creará un saco, de manera que Venancio explica cóo usar la habilidad y el ataque a melee. Al destruir el saco se crea un cofre con una pistola y oro y comenzará la siguiente etapa.

- **Cuarta etapa - Inventario** Una vez se destruye el saco y se recoge el cofre, Venancio le dice al jugador que abra el **Inventario** explicando su funcionamiento, de manera que el jugador podrá equipar y desequipar el objeto conseguido anteriormente. Después, Venancio le comenta al jugador que puede guardar sus objetos y su oro en el **Alijo** así cómo comprar y vender acercándose al Mercader.

- **Fin de tutorial:** Falta definir cómo se haría el cambio de estado

#### <a name = "isla"></a>4.5.2- Islas
Las islas estarán divididas por zonas. Cada zona puede tener un [enemigo poderoso](#enem_power) y cada isla tiene un [enemigo final](#finalBoss) en la última zona.

Las zonas serán accesibles de forma lineal, es decir, no se puede acceder a la zona 2 sin haber pasado por la 1.

Las islas estarán diseñadas con diversas temáticas:

<a name = "caribe"></a>**Isla caribeña:** con ambientación caribeña y animales como enemigos a excepción de los piratas náufragos de Cleón. Con una paleta de colores vivos predominando el verde, amarillo y azul. 

<a name = "fantasmal"></a>**Isla fantasmal:** con ambientación fantasmal. Los enemigos son seres muertos. Con una paleta de colores oscuros y grises, predominando el morado y el negro.

**Isla volcánica:** ambientación volcánica con un único enemigo: el pirata Cleón. La paleta de colores será naranja y negro principalmente.

Tabla de aparición de los enemigos:

- **Isla caribeña:**    
    |Zona| Enemigos comunes| Enemigos poderosos| Enemigo final|
    |-|-|-|-|
    |1| [Cangrejo](#crab) + [MonkeyCocó](#monkey)| Cangrejo| x|
    |2| Cangrejo + MonkeyCocó + [Pirata Náufrago](#pirate_enem)| MonkeyCocó| x|
    |3| Cangrejo + MonkeyCocó + Pirata Náufrago| x| x|
    |4| x| x| [Kraken](#boss1)|

- **Isla fantasmal:**
    |Zona| Enemigos comunes| Enemigos poderosos| Enemigo final|
    |-|-|-|-|
    |1| [Lobo leproso](#wolves) + [Esqueleto](#bones)| Lobo leproso| x|
    |2| Lobo leproso + Esqueleto + [Calabaza](#pumpkin)| Esqueleto| x|
    |3| Lobo leproso + Esqueleto + Calabaza + [Pirata Náufrago](#pirate_enem)| Calabaza| x|
    |4| Esqueleto| x| [Magordito](#boss2)

- **Isla volcánica:** 
    - Zona única en la que tendrá lugar el enfrentamiento con [Cleon](#boss3)

#### <a name = "barco"></a>4.5.3.- Barco
Es la instancia de reinicio donde el jugador revive cuando [pierde](#perder) y en la que el jugador podrá hacer uso del [alijo](#stash), acceder al [mapa](#mapa) mediante la interacción con el timón y guardar partida interactuando con la trampilla de la habitación. Además se podrán encontrar diversos [personajes](#personajes) en el barco (algunos desbloqueados con misiones secundarias), así como la [tienda](#shop). Cada vez que el jugador entre en el barco se restablecerá toda la [vida](#stats) y se restablecerán los enemigos [reiniciables](#respawn) y los cofres de la isla.

![ShipState](https://i.imgur.com/c3V8dul.png)

### <a name = "items"></a>4.6.- Objetos
Son elementos del juego que otorgan beneficios al jugador. Todos los objetos se pueden vender o comprar a través de la [tienda](#shop).

Existen 3 tipos de objetos: [armaduras](#armaduras), [armas](#armas) y [pociones](#pociones). Dentro de cada tipo existen varios objetos que otorgan cualidades distintas.

A continuación se muestra una tabla de los objetos con la siguiente información:
- **Consumible**: indica que una vez se usa, se destruye
- **Cómo conseguir:** define la forma en la que se consigue el objeto. Puede ser a través de la [tienda](#shop) o de [cofres](#chest).
- **Stats:** el tipo de [característica](#stats) que se ve afectada por el objeto.

|Nombres|Consumible|Cómo conseguir|Stats|
|-|-|-|-|
|[Pechera](#pechera)| No| Cofres, Tienda y misiones| defensa, vida|
|[Calzado](#calzado)| No| Cofres y Tienda| defensa, velocidad de movimiento|
|[Guantes](#guantes)| No| Cofres y Tienda| defensa, critico|
|[Espada](#espada)| No| Cofres y Tienda| Daño físico, crítico|
|[Sable](#sable)| No| Cofres y Tienda| Daño físico, crítico|
|[Pistola](#pistola)| No| Cofres y Tienda|Daño físico|
|[Trabuco](#trabuco)| No| Cofres, Tienda y misiones|Daño físico|
|[Pociones de vida](#poc_vida)| Sí| Cofres, Tienda y misiones| vida|
|[Pociones de maná](#poc_mana)| Sí| Cofres y Tienda| maná|
|[Pociones de velocidad](#poc_vel)| Sí| Cofres y Tienda| velocidad de movimiento|
|[Pociones de daño](#poc_dmg)| Sí|Cofres y Tienda| daño físico|
|[Pociones de defensa](#poc_defensa)| Sí| Cofres y Tienda | defensa, resitencia mágica|
|[Pociones de crítico](#poc_critico)| Sí| Cofres y Tienda | crítico|

#### <a name = "armaduras"></a>4.6.1.- Armaduras
Es el tipo de objeto que aumenta [defensa](#stats).
- <a name = "pechera"></a>**Pechera:** equipamiento de armadura que aumenta la [vida](#stats).

- <a name = "guantes"></a>**Guantes:** equipamiento de armadura que aumenta el [crítico](#stats).

- <a name = "calzado"></a>**Calzado:** equipamiento de armadura que aumenta la [velocidad de movimiento](#stats).

Ver [Tabla de objetos](#items) para más información.
#### <a name = "armas"></a>4.6.2.- Armas
Es el tipo de objeto que aumenta el [daño](#stats) (distancia o melee).
- <a name = "arma_melee"></a>**Cuerpo a cuerpo:** permiten al jugador atacar con un alcance corto. Aumentan el [crítico](#stats).

    - <a name = "espada"></a>**Espada:** su robustez compensa su falta de agilidad con un daño considerable produciendo más daño que crítico.

    - <a name = "sable"></a>**Sable:** su ligereza permite al usuario asestar golpes con mayor precisión, potenciando la probabilidad de crítico, compensando así su fragilidad y su carencia de daño.

- <a name = "arma_dist"></a>**A distancia:** permiten al jugador atacar con un alcance largo.

    - <a name = "pistola"></a>**Pistola:** las balas consiguen llegar más lejos gracias a su potencia de disparo y a la fluidez de los poyectiles, los cuales recorren una trayectoria lineal.

    - <a name = "trabuco"></a>**Trabuco:** es un arma tan potente que los proyectiles explotan al disparar, generando un arco de perdigones que recorren pocas distancias, pero infligiendo daños elevados a distancias cortas.

Ver [Tabla de objetos](#items) para más información

#### <a name = "pociones"></a>4.6.3.- Pociones
Todas las pociones aplican efectos temporales.
- <a name = "poc_vida"></a>**Poción de vida:** medicina de hierbas divinas que curan las heridas regenerando una cantidad de la [vida](#stats).

- <a name = "poc_mana"></a>**Poción de maná:** agua de mar tratada con magia que regenera una cantidad del [maná](#stats).

- <a name = "poc_vel"></a>**Poción de velocidad:** ron mezclado con aceite de trucha que producen hiperactividad, aumentando la [velocidad de movimiento](#stats).

- <a name = "poc_dmg"></a>**Poción de daño:** fluidos de demonio que fortalece la musculatura haciendo que el que la bebe inflija más [daño](#stats) con sus golpes.

- <a name = "poc_defensa"></a>**Poción de defensa:** sangre de gorila tratado con alquimia avanzada que aumenta la resistencia otorgando una [defensa](#stats) mayor.

- <a name = "poc_critico"></a>**Poción de crítico:** sangre de águila virgen que aumenta la precisión otorgando mayor probabilidad de [crítico](#stats). 

Ver [Tabla de objetos](#items) para más información.

### 4.7.- Misiones
Todas las misiones se completan cuando se hable con el npc en el barco.

- <a name = "quest_coc"></a>**Gallega en problemas:** es la misión que desbloquea a la [cocinera](#cocinero). La cocinera le pedirá al jugador que consiga los ingredientes para hacerle un cocidito gallego. Tras esto, la cocinera se unirá a la tripulación y posteriormente aparecerá en el barco.
    - Recompensas

        |Tipo| Cantidad|
        |-|-|
        |Puntos de hazaña| 50|
        |Oro| 100|
        |Aumento de [vida](#stats)| 200|
        |Poción de vida| 4 pociones|

- <a name = "quest_morty"></a>**Papeles siniestros:** es la misión relacionada con [Morty, el fantasma](#ghost). El expirata Morty tiene miedo de las demás criaturas de la isla, a pesar de ser un fantasma, por lo que le pide al jugador que despeje la zona 2 de la [isla fantasmal](#fantasmal) llena de enemigos para poder atravesarla y así conseguir su tan ansiado papel de liar, no aguanta el mono.
   
    - Recompensas

        |Tipo| Cantidad|
        |-|-|
        |Puntos de hazaña| 50|
        |Oro| 200|
        |Aumento de [maná](#stats)| 500|
        |Pechera| 1|

- <a name = quest_nami></a>**Arlong Park:** es la misión relacionada con la [cartógrafa](#nami). Una joven y bella muchacha que se perdió andando por una isla llena de lobos y fantasmas ahora se encuentra herida y desamparada. No obstante, se las arregló para ocultarse de los peligros esperando a alguien que la rescate. Para completar la misión, hay que matar una cantidad considerable de lobos para así asegurar un camino para la muchacha.

    - Recompensas

        |Tipo| Cantidad|
        |-|-|
        |Puntos de hazaña| 50|
        |Oro| 300|
        |Aumento de [velocidad de movimiento](#stats)| 50|
        |Trabuco| 1|

 <!--  Todas te dan puntos de hazaña y oro
- Cocinera te sube vida máxima. Te da pociones de vida (matar cangrejos) Isla Caribeña
- Morty te sube e maná máximo.  Te da una pechera (matar esqueletos) Isla fantasmal
- Cartógrafa te sube velocidad de movimiento. Te da trabuco (matar piratas) Isla fantasmal
- Loro sin misión. Aparece después de la isla 1. Al entrar en la zona 2 aparece volando y después cuando se vuelva al barco, se desbloquea -->

## 5.Referencias

    Diablo Saga
    Children of Morta
    League of legends
    Path of Exile
    The Witcher 3
## 6.Recursos de terceros
[Generador de _spritesheets_](https://codeshack.io/images-sprite-sheet-generator/)

[FreeSound.org](https://freesound.org/)

[Librería SDL](https://www.libsdl.org/)

[Librería SDL2_gfx_](https://www.ferzkopp.net/wordpress/2016/01/02/sdl_gfx-sdl2_gfx/)

[Librería de colisiones](https://arjierdagames.com/blog/cplusplus/c-libreria-basica-de-deteccion-de-colision-en-2d/)

[Librería de JSON](https://github.com/amir-s/jute)

[Librería de Tiles](https://github.com/fallahn/tmxlite)

[Generador de Tiles](https://www.mapeditor.org/)

[Librería para Pathfinding](https://github.com/daancode/a-star)

Editor de vídeo - OpenShot

Editor de imágenes - PSC6