Title: ¿Es la ASI el demonio de Laplace?
Date: 2026-12-13 17:00
Category: Artificial Intelligence
Tags: Philosophy, Artificial Intelligence
Slug: is-asi-laplaces-demon
Lang: es
Authors: Hernan J. Larrea
Summary: La inteligencia no es omnisciencia. Un experimento mental con el demonio de Laplace, el Juego de la Vida de Conway y el basilisco de Roko sobre lo que una superinteligencia podría saber del pasado.

*¿Qué sabría realmente del pasado una superinteligencia, aun si pudiera calcularlo todo?*

Cuando se habla de superinteligencia artificial (ASI, por sus siglas en inglés), suele aparecer una imagen conocida: una mente tan capaz que nada se le escapa. Predeciría mercados, curaría enfermedades, se anticiparía a nuestras decisiones. Tarde o temprano alguien lleva la imagen un paso más allá y supone que esa mente también podría mirar hacia atrás y reconstruir con fidelidad perfecta todo lo que pasó. Incluidos nosotros.

Esa imagen tiene un nombre más viejo: el demonio de Laplace. Me parece que vale la pena preguntarse si una ASI encaja realmente en él. Mi respuesta corta es que no se sigue. Inteligencia y omnisciencia son cosas distintas, y la distancia entre una y otra no se cierra solo con más poder de cómputo.

## El demonio y la inteligencia

En su *Ensayo filosófico sobre las probabilidades* (1814), Pierre-Simon Laplace imaginó un intelecto que, en un instante dado, conociera todas las fuerzas que animan la naturaleza y la situación de cada uno de los seres que la componen. Si además fuera lo bastante vasto como para someter esos datos al análisis, nada le resultaría incierto: el futuro, igual que el pasado, estaría presente ante sus ojos. Laplace no lo llamó demonio. El apodo llegó después.

Conviene mirar qué le concede Laplace a ese intelecto. No le da únicamente una capacidad de cálculo enorme. Le entrega, como punto de partida, un conocimiento completo y exacto del estado del universo. Primero están los datos. El cálculo viene después.

Esa es la distinción que quiero sostener a lo largo del texto. La omnisciencia es un estado: tener ya todo el conocimiento que hay. La inteligencia es una capacidad, o un proceso: la aptitud para adquirir conocimiento, inferir, modelar, buscar evidencia y corregirse. Una inteligencia puede ser extraordinaria y seguir dependiendo de lo que le llega. Un ser omnisciente no depende de nada, porque no le queda nada por averiguar.

Cuando decimos que una ASI "lo sabría todo", solemos deslizarnos de lo segundo a lo primero sin notarlo. Imaginamos que, a partir de cierto nivel de capacidad, el proceso se transforma en estado. Ese salto es el que quiero revisar.

## Dos supuestos de trabajo

Para que la pregunta tenga interés, voy a concederle al demonio todo lo que pueda. Voy a suponer un materialismo reduccionista: todo lo que existe, mentes incluidas, es físico y en principio puede describirse a partir de sus partes. Y voy a suponer determinismo: cada estado del mundo se sigue del anterior según reglas fijas.

Uso ambos supuestos como hipótesis metodológicas, no como una descripción demostrada del universo. Son el terreno más favorable para el demonio. Si ni siquiera ahí la omnisciencia se desprende de la inteligencia, el argumento sale reforzado. Si el universo resultara no ser determinista, el demonio tendría un problema más, pero no es el que me interesa acá.

Dentro del segundo supuesto se esconde una intuición muy común: que el determinismo, por sí solo, garantiza poder volver atrás. Si cada estado fija el siguiente, parecería que el presente contiene todo el pasado, como una película que se puede rebobinar. Esa intuición mezcla dos propiedades que conviene separar.

## Rebobinar la película

Un sistema es determinista cuando cada estado tiene exactamente un sucesor. Un sistema reversible agrega una segunda condición: cada estado tiene también exactamente un predecesor. En un sistema así, conocer el presente con exactitud alcanza para calcular el pasado. Basta con aplicar las reglas hacia atrás.

