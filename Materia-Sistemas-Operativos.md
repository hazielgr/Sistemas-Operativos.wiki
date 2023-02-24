Función crítica: Todo lo que está en contacto con el hardware
* 

Sistema monolítico

* ????

Sistemas en Capas

* ???

Microkernels

* Dividido en módulos
* Solo un módulo se ejecuta en modo kernel
* Encontrar un error era más sencillo 
* Colocan el mecanismo (el 'como') y no la directiva (el 'que')

Cliente-Servidor

* Se brinda un servicio y el cliente lo consume

VMM = Virtual Monitor Machine

Contenedor

ExoKernel

Tipos de sistemas operativos:
* Mainframe
* Servidores
* Multiprocesadores
* SO de computadoras de bolsillo
* Integrados
* Por nodos
* RTOS: Real Time Operating System

Interrupción por timer
* Timer: por ticks

¿Cómo le proteger el CPU? -> con el timer.


Clasificación de interrupciones:
* Sincronicas: Timer
* Asincronicas: Teclado
* En ejecución: Div/0
* Despues de ejecucion: Fault
* Interno: Div/0
* Externo: BMA (inturrupción del disco)

PREGUNTA DE EXAMEN: ¿QUÉ PASARÍA SI SUCEDE CADA CICLO TICK?
* Pasaría el sistema operativo en el CPU

* Llamadas al sistema son generadas únicamente por el sistema operativo
* Cada interrupción y llamada al sistema tiene un numero/código.
* Tabla o Vector de inturrupciones en colocado en boot en memoria ram y forma parte del sistema operativo.
* Rutina especialidad (no cambia, siempre es eso, ya seteado): Implementa la llamada al sistema (read,etc) **EXAMEN
* Cada vez que hay un cambio de contexto cuando se pone o se quita el sistema operativo se cambia el bit de modo usuario/kernel. Si lo que se debe ejecutar se encuentra en el rango de direcciones de memoria del sistema operativo se pone en modo kernel.

* Procesos en segundo plano: demonios (deamons)
* Software no ejecuta software, cualquier programa se ejecuta en hardware*** EXAMEN
* SIEMPRE DEL HARDWARE REAL AL VIRTUAL
