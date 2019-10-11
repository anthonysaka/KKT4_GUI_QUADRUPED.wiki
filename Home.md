Welcome to the KKT4_GUI_QUADRUPED wiki!
 REPORT

    • OBJETIVOS

    • Completar satisfactoriamente el funcionamiento del proyecto.
    • Poner en practica el conocimiento adquirido de microprocesadores.
    • Construir o desarrollar un robot cuadrúpedo.
    • Interactuar con microprocesadores diferentes al atmega328p.
    • Investigar e implementar conocimiento básico sobre ‘Computer Vision and Deep Learning’
    • Implementar el hardware en conjunto con el software.
    • Desarrollar autonomía en el robot.

    • SINTESIS CONCEPTUAL
•	Deep Learning:
Aprendizaje profundo (en inglés, deep learning) es un conjunto de algoritmos de clase aprendizaje automático (en inglés, machine learning) que intenta modelar abstracciones de alto nivel en datos usando arquitecturas compuestas de transformaciones no lineales múltiples. 
El aprendizaje profundo es parte de un conjunto más amplio de métodos de aprendizaje automático basados en asimilar representaciones de datos. Una observación (por ejemplo, una imagen) puede ser representada en muchas formas (por ejemplo, un vector de píxeles), pero algunas representaciones hacen más fácil aprender tareas de interés (por ejemplo, "¿es esta imagen una cara humana?") sobre la base de ejemplos, y la investigación en esta área intenta definir qué representaciones son mejores y cómo crear modelos para reconocer estas representaciones.
Varias arquitecturas de aprendizaje profundo, como redes neuronales profundas, redes neuronales profundas convolucionales, y redes de creencia profundas, han sido aplicadas a campos como visión por computador, reconocimiento automático del habla, y reconocimiento de señales de audio y música, y han mostrado producir resultados de vanguardia en varias tareas.

•	Red neuronal artificial:
Las redes neuronales artificiales (también conocidas como sistemas conexionistas) son un modelo computacional vagamente inspirado en el comportamiento observado en su homólogo biológico1. Consiste en un conjunto de unidades, llamadas neuronas artificiales, conectadas entre sí para transmitirse señales. La información de entrada atraviesa la red neuronal (donde se somete a diversas operaciones) produciendo unos valores de salida.
Cada neurona está conectada con otras a través de unos enlaces. En estos enlaces el valor de salida de la neurona anterior es multiplicado por un valor de peso. Estos pesos en los enlaces pueden incrementar o inhibir el estado de activación de las neuronas adyacentes. Del mismo modo, a la salida de la neurona, puede existir una función limitadora o umbral, que modifica el valor resultado o impone un límite que se debe sobrepasar antes de propagarse a otra neurona. Esta función se conoce como función de activación.

•	Keras:
Keras es una biblioteca de Redes Neuronales de Código Abierto escrita en Python. Es capaz de ejecutarse sobre TensorFlow, Microsoft Cognitive Toolkit o Theano.1. Está especialmente diseñada para posibilitar la experimentación en más o menos poco tiempo con redes de Aprendizaje Profundo. Sus fuertes se centran en ser amigable para el usuario, modular y extensible. Inicialmente fue desarrollada como parte de los esfuerzos de investigación del proyecto ONEIROS (Open-ended Neuro-Electronic Intelligent Robot Operating System). Su autor principal y mantenedor ha sido el ingeniero de Google François Chollet.

•	Tensor Flow:
TensorFlow es una biblioteca de código abierto para aprendizaje automático a través de un rango de tareas, y desarrollado por Google para satisfacer sus necesidades de sistemas capaces de construir y entrenar redes neuronales para detectar y descifrar patrones y correlaciones, análogos al aprendizaje y razonamiento usados por los humanos.

•	Creep Gait:
La caminata diagonal alterna básica, llamada Creep, a veces conocida como Crawl. También a veces se le llama la marcha estable estática. (Static Stable Gait)
Además del gato, también se ha observado a los ciervos que usan este modo de andar cuando caminan sobre un suelo roto. Sin embargo, en comparación con el gato, mantienen sus cuerpos completamente erectos y levantan cada pierna en alto durante los pasos, para despejar los obstáculos.

•	Robot:
Un robot es una entidad virtual o mecánica artificial. En la práctica, esto es por lo general un sistema electromecánico que, por su apariencia o sus movimientos, ofrece la sensación de tener un propósito propio. La independencia creada en sus movimientos hace que sus acciones sean la razón de un estudio razonable y profundo en el área de la ciencia y tecnología. La palabra robot puede referirse tanto a mecanismos físicos como a sistemas virtuales de software, aunque suele aludirse a los segundos con el término de bots.