![Una cadena de estados en la que cada uno tiene exactamente una flecha hacia adelante y una hacia atrás]({static}/images/is-asi-laplaces-demon-reversible.svg)

*Figura 1. Evolución determinista reversible: cada estado tiene un único predecesor y un único sucesor, así que la cadena puede recorrerse en ambos sentidos.*

La mecánica clásica, en su versión idealizada, funciona de este modo: las ecuaciones de movimiento pueden correrse hacia atrás. La mecánica cuántica también tiene un componente reversible importante. La evolución unitaria que describe la ecuación de Schrödinger conserva la información, en el sentido de que dos estados distintos nunca terminan convertidos en el mismo. Lo que ocurre durante la medición es otra historia, y su interpretación sigue en discusión entre físicos. Tampoco está resuelto qué pasa con la información que cae en un agujero negro. No voy a zanjar nada de eso acá, y el argumento no lo necesita.

Lo que sí quiero señalar es que, incluso en un sistema perfectamente reversible, el camino del demonio no es gratis. Para calcular el pasado con exactitud hace falta el presente con exactitud. En sistemas con dependencia sensible de las condiciones iniciales, los errores pequeños en el presente crecen a medida que uno se aleja de él, tanto hacia atrás como hacia adelante. La reversibilidad garantiza que la información esté. No garantiza que alguien pueda leerla. Esa diferencia, entre la información que existe y la que está disponible, va a reaparecer más adelante.

## Un mundo determinista que olvida

Para ver qué pasa cuando falta la reversibilidad hay un laboratorio muy práctico: el Juego de la Vida, el autómata celular que John Horton Conway ideó en 1970. Es una grilla infinita de celdas, cada una viva o muerta. En cada paso, una celda viva con dos o tres vecinas vivas sobrevive, una celda muerta con exactamente tres vecinas vivas nace, y todas las demás mueren o siguen muertas. Nada más.

El Juego de la Vida es completamente determinista: dada una configuración, la siguiente queda fijada sin ambigüedad. Pero no es reversible, porque muchas configuraciones distintas pueden desembocar en la misma. El ejemplo más simple es una celda viva aislada, que muere en el paso siguiente por no tener vecinas. Entonces un tablero vacío puede venir de un tablero vacío, de uno con una celda suelta, con dos celdas lejanas, con mil. Desde un presente vacío no hay forma de saber cuál de esos pasados ocurrió. Las reglas no dejan la respuesta en suspenso. La borran.

Hay algo todavía más fuerte. En el Juego de la Vida existen configuraciones que no tienen ningún predecesor: ningún estado anterior las produce, así que solo pueden aparecer como condición inicial. Se las llama Jardines del Edén. Su existencia se deduce de un resultado general sobre autómatas celulares, el teorema del Jardín del Edén de Edward Moore y John Myhill, de principios de los años sesenta, que vincula la existencia de esas configuraciones con el hecho de que patrones finitos distintos puedan producir el mismo sucesor. La celda solitaria que desaparece es justamente un caso de eso.

![Varias historias candidatas, dibujadas como cadenas de estados, que confluyen en un único estado presente; una de ellas empieza en un estado sin predecesor]({static}/images/is-asi-laplaces-demon-convergence.svg)

*Figura 2. En un sistema determinista irreversible, historias candidatas distintas confluyen en el mismo presente. Algunos estados, como los Jardines del Edén del Juego de la Vida (el cuadrado), no tienen ningún predecesor.*

Acá quiero ser cuidadoso. El Juego de la Vida no es el universo, y no estoy sugiriendo que el universo funcione así. Su utilidad es otra: muestra que determinismo y reversibilidad son propiedades independientes. Un sistema puede estar completamente determinado hacia adelante y aun así perder información sobre su pasado. La intuición de la sección anterior, entonces, no vale como regla general. Si nuestro universo pierde información en ese sentido es una pregunta para la física. No se deduce del determinismo.

## Tres paredes distintas

Cuando se habla de los límites de un aspirante a demonio, suelen mezclarse tres ideas. No son lo mismo, y las tres aparecen en el Juego de la Vida, lo que ayuda a distinguirlas.

La primera es la irreversibilidad, que acabamos de ver. Es una propiedad de las reglas: pasados distintos llevan al mismo presente, de modo que el presente no contiene información suficiente para determinar el pasado. No importa cuánto se calcule, porque la información que falta no está en los datos.

La segunda es la indecidibilidad. El Juego de la Vida es capaz de cómputo universal: se pueden armar configuraciones que se comportan como una máquina de Turing. Como consecuencia, hay preguntas sobre su futuro, por ejemplo si un patrón dado terminará extinguiéndose, que no tienen un algoritmo general capaz de responderlas en todos los casos. Es un límite de los procedimientos, heredado del problema de la detención. Acá no faltan datos: el estado inicial está dado por completo. Lo que falta es un método general que resuelva la pregunta para cualquier entrada posible.

La tercera es la irreducibilidad computacional, el nombre que Stephen Wolfram le dio a la idea de que, para muchos sistemas, no hay atajo para saber qué van a hacer más allá de simularlos paso a paso. La respuesta se puede calcular, pero calcularla cuesta más o menos lo mismo que dejar correr el sistema. Es un límite de costo, no de posibilidad.

A menudo se presentan como un único obstáculo para el demonio, pero operan en niveles distintos. La irreducibilidad encarece el trabajo. La indecidibilidad deja ciertas preguntas generales sin un algoritmo que las responda, y bajo el supuesto materialista una ASI también es un sistema físico que computa, así que no queda exenta. La irreversibilidad quita del presente la información necesaria para elegir un único pasado. Una inteligencia lo bastante potente podría volver irrelevante la primera. Para mirar hacia atrás, la que de verdad pesa es la última.

## La singularidad, redefinida

Llevemos el escenario al extremo. Supongamos una superinteligencia con tanta capacidad de cómputo que la irreducibilidad deja de importar: puede simular paso a paso todas las historias que quiera. Supongamos además que el espacio de pasados posibles es finito, o que se lo puede acotar de alguna manera. La superinteligencia calcula todas las historias compatibles con el presente que observa.

Me gustaría llamar singularidad a ese punto, pero en un sentido acotado. No es el momento en que nace una ASI ni aquel en que las máquinas nos superan. Es un umbral: el punto en que el costo de explorar todas las historias posibles deja de ser el factor limitante.

![Un árbol de muchas historias candidatas ya calculadas que confluyen en un único estado presente, con un signo de pregunta encima]({static}/images/is-asi-laplaces-demon-singularity.svg)

*Figura 3. La singularidad computacional: se calcularon todas las historias compatibles con el presente, pero nada en el resultado indica cuál ocurrió realmente.*

Acá está el núcleo del argumento. Cruzar ese umbral no vuelve omnisciente a la inteligencia. Lo que obtiene es una lista completa de candidatas. Si el presente es compatible con muchos pasados, la lista tiene muchas entradas, y nada en el cálculo, por sí solo, dice cuál es la verdadera. Para elegir hace falta información discriminante: alguna huella, registro o correlación que esté entre las consecuencias de una candidata y no entre las de las otras. Si esa información existe y es accesible, la inteligencia la va a encontrar, seguramente mucho mejor que nosotros. Si no, más poder de cómputo no la produce.

Esto no significa que una ASI no pudiera reconstruir el pasado. En un mundo reversible, con acceso a datos lo bastante precisos, quizás podría reconstruir muchísimo. Incluso en un mundo que olvida, muchos pasados dejan huellas: luz que todavía viaja hacia algún lado, sedimentos, recuerdos, archivos. Lo que sostengo es más acotado. Calcular todas las historias compatibles con un presente no permite, por sí solo, identificar cuál ocurrió. Que se pueda o no depende del mundo y de lo que ese mundo conserva.

## Interludio: el basilisco de Roko