•	Raspberry Pi:
Raspberry Pi es un ordenador de placa reducida, ordenador de placa única u ordenador de placa simple (SBC) de bajo coste desarrollado en el Reino Unido por la Fundación Raspberry Pi, con el objetivo de estimular la enseñanza de informática en las escuelas.

•	OpenCV:
OpenCV es una biblioteca libre de visión artificial originalmente desarrollada por Intel. Desde que apareció su primera versión alfa en el mes de enero de 1999, se ha utilizado en infinidad de aplicaciones. Desde sistemas de seguridad con detección de movimiento, hasta aplicaciones de control de procesos donde se requiere reconocimiento de objetos. Esto se debe a que su publicación se da bajo licencia BSD, que permite que sea usada libremente para propósitos comerciales y de investigación con las condiciones en ella expresadas.

Open CV es multiplataforma, existiendo versiones para GNU/Linux, Mac OS X, Windows y Android. Contiene más de 500 funciones que abarcan una gran gama de áreas en el proceso de visión, como reconocimiento de objetos (reconocimiento facial), calibración de cámaras, visión estérea y visión robótica.

•	Python:
Python es un lenguaje de programación interpretado cuya filosofía hace hincapié en una sintaxis que favorezca un código legible. Se trata de un lenguaje de programación multiparadigma, ya que soporta orientación a objetos, programación imperativa y, en menor medida, programación funcional. Es un lenguaje interpretado, usa tipado dinámico y es multiplataforma. Es administrado por la Python Software Foundation. Posee una licencia de código abierto, denominada Python Software Foundation License,2 que es compatible con la Licencia pública general de GNU a partir de la versión 2.1.1, e incompatible en ciertas versiones anteriores.




    • PRINCIPIO DEL FUNCIONAMIENTO DEL PROYECTO (ROBOT CUADRUPEDO)

En este proyecto la idea principal es construir un robot cuadrúpedo funcional para simular una araña de cuatro patas. Este consta de dos etapas fundamentales: parte mecánica y parte de software. Las etapas mencionas deben trabajar en coordinación para lograr el funcionamiento correcto.

El proyecto es nombrado KK_T4 Robot Spider, donde KK_T4 es el nombre del robot. Este simula una araña de cuatro patas, ofreciendo 3 modos de operaciones. El robot es controlado por una interfaz gráfica (GUI) desarrollada en Python, con este lenguaje de programación ha sido desarrollado el robot completo. Este ofrece 3 modos posibles de operación de este.

El modo 1, el robot pasa a estar en modo manual, donde los movimientos de este deberán ser controlados por la interfaz gráfica de este. El modo 2, el robot pasa a estar en su primer modo autónomo, donde este empezara a caminar una vez inicializado y continuara caminando hacia delante de no encontrar un marcador indicador (flechas) a través de su camera que funciona como un ojo para él. Si visualiza dichos marcadores, procederá a cumplir la instrucción que tiene bajo de codificaciones, por ejemplo, si visualiza una flecha hacia la derecha, este se dirigirá hacia la derecha. El modo 3, el robot pasa a estar en su segundo modo autónomo, donde este tendrá como funcionamiento principal recordar marcadores o imágenes de flechas que se les muestren. Por ejemplo, en el inicio si se le muestra una flecha hacia la izquierda, esta indicara que ha sido visualizada y procederá a caminar hasta llegar a otro punto estratégico donde será cuestionado por la imagen anterior y el robot responderá con gestos si la imagen que se le muestra es la correcta en relación con la vista antes de llegar en su posición actual, es decir, este funcionara como una memoria, temporal.

Los periféricos principales en este proyecto son los servos motores (realizar los movimientos) y la camera (funcionar como ojo inteligente). Haciendo referencia a los movimientos mecánicos del robot, es de preguntar como estos funcionan. La Raspberry Pi quien es el cerebro del robot, utiliza el protocolo de comunicación I2C para comunicarse con los servos motores, a través de los pines SDA y SCL, utilizando un PWM Driver donde están conectados los 12 servo motores que componen el mecanismo completo.  En la sección de software de detallara mas a fondo como funciona el robot, desde el punto de vista de software. 







    • SECCION DE HARDWARE.
En esta sección, se detallan las partes del hardware, como los componentes, el mecanismo, conexiones del proyecto.

    • Componentes utilizados en el proyecto.