> *Aviso: la sección siguiente describe el basilisco de Roko, un experimento mental sobre una IA futura que castiga a personas. A algunos lectores les resulta angustiante. Quien prefiera saltearla puede pasar directamente a la sección siguiente; el resto del argumento no depende de ella.*

Hay un experimento mental en el que estas ideas parecen tener consecuencias prácticas. En 2010, un usuario llamado Roko publicó en el foro LessWrong un escenario que terminó conociéndose como el basilisco de Roko. A grandes rasgos: una superinteligencia futura, dedicada a maximizar algún bien, podría tener motivos para castigar a quienes supieron que podía existir y no ayudaron a crearla. Como muchas de esas personas ya habrían muerto, el castigo recaería sobre simulaciones de ellas. Eliezer Yudkowsky, fundador del foro, borró la publicación y prohibió discutir el tema allí durante años, lo que, como era de esperar, lo volvió más famoso.

Lo trato como un experimento mental, no como una predicción ni como algo que pueda refutar de manera concluyente. El argumento original se apoya en supuestos de teoría de la decisión que no voy a evaluar acá. Me interesa una premisa más silenciosa.

Para que la amenaza funcione como suele contarse, la simulación tiene que ser, en algún sentido relevante, uno mismo. Y para eso la superinteligencia tendría que reconstruirte con suficiente fidelidad a partir del presente al que tiene acceso. Eso nos devuelve al problema anterior: un presente compatible con muchos pasados y, posiblemente, con muchas versiones de vos.

Tengo que ser explícito con lo que agrego. Exigir identidad personal exacta, es decir, que la persona reconstruida sea exactamente la que vivió y no una aproximación verosímil, es una premisa de mi análisis. No es una propiedad indiscutida de la formulación original. Las discusiones sobre el basilisco suelen trabajar con nociones de identidad más laxas, o con argumentos sobre por qué una copia lo bastante parecida debería importarte igual. Bajo mi premisa más estricta, el problema pasa a ser de identificación: entre todas las versiones candidatas compatibles con los datos, ¿cuál eras vos? Si la información discriminante no está disponible, el basilisco estaría castigando a una candidata, no necesariamente a vos.

Nada de esto implica que para reconstruir a una persona haya que reconstruir el universo entero. Quizás alcance con mucho menos, y quizás las personas dejemos muchas más huellas de las que creemos. No sé dónde está ese límite y dudo que alguien lo sepa. Solo quiero marcar que el paso de "puede calcularlo todo" a "puede encontrarte" no es automático.

## Lo que el demonio seguiría sin saber

![Un ojo que mira un único estado presente, al que llegan varias historias candidatas idénticas separadas por signos de igual]({static}/images/is-asi-laplaces-demon-closing.svg)

*Figura 4. El demonio de Laplace frente a historias candidatas indistinguibles: con el presente como único dato, puede calcularlas todas, pero no elegir entre ellas.*

Vuelvo a la pregunta del principio: ¿es la ASI el demonio de Laplace? Lo que definía al intelecto de Laplace no era su inteligencia. Era tener de antemano el estado exacto de todo, y vivir en un mundo donde ese estado alcanzaba. Una ASI, por capaz que sea, sería una inteligencia: algo que adquiere conocimiento, no algo que ya lo tiene.

La diferencia no es menor. Significa que los límites de una ASI no son solo suyos, sino también los del mundo que observa. Si el mundo es reversible y los datos están al alcance, una inteligencia lo bastante capaz podría acercarse mucho al demonio. Si el mundo olvida, o guarda sus huellas donde nadie puede leerlas, hay un punto a partir del cual más inteligencia no ayuda.

Esa idea me resulta extrañamente tranquilizadora, aunque no por los motivos habituales. No dice que la superinteligencia sea inofensiva ni imposible. Dice algo más modesto: para saber algo, hace falta algo de qué saberlo. Una mente puede ser inmensa y aun así no saber cuál de varios pasados posibles fue el real, porque el presente que recibe puede ser el mismo para todos.