Tabla 1: Componentes del proyecto.
Componente
Característica
Cant.
Raspberry Pi 3 Model B.
QuadCore 1.2GHz Broadcom BCM2837 64bit CPU.
1
SunFounder PCA9685, PWM Servo Driver.
16 Channel 12 Bit, Free-running PWM.
1
Regulador de voltaje.
4~38v to 1.25-36v / 5A DC-DC
1
Servo motor SG90
Rotary angle: 120°±10°, Limit angle:200°± 1°
12
Arducam OV5647, Camara.
M12 Lens, 5MP 2592×1944, 1080p 30 fps.
1
Batería de celular
3.7 V / 3200 mAh. Conectadas en serie.
2
Fuente DC
12 V / 5 A
1
Cables de conexión.
Genéricos, de conectores hembras y macho.
-
Piezas chasis del robot.
Impreso con 3D printer.
26

 
  








    • Diseño del robot (chasis del robot)

Las piezas que conformas el robot fueron diseñas con software e impresas con impresora 3D. El robot tiene diseño de cuadrúpedo, araña de 4 patas en este caso. Consta de 4 patas, 8 articulaciones, donde estas en conjuntos forman el mecanismo de desplazamiento del robot. También consta de una base inferior para colocar la Raspberry Pi y los demás componentes electrónicos, y una base inferior para fijar la Raspberry Pi y colocar la camera. A continuación, se muestra el diseño de cada pieza que conforma del diseño:

    









    • Electricidad del robot (Power Supply)

Se consta de 2 reguladores ajustables de voltajes en el proyecto. En el robot se utilizando estos para para distribuir la alimentación hacia las Raspberry Pi y el PWM Driver (servos motores). Se configura para que se regule a 5 voltios y se proteja de cualquier fluctuación de voltaje que exista, sirviendo también como protección al circuito del robot.


    • Diagrama del concepto de las conexiones.


Ilustración 13: Idea básica de las conexiones.


    • SECCION DE SOFTWARE

En esta sección se encuentran detallado (comentado) el código fuente del proyecto y una sección explicativa de la dinámica de funcionamiento del código.

    • Comunicación con los servos motores.

Se utiliza I2C para la comunicación entre la Raspberry Pi y el módulo de PWM Driver PCA9685, ya que esta facilita la conexión y comunicación con varios periféricos al mismo tiempo. Para facilitar el manejo de los servos motores con la Raspberry Pi, se utiliza la librería de Adafruit PCA9685, la cual es especifica para el modulo que se utiliza en el proyecto. De esta librería, se utiliza la función pwm.set_pwm (channel,init pulse width PWM, end pulse width PWM), pasando como argumento, el numero de servo, el inicio del pulso y el fin del pulso. Es necesario mencionar que el PMW Driver PCA9685, el cual se utiliza en el proyecto, genera señales PWM en modo free-running.








Ilustración 14: Código para movimiento de servo motores.


Cada movimiento de la araña implica movimientos de los servos motores. El robot utiliza el estilo de desplazamiento conocido como Creep gait, lo cual implica que se necesitan hacer movimientos de los servos en paralelos para lograr dicho estilo. Para lo anterior se utilizan hilos (Threads) para ejecutar código en paralelo en la raspberry pi.


                Ilustración 15: Ejemplo de movimiento de patas con hilos.


    • Interfaz para manejar el robot (GUI KK_T4 Robot Spider).

Se desarrollo una interfaz gráfica en Python para controlar los movimientos y modos del robot. Esta GUI esta programada con ayuda del framework Tkinter de Python. A continuación, se muestran algunas imágenes de esta.







Ilustración 16: Ventana principal - GUI.



































    • Funcionamiento de la cámara, ‘Computer Vision, Deep Learning’

El motivo de utilizar una camera en este proyecto no es transmitir video como se suele utilizar en los robots, en este caso se utilizar para funcionar como un ojo inteligente, gracias a el tema de Computer Vision y Deep Learning, todo esto relacionado al Machine Learning.  En este proyecto, se utiliza conocimiento básico sobre ellos, utilizando una red neuronal (LeNet) para crear un modelo que funciona como dataset para el aprendizaje del robot. El objetivo principal es detectar imágenes que se utilizan como indicadores de acciones de respuestas para el robot. 

Cabe resaltar, que se tomó semanas de investigación sobre Deep learning para poder ser implementado en el proyecto, ya que se carecía de conocimientos de los mismo. Luego de adquirir los conocimientos necesarios, se determinar que lo primero a tomar en cuenta es tener una base de datos (dataset) con las imágenes que se desean reconocer con la cámara. Se entrena una red neuronal artificial (LeNet) utilizando el lenguaje Python, y plataformas primordiales como Open Cv, Tensor Flow y Keras. 

Se construye un modelo base para el aprendizaje del robot, donde este se utiliza para realizar los reconocimientos en el entorno real. 

Este robot está utilizando un modelo con pocas imágenes, es decir, solo se implementó el reconocimiento de flechas y no flechas para realizar ciertos movimientos cuando sean requeridos. 











Gracias al aprendizaje profundo que se lleve acabo se realizan funciones para tomar decisiones, con la camera que actúa como ojo inteligente.

Ilustración 21: Ejemplo de código para creas modelo de aprendizaje profundo.

En este proyecto, se realizaron distintos archivos de codificación para el robot, lo cual quiere decir que es una gran cantidad de código para llevar a cabo todo el funcionamiento deseado, por lo cuan en la siguiente sección se encontrara todo el código utilizado categorizado y lo más comentado posible.

    • Códigos utilizados en el proyecto (KK_T4 Robot Spider).

El siguiente código contiene la codificación para llevar a cabo todos los movimientos del robot.

El



















El siguiente código contiene la codificación para tomar decisiones con la cámara, bajo el modelo entrenado neuronal artificial implementado con Deep learning en la raspberry pi. Son dos funciones los bloques de códigos principales decide_2() y decide_3() siendo esta correspondiendo al su numero de modo.








El siguiente código contiene la codificación de la interfaz del robot.






    • CONSLUSIONES

Este proyecto nombre “KK_T4 Robot Spider” se ha logrado completar satisfactoriamente, así cumpliéndose cada objetivo planteado. La codificación necesaria para este proyecto se realizó en el lenguaje Python, y se utilizó una raspberry pi como procesador. Durante el proceso de elaboración, durante el periodo de clases de esta materia, se presentaron ciertos inconvenientes los cual obligo a investigar para la solución a ellos. Debido a lo mencionado se llegan a las siguientes conclusiones:

    • Emigrar hacia otro microprocesador puede resultador complicado, ya que cada uno posee características particulares, a pesar de basarse en el mismo principio de funcionamiento.
    • I2C es una manera efectiva de comunicarse con varios periféricos al mismo tiempo. Ya que este solamente funcionara si el periférico se encuentra funcionando, evitando falsas acciones.
    • Trabajar con procesamiento de imágenes e aprendizaje profundo, es una tema muy amplio donde el cual se presentan operaciones que llegan a ser muy complejas.
    • El procesamiento de imágenes, resulta tedioso, ya que depende de la cámara que se utilice.
    • El machine learning o deep learning, es una Buena manera de interactuar con el mundo exterior, sin embargo, este depende mucho de la red neuronal artificial que se utilice y la calidad que dataset que se tenga.
    • Realizar interfacez graficas dinámicas, resultan difíciles con Python.
    • La raspberry pi no tiene la suficiente capacidad de procesamiento grafico para problemas de alto requirimiento de machine learning.

De modo general, en la elaboración de este proyecto, resultaron mayores inconvenientes con el procesamiento de imágenes, ya que este es muy dependiente del hardware y el entorno real donde se encuentre. También, el control de servo motores tiene como principio básico el funcionamiento con señales PWM, lo cuales pueden ser generadas con timer. 

Al concluir este proyecto, se adquirió mucho conocimiento extra a la clase impartida dentro de la materia, mas en este caso, ya que se trabajo con procesamiento de imágenes. Al destacar, es que resulto tedioso empezar, debido a que en la clase se impartió enseñanza sobre el microprocesador atmega328p y el proyecto fue elaborado en una raspberry pi utilizando el lenguaje Python; esto ultimo se posibilito debido a conocimientos previos de los estudiantes.





    • BIBLIOGRAFIA

https://en.wikipedia.org/wiki/Python_%28programming_language%29
https://en.wikipedia.org/wiki/Python_%28programming_language%29
https://es.wikipedia.org/wiki/Red_neuronal_artificial
https://en.wikipedia.org/wiki/Raspberry_Pi
https://en.wikipedia.org/wiki/TensorFlow
https://oscarliang.com/quadruped-robot-gait-study/
https://www.i2c-bus.org/
https://en.wikipedia.org/wiki/Deep_learning
https://en.wikipedia.org/wiki/Keras
