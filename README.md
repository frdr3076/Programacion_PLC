# Programacion PLC
Simulador diagramas eléctricos: CADe_Simu<br><br>
Codigo Acceso: 4962 <br><br>
Programa de PLC: TIA Portal 13 <br><br>
Documento con detalles: Programacion PLC.docx<br><br>

# Índice
<!-- [Texto visible clickeable](#anchor-que-funciona-como-enlace) El anchor en lugar de espacios, se separa por "-" -->
Nivel 1

- [Clase 1 - Introduccion](#clase-1---introduccion)
- [Clase 2 - Armado de arranque directo motor trifasico](#clase-2---armado-de-arranque-directo-motor-trifasico)
- [Clase 3 - Arranque directo e inversion de giro](#clase-3---arranque-directo-e-inversion-de-giro)
- [Clase 4 - Arranque estrella triangulo](#clase-4---arranque-estrella-triangulo)
- [Clase 5 - PLC Arranque directo](#clase-5---plc-arranque-directo)

Nivel 2

- [Clase 6 - Utilizacion de Memoria,Flancos,Set y Reset](#clase-6---utilizacion-de-memoria,flancos,set-y-reset)
- [Clase 7 - Temporizadores](#clase-7---temporizadores)
- [Clase 8 - Machine Expert Basic - Schneider](#clase-8---schneider)
- [Clase 9 - Contadores](#clase-9---contadores)
- [Clase 10 - Variador de velocidad](#clase-10---variador-de-velocidad)
- [Clase 11 - HMI Siemens](#clase-11---hmi-siemens)

Nivel 3
- [Clase 12 - Condicionales y Timers](#clase-12---condicionales-y-timers)
- [Clase 13 - Control Analógico](#clase-13---control-analogico)
- [Clase 14 - Control Analogico con HMI](clase-14---control-analogico-con-hmi)
- [Clase 15 - Intro a Contadores Rapidos](clase-15---introduccion-a-los-contadores-rapidos)
- [Clase 16 - Contadores Rapidos y HMI](clase-16---ejercicio-contadores-rapidos-y-hmi)

Nivel 4

- [Clase 17 - Redes en industria](clase-17---redes-industriales)
- [Clase 18 - Red Profibus-DP](clase-18---red-profibus)
- [Clase 19 - Red Profibus con ASI](clase-19---red-profibus+ASI)

## Clase 1 - Introduccion
<strong>Contactor:</strong><br>
Es interruptor electromagnético accionado por medio de bobina. Campo magnético atrae a núcleo y cierra los contactos. Posee contactos de control. Al desenergizarse desaparece campo magnético y resorte devuelve núcleo a posición inicial.
<br>
<p align="center"><img src="imagenes/1-introduccion/contactor.jpg" alt="Contactor" height="250"></p>
<br><br>

<strong>Contactos Auxiliares:</strong><br>
Ayudan con la lógica del contactor. Se encuentran dentro del propio contactor. Sirven para auto-retemcion y aplicar lógica de enclavamiento. Pueden ser NC (normal cerrado) o NA (normal abierto).
<br>
<p align="center"><img src="imagenes/1-introduccion/contactos_auxiliares_nc_na.jpg" alt="Contactos auxiliares" height="250"></p>
<br><br>

<strong>Interruptor Automatico:</strong><br>
Es un elemento que protege contra cortocircuitos.
- Protección térmica (sobrecarga): Actúa cuando circula corriente superior a la nominal durante tiempo largo.
Dentro de interruptor hay lámina bimetálica con diferente dilatación termica que se deforma al calentarse y acciona el mecanismo.<br>
- Protección magnética: Cuando la corriente es muy alta el campo magnético también lo es. Se atrae núcleo móvil y se dispara el mecanismo. Los contactos se abren repentinamente en milisegundos.<br>
Ejemplo: fase y neutro entran en contacto o aparece una corriente muy alta.
No se destruye al actuar. Se rearma al levantar la palanca.
<br>
<p align="center"><img src="imagenes/1-introduccion/interruptor_automatico.jpg" alt="Interruptor Automatico" height="250"></p>
<br><br>

<strong>Pulsador:</strong><br>
Cierra o abre el circuito mientras se mantenga pulsado. Puede ser NC o NA. 
<br>
<p align="center"> <img src="imagenes/1-introduccion/pulsador.jpg" alt="Pulsador" height="250"> </p>
<br><br>

<strong>Relé Térmico:</strong><br>
Protege al motor de sobrecargas al detectar sobrecorriente y abre el circuito de control. Si el motor está consumiendo más corriente que la debería puede calentarse y dañarse. Utiliza láminas bimetálicas que se calientan y deforman lentamente, accionando el mecanismo de disparo.
<br>
<p align="center"> <img src="imagenes/1-introduccion/rele_termico.jpg" alt="rele_termico" height="250"> </p>
<br><br>

<strong>Contacto auxiliar rele termico:</strong><br>
<p align="center"> <img src="imagenes/1-introduccion/contacto_auxiliar_rele_termico.jpg" alt="Contacto auxiliar rele termico" height="250"> </p>
<br><br>

<strong>Bobina:</strong><br>
Asociada a contactores, al energizarse lo cerrará.
<br>
<p align="center"> <img src="imagenes/1-introduccion/bobina.jpg" alt="Bobina" height="250"> </p>
<br><br>

## Clase 2 - Armado de arranque directo motor trifasico
<strong>Esquematico arranque directo:</strong><br>
[Programa: CADe_Clase1_arranque_directo](Programas/)<br><br>
<img src="imagenes/2-arranque_directo/arranque_directo_y_parada_motor_trifasico.svg" alt="Arranque directo motor trifasico" width="80%"><br>
<br><br>

## Clase 3 - Arranque directo e inversion de giro
<strong>Esquematico arranque directo e inversion de giro:</strong><br>
[Programa: CADe_Clase3_arranque_directo_e_inversion_giro](Programas/)<br><br>
<img src="imagenes/3-arranque_directo_e_inversion/esquema_arranque_trifasico_directo_e_inversion_de_giro.svg" alt="Arranque directo motor trifasico" width="80%"><br>
<br><br><br><br>

## Clase 4 - Arranque estrella triangulo

El motor trifásico es de marca SIEMENS, Modelo: 1MJ6133-4CA60 (trifásico asíncrono) de 85 kg.<br>
Potencia de motor: 4 kW.<br>
Frecuencia: 50 Hz.<br>
Velocidad nominal: 945 rpm (motor de 6 polos)<br>
Factor de potencia cos(phi): 0,76.<br>
Tensión nominal: 400/690 V (triangulo/estrella) o rango de 380-420V/660-725 V (triangulo/estrella).<br>
Corriente nominal: 9,6 A en triangulo / 5,5 A en estrella para 400/690V (y hasta 10 A / 5,8 A en el rango de voltaje extendido).<br>
<br>
<strong>Temporizador retardo a conexion:</strong><br>
<img src="imagenes/4-estrella_triangulo/timer_retardo_conexion.jpg" alt="Temporizador con retardo a conexion" width="45%"><br>
<br><br><br><br>
<strong>Contactores estrella y triangulo:</strong><br>
<img src="imagenes/4-estrella_triangulo/contactor_triangulo.jpg" alt="Contactor triangulo" width="45%"><br>
<img src="imagenes/4-estrella_triangulo/contactor_estrella.jpg" alt="Contactor triangulo" width="45%"><br>
<a href="imagenes/4-estrella_triangulo/video_conexion_triangulo_estrella.mp4">Ver video demostración</a>
<br>

<strong>Conexion arranque estrella triangulo:</strong><br>
<img src="imagenes/4-estrella_triangulo/conexion_arranque_triangulo_estrella.jpg" alt="Arranque estrella triangulo" width="60%"><br>
<br><br><br><br>
<strong>Esquematico arranque estrella triangulo:</strong><br>
[Programa: CADe_Clase_4_Estrella_Triangulo](Programas/)<br><br>
<img src="imagenes/4-estrella_triangulo/esquema_arranque_estrella_triangulo.svg" alt="Esquema arranque estrella triangulo" width="100%"><br>
<br><br><br><br>

## Clase 5 - PLC Arranque directo

Partes de un PLC:
<br>
<img src="imagenes/1-introduccion/partes_PLC.jpg" alt="partes PLC" width="55%">
<br>

### Lenguajes Programación PLC (IEC 61131-3)
- Diagrama Ladder (LD)
- Diagrama Bloques Funcionales (FBD)
- GRAFCET: Graficos Funcionales Secuenciales (SFC: Sequential Function Charts)
- Texto Estructurado (ST)
- Lista de Instrucciones (IL)

### Configuracion de PLC Siemens 1200

1) Crear Proyecto > Seleccionar Nombre y Ruta
2) Dispositivos y Redes > Agregar dispositivos > S7-1200 el nuestro es CPU 1214ACDCRly > Ver cual es el equipo 6E17 214BE30-0XB0
3) Sobre la imagen del PLC, para bajar los datos hacer doble click en el puerto Profinet y ajustar dirección IP y máscara subred según dispositivo: 
El último dígito depende el dispositivo que use en la red, Ejemplo: 192.168.0.1. Conectar el cable Ethernet.
4) Variables PLC > Tabla de variables: Crear las variables que utilizaré en el proyecto.<br>

<img src="imagenes/6-mem-set-reset/tabla_de_variables.jpg" alt="tabla_de_variables_plc" width="45%"><br>
6) Barra de Herramientas > Cargar dispositivo > Tipo interfaz PN/IE. Cargar información cuando esté en STOP.<br>
<img src="imagenes/6-mem-set-reset/config_run_error.jpg" alt="config run error" width="55%"><br>
7) Crear los bloques del programa > Main [OB1]. Siempre tener detenido programa antes de cargarlo. Utilizar "ícono de lentes" para ver ejecución de programa.
<br><br>

### PLC Arranque directo
<strong>PLC S7-1200:</strong><br>
<img src="imagenes/5-clase_plc1/PLC_equipamento.jpg" alt="PLC_equipamento" width="50%"><br>
<img src="imagenes/5-clase_plc1/PLC_equipamento_lateral.jpg" alt="PLC_equipamento_lateral" width="50%"><br>
<img src="imagenes/5-clase_plc1/PLC_arranque_directo.jpg" alt="PLC_arranque_directo" width="50%"><br>
<br><br><br><br>

### Funciones Lógicas
Para optimizar diseños también es recomendable utilizar los mapas de Karnaugh.
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_SI.svg" alt="ladder_si" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_NOT.svg" alt="ladder_not" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_AND.svg" alt="ladder_and" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_OR.svg" alt="ladder_or" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_NOR.svg" alt="ladder_nor" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_NAND.svg" alt="ladder_nand" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_XOR.svg" alt="ladder_xor" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_FUNCION.svg" alt="ladder_funcion" width="60%"><br>
<img src="imagenes/5-clase_plc1/ladder_funcion_logica_FUNCION_KARNAUGH.svg" alt="ladder_funcion_karnaugh" width="60%"><br>

## Clase 6 - Utilizacion de Memoria,Flancos,Set y Reset

Ejercicio simple con Set y Reset:
<br><br>
<img src="imagenes/6-mem-set-reset/ej_simple_set_reset.jpg" alt="ladder_mem_set_reset" width="60%"><br>
<br><br>


Puede contruirse un "interruptor" con estos elementos:<br>

Efecto interruptor: Con un pulsador normal al pulsar y soltar, la señal vuelve a 0. Esta implementación puede "recordar" si el motor debe encender o apagar usando bit "M10.1", que guarda el último estado del motor.<br>

<a href="imagenes/4-estrella_triangulo/video-mem-set-reset.mp4">Ver video demostración</a>
<br>


Esquema CADe SIMU de conexión PLC físico con Set y Reset

<br><br>
<img src="imagenes/6-mem-set-reset/diagrama_set_reset_mem_con_plc.jpg" alt="ladder_mem_set_reset" width="60%">
<br>

Rung 1 y 2: Decide si hacer SET o RESET.<br>
Rung 1: Flanco & (M_P = 0) entonces SET Motor.
Rung 2: Flanco & (M_P = 1) entonces SET Motor. <br>

Rung 3: Detectar motor encendido: Cuando MOTOR = 1 se ejecuta SET M_P, entonces M_P = 1 <br>
Rung 4: Detectar motor apagado: Cuando MOTOR = 0 se ejecuta RESET M_P, entonces M_P = 0 <br>

## Clase 7 - Temporizadores

TON: Time On Delay <br>

<img src="imagenes/7-timers/TON.jpg" alt="TON_diagram" width="60%">

<br>

TOF: Time Off Delay <br>

<img src="imagenes/7-timers/TOF.jpg" alt="TOF_diagram" width="60%">

<br>

TP: Time Pulse <br>

<img src="imagenes/7-timers/TP.jpg" alt="TP_diagram" width="60%">

<br>

En esta clase también se realiza ejercicio de montacargas en TIA Portal: <br>
El ejercicio consiste en que un motor sube y baja un montacarga entre 3 pisos (SS, PB, 1er piso) utilizando 3 sensores y 3 pulsadores
un sensor y un pulsador por cada piso.

<br>

## Clase 8 - Machine Expert Basic - Schneider

Utilizacion de Machine Expert - Basic (Schneider Electric) para programar y simular Ladder. En este caso ejercicio de semáforo con timers. <br>

<img src="imagenes/8-schneider/semaforo_con_enclav_ladder_schneider.jpg" alt="Simulacion ladder semaforo" width="90%">

Utilizacion de Veijeo para programar pantallas HMI (HMIGXU3512X 800x480) <br>

<img src="imagenes/8-schneider/hmi_sim_leds.jpg" alt="Simulacion LEDs HMI" width="60%">

<img src="imagenes/8-schneider/hmi_sim_semaforo.jpg" alt="Simulacion semaforo HMI" width="60%">

## Clase 9 - Contadores
Introducción a contadores en Schneider y Siemens (ascendentes, descendentes, ambos).<br>

<img src="imagenes/9-contadores/diagrama_contador_ctud.jpg" alt="Diagrama contadores CTUD" width="60%">

Aplicación en ejercicio de cintas transportadoras.<br>
<img src="imagenes/9-contadores/ladder_cintas_contadores.jpg" alt="Ladder Cintas transportadoras con Contadores" width="70%">

Cintas transportadoras con Veijeo<br>
<img src="imagenes/9-contadores/veijeo_cintas_transportadoras_contadores_mejorado.jpg" alt="Veijeo cintas transportadoras mejoradas" width="60%">

## Clase 10 - Variador de velocidad
Para sistemas trifásicos, mejora las condiciones de arranque.<br>
El variador utilizado es de marca Synamics G120. Consiste en 3 modulos: Potencia, Control y Operacion.<br>
Utiliza parametros para ser configurados.<br>
p700 = BORNES <br>
p701 = CON/DES <br>
p702 = SENTIDO GIRO <br>
p703 = BIT0 <br>
p704 = BIT1 <br>
p705 = BIT2 <br>
p1000 = CONSIGUE VELOCIDAD <br>
p1001 = VELOCIDAD FIJA 1 <br>
<br>
Combinando los BIT tenés 2^3 = 8 posibles velocidades.<br>
<img src="imagenes/10-variador-velocidad/control_variador_velocidad.jpg" alt="Prueba variador velocidad" width="50%">

Secuencia temporizada para aumentar velocidad de variador: <br>
<img src="imagenes/10-variador-velocidad/secuencia_variador_velocidad.jpg" alt="Equipos para secuencia variador velocidad" width="45%">

El programa de control activa salidas %Qx.x de forma progresiva hasta que los 3 bits estén activos para alcanzar máxima velocidad y detiene el motor.<br>
<img src="imagenes/10-variador-velocidad/programa_secuencia_variador_vel.jpg" alt="Programa Secuencia Variador Velocidad" width="70%">
<br>

## Clase 11 - HMI Siemens
Utilizamos Switch CSM1277 Simatic para tener conexión Ethernet en simultaneo con PLC S7-1200 y KTP600.<br>
<img src="imagenes/11-hmi-siemens/switch_siemens_csm1277_simatic.jpeg" alt="Switch Ethernet CSM1277 Simatic" width="30%">

Configuración de pantalla HMI de 6 pulgadas KTP600 SIMATIC por comunicación Ethernet.<br>
<img src="imagenes/11-hmi-siemens/redes_hmi_siemens.jpeg" alt="Conexion redes switch plc y hmi" width="45%">
<br>

Programa básico para activar salidas e indicarlas con un "led" (circulo) verde o rojo si está activada o no.<br>
<img src="imagenes/11-hmi-siemens/hmi-ktp600-prueba.jpg" alt="HMI KTP600 Prueba" width="60%">
<br>

## Clase 12 - Condicionales y Timers

Revisión de los tipos de datos existentes<br>
Las direcciones de memoria se leen de la siguiente forma <br>
Parte      Significado <br>
%          Prefijo de TIA Portal para dirección absoluta <br>
1° letra   Zona de memoria: I = Entrada, Q = Salida, M = Marcas (memoria) <br>
2° letra   Tamaño: (nada) = bit, B = byte (8 bits), W = Word (16 bits), D = Doble word (32 bits) <br>
Numero     Byte donde empieza el dato <br>
<br>

Como ejercitación utilizamos condiciones para encender en diferentes momentos un semaforo.<br>
<img src="imagenes/12-condicionales/programa_plc_semaforo_condiciones.jpeg" alt="Programa Semaforo Condicionales" width="55%">
<br>

Las variables utilizadas para este programa fueron:
<br>
<img src="imagenes/12-condicionales/variables_plc_semaforo_condicionales.jpeg" alt="Variables Semaforo con Condicionales" width="55%">
<br>
Se puede ver el funcionamiento del programa en la siguiente carpeta: en el archivo "funcionamiento_semaforo_condicionales.mp4.mp4" <br>
[Semaforo con condiciones](imagenes/12-condicionales/)


## Clase 13 - Control analogico

<br>

Hacemos el siguiente diagrama de temporizador de marcha para controlar el tiempo que tarda el circuito en pararse entre (0 y 10 s) utilizando un control analógico con potenciómetro para seleccionar el tiempo.

%I0.0 (INICIO) activa %M0.0 y la marca queda enclavada aunque suelte el pulsador.<br>
Mientras %M0.0 = 1 se activa %Q0.0. <br>
NORM_X lee entrada analógica %IW64 de 0V a 10V (0-27648) que lo pasa a número real entre 0.0 y 1.0,
este valor queda guardado en %MD100. <br>
SCALE_X convierte 0.0-1.0 al rango 0-10000 (base de tiempo: milisegundos) y lo guarda en %MD120, es decir que el rango queda entre 0V y 10V <br>
T_CONV pada DINT de %MD120 al tipo TIME en %MD200. El tipo TIME se cuenta en ms (milisegundos).
TEM1 (TON)
Cuando %M0.0 = 1, el temporizador empieza a contar hasta PT = %MD200. Al cumplir el tiempo TEM1.Q=1 y la bobina R apaga %M0.0 apagando el motor y reiniciando temporizador <br>


<br>
<img src="imagenes/nivel_3_y_4/2-control_analogico/PLC_Nivel_3y4_Clase2_pot.jpg" alt="potenciometro" width="55%">
<br>
Implementación utilizando potenciometro
<br>
<img src="imagenes/nivel_3_y_4/2-control_analogico/potenciometro_control_analogico.jpeg" alt="circuito_potenciometro" width="55%">
<br><br>

Ahora se implementa un circuito utilizando variador de velocidad Synamics G120 para variar velocidad de motor trifásico y también el sentido de giro.

Potenciómetro -> %IW64
Entrega una tensión de 0 a 10 V que llega a la entrada analógica integrada de CPU1214C (10bits) y lo digitaliza (AIO = IW64 de 16 bits) <br>
El PLC la convertirá en un número entero: 0V -> 0 y 10V -> 27648 <br>

<br>

El bloque MOVE: IW64 -> QW80 
Copia este número tal cual a la salida analógica QW80.<br>
Pero el 1214C AC/DC/Rly no tiene salida analógica integrada, entonces QW80 corresponde con Signal Board SB1232 (12 bits) <br>

Se utiliza MD100 ya que es una palabra de 32 bits. Corresponde a memoria interna del PLC.
Ocupa los bytes MB100, MB101, MB102 y MB103.
Sirve para guardar números REALES (decimal con coma flotante) como velocidad en Hz.

<br>

Contactos I0.0/I0.1 -> Q0.0/Q0.1 de lógica directa.
Si la entrada está activa, se activa la salida. Las salidas son de relé y cierran un contacto.
El común de las salidas (1L) tiene que estar a 24V para que lleguen 24V a las entradas digitales del variador<br>

Param       Valor     Funcion <br>
P0700	        2	      Las órdenes vienen por bornes (no por el panel BOP) <br>
P0701	        1	      DI0 = ON/OFF1 (marcha/paro con rampa) <br>
P0702	       12	      DI1 = inversión de sentido de giro <br>
P1000	        2	      La consigna de velocidad viene de la entrada analógica <br>
P1120/P1121	 0–10 s	  Rampas de aceleración y deceleración <br>

<br>
<img src="imagenes/nivel_3_y_4/2-control_analogico/PLC_Nivel_3y4_Clase2_variador_ctrl_analogico.jpg" alt="diagrama_variador_con_potenciometro" width="50%">
<br>
El diagrama ladder implementado es el siguiente:<br>
<img src="imagenes/nivel_3_y_4/2-control_analogico/ladder_variador_control_analogico.jpeg" alt="ladder_variador_con_potenciometro" width="50%">
<br>
El montaje del circuito es el siguiente: <br>
<img src="imagenes/nivel_3_y_4/2-control_analogico/Variador_control_analogico.jpeg" alt="circuito_variador_con_potenciometro" width="50%">

[Ejercicio control analogico](Programas/Clase2_PLCN3y4) <br>
[Ejercicio control analogico con variador](Programa/Clase2_PLCN3y4_variador/) <br>

## Clase 14 - Control analogico con HMI
Similar al ejercicio de clase anterior, pero en este ejercicio se utiliza un potenciometro, si se encuentra en la posición del medio el motor debe estar apagado, en cambio si se mueve al extremo izquierdo debe girar a máxima velocidad en un sentido antihorario y si el potenciometro se lleva al extremo opuesto debe girar a máxima velocidad en sentido horario.

Debe ajustarse el SCALE_X entre -27648 y 27648 para que entregue la tensión entre 0V y 10V de forma correcta.

<img src="imagenes/diagramas/PLC_Nivel_3y4_Clase3_ejercicio_variador_pot_hmi.jpg" alt="variador_pot_hmi" width="55%">

<br>
[Ejercicio control analogico con display HMI](Programas/Clase3_PLCN3y4_ejercicio_variador_potenciometro_display/) <br>

## Clase 15 - Introduccion a los contadores rapidos

Esquemático:
<br>

<img src="imagenes\diagramas\Diagrama_intro_Contadores_Rapidos.jpg" alt="diagrama_ejercicio_intro_cont_rapido" width="40%">

<br>

Imagenes de conexionado:

<img src="imagenes\nivel_3_y_4\4-introduccion_contadores_rapidos\conexion_motor_contadores_rapidos_2026-11-20.jpeg" alt="intro_cont_rapidos_conex_motor" width="45%"> <br>

<img src="imagenes\nivel_3_y_4\4-introduccion_contadores_rapidos\conexion_plc_hmi_2026-11-20.jpeg" alt="intro_cont_rapidos_conex_plc" width="45%">

<br>

Programa de contador rápido: [Programa Contador Rapido](Programas/Proyecto_Contador_Rapido/)

<br>

También en los siguientes videos se pueden ver ejemplos de utilización de PWM y Tren de pulsos utilizando Twido de Schneider y motor de continua:

[Ejemplo de aplicación de tren de pulsos (PLS)](imagenes\nivel_3_y_4\4-introduccion_contadores_rapidos\PLS_2026-11-20.mp4) <br>
[Ejemplo de modulación de ancho de pulso (PWM)](imagenes\nivel_3_y_4\4-introduccion_contadores_rapidos\PWM_2026-11-20.mp4)<br>


## Clase 16 - Ejercicio Contadores Rapidos y HMI

Este ejercicio propone utilizar pantalla HMI para configurar el sentido de giro del motor, así como introducir la velocidad del motor deseada entre 0 y 3000 rpm, finalmente visualizar el valor actual de velocidad de motor en un gráfico de barra.

<br>
Esquematico: <br>
<img src="imagenes\diagramas\Contador_Rapido_con_HMI.jpg" alt="diag_cont_rapido_con_hmi" width="65%">
<br>

Programa:

[Programa de contador rapido con pantalla HMI](Programas\Proyecto_Contador_Rapido_HMI)

<br>

<img src="imagenes\nivel_3_y_4\5-ejercicio_contadores_rapidos_con_hmi\programa_ladder_cont_rap_hmi.jpg" alt="programa_ladder_cont_rap_hmi" width="65%">

<br>

<img src="imagenes\nivel_3_y_4\5-ejercicio_contadores_rapidos_con_hmi\interface_hmi_con_cont_rap.jpg" alt="interface_hmi_con_cont_rap" width="65%">

<br>

<img src="imagenes\nivel_3_y_4\5-ejercicio_contadores_rapidos_con_hmi\variables_de_cont_rap_con_hmi.jpg" alt="variables_de_cont_rap_con_hmi" width="65%">

<br><br>

Resultado:

<img src="imagenes\nivel_3_y_4\5-ejercicio_contadores_rapidos_con_hmi\pantalla_hmi.jpg" alt="pantalla_hmi" width="65%">

<br>
En la siguiente carpeta se tiene video del funcionamiento del sistema completo que utiliza plc, variador, pantalla hmi y motor trifasico con contadores rapidos:

<br>
[Video funcionamiento: variador, contadores rapidos y HMI](imagenes\nivel_3_y_4\5-ejercicio_contadores_rapidos_con_hmi\video_funcionamiento_cont_rap_hmi)
<br>


## Clase 17 - Redes industriales

Esquema de una red industrial: <br>
<img src="imagenes\diagramas\Diagrama_comunicacion_industrial.jpg" alt="diagrama_red_industrial" width="35%">
<br>

Programa:
[comunicacion plc punto a punto: comunicacion_plc_6_3_18112026.mwp](Programas)
[comunicacion plc punto a punto: comunicacion_plc_6_18112026.mwp](Programas)

<br>
<br>
Se realiza ejercicio que consiste en comunicar dos PLCs S7-200 entre sí, y al activar %I0.0 en uno active la salida %Q0.0 del otro.
Esta es una comunicación punto a punto que utiliza el puerto 0 y comparten variables de memoria entre los PLCs.<br>

<img src="imagenes\diagramas\comunicacion_punto_a_punto.jpg" alt="comunicacion_punto_a_punto" width="35%">
<br>

Para configurar la red industrial, tener en cuenta los siguientes pasos:
<br>

Se deberán hacer 2 programas, es decir 1 programa para configurar cada PLC.
<br>

1- Programa 1: Utilizar bloque NET_EXE con timeout de 500 y asignar M30.0 y M30.1 a Ciclo y Error respectivamente.<br>
   Luego utilizar bloque MOV para asignar VB0 a QB0.<br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial1.jpg" alt="config_red_industrial1" width="65%">

<br>
   El Programa 2 será similar pero en MOV_B asignamos IN:IB0 y OUT:VB10. <br>

2- Programa 1 y 2 - En "Asistentes" se debe configurar la NET el puerto de comunicación en el que ambos PLC van a escribir y leer datos de memoria entre sí, se hace a través de "Puerto de comunicación": <br>

<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial2.jpg" alt="config_red_industrial2" width="45%">
<br>

En el asistente de configuración hay que completar las opciones con NETR y NETW. <br>
Para NETR, especifica que se leeran 2 bytes de la CPU remota, que la dirección de CPU remota es la 4 y donde se deben guardar y leer los datos.
En este caso, guardar de VB0 a VB1 y leer de VB10 a VB11. <br>

<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial3.jpg" alt="config_red_industrial3" width="65%">
<br>

Para NETW, también se leen 2 bytes de la CPU remota, direccion de CPU remota es 4, pero en este caso, leer de VB2 a VB3 y guardar de VB12 a VB13. <br>


3- Los puertos de comunicación tienen sus direcciones de CPU separadas, para uno será la dirección 3 y para otro el 4.<br>
   Se configura en Comunicacion > Puertos de comunicacion > Direccion de la CPU. <br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial4.jpg" alt="config_red_industrial4" width="65%"><br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial5.jpg" alt="config_red_industrial5" width="60%"><br>

4- Programas 1 y 2: Tienen las siguientes configuraciones y direcciones de memoria.<br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial6.jpg" alt="config_red_industrial6" width="65%"><br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\config_red_industrial7.jpg" alt="config_red_industrial7" width="65%"><br>

5- Al pulsar el switch %I0.0 se debe accionar el %Q0.0 y encender LED.<br>
<img src="imagenes\nivel_3_y_4\6-comunicacion_industrial\conexion_red_industrial.jpg" alt="conexion_red_industrial" width="65%"><br>



## Clase 18 - red profibus

### Esquematico:
<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\diagrama_red_profibus.jpeg" alt="diagrama_red_profibus" width="65%"><br>

### Armado de red: 
S7-200:
<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\s7-200.jpeg" alt="s7-200" width="55%"><br>

EM277-DP:
<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\em277-profibus-dp.jpeg" alt="em277-profibus-dp" width="55%"><br>

Conexion S7-200 con EM277-DP:
<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\s7-200_y_em277_profibus_dp.jpeg" alt="s7-200_y_em277_profibus_dp" width="55%"><br>

Configuración de Maestro (S7-300): <br>

Se debe asignar una dirección a cada dispositivo esclavo: según diagrama se asignan las direcciones 4,5 y 6 a los esclavos y la dirección 2 al maestro:

<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\config_s7-300_dir_esclavos.jpg" alt="config_s7-300_dir_esclavos" width="65%"><br>

Luego se debe asignar VB100 a cada dispositivo esclavo: <br>

<img src="imagenes\nivel_3_y_4\7-red-profibus\config_s7-300_vb100_de_esclavos.jpg" alt="config_s7-300_vb100_de_esclavos" width="65%"> <br>

Luego, según diagrama se debe asociar las direcciones de 2 bytes para entradas (I) y salida (Q) entre Maestro y Esclavo. Se asignarán desde 0 y 1 para el esclavo 4, luego 2 y 3 para esclavo 5 y para el esclavo 6 los bytes 4 y 5 según diagrama: <br>

<img src="imagenes\nivel_3_y_4\7-red-profibus\config_s7-300_esclavos_DIR_IQ_01.jpg" alt="config_s7-300_esclavos_DIR_IQ_01" width="65%"> <br>
<br>

<img src="imagenes\nivel_3_y_4\7-red-profibus\config_s7-300_esclavos_DIR_IQ_45.jpg" alt="config_s7-300_esclavos_DIR_IQ_45" width="65%"> <br>

<br>
Configuración de Esclavos (S7-200): <br>

Para el dispositivo S7-200 hay que configurar el programa en TIA Portal para hacer MOV de VB100 a QB0 y también de IB0 a VB102 según diagrama.<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\programa_s7-200_profibus.jpeg" alt="programa_s7-200_profibus" width="65%"><br>

<br>
<img src="imagenes\nivel_3_y_4\7-red-profibus\programa_s7-200_profibus.jpeg" alt="programa_s7-200_profibus" width="65%"><br>
<br>

### Prueba de funcionamiento del sistema con S7-300 y S7-200:<br>
[Video funcionamiento Profibus-DP](imagenes\nivel_3_y_4\7-red-profibus\funcionamiento_profibus_s7-300_s7-200_em277.mp4)
<br>

### Programas:
[s7-300-maestro](Programas\S7-300_clase_02122026)
[s7-200-esclavo: red prof 021226.mwp](Programas)


## Clase 19 - red profibus+ASI

ASI te permite trabajar directamente con los dispositivos de campo en lugar del PLC.
Los dispositivos con ASI se caracterizan por utilizar un cable amarillo con polaridad definida para ser conectado. Energía y datos van por el los mismos cables.
Sobre los dispositivos analógicos y digitales se puede utilizar un "ASI Interface Unit" equipo que puede describir por pantalla la dirección y perfil del dispositivo de campo. El perfil es una secuencia de 4 números que describen al dispositivo.

Utilizaremos un S7-300 como maestro, 2 S7-200 junto con EM277 como esclavos y luego el Link ASI para conectarnos a dispositivos con perfiles específicos que manejan el protocolo ASI.

<br>
Esquema:
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\esquema_profibus_asi.jpeg" alt="esquema_profibus_asi" width="65%"><br>
<br>

### Armado de red:

S7-300
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\s7-300.jpeg" alt="s7-300" width="65%"><br>
<br>

Nodo 1: S7-300 junto con S7200 y EM277:
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\s7-300_con_s7-200_em377.jpeg" alt="s7-300_con_s7-200_em377" width="65%"><br>
<br>

Nodo 2: S7200 y EM277:
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\s7-200_em377.jpeg" alt="s7-200_em377" width="65%"><br>
<br>

Nodo 3: ASI Linker y dispositivo ASI digital:
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\asi_linker.jpeg" alt="asi_linker" width="65%"><br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\dispo_asi_digital.jpeg" alt="dispo_asi_digital" width="65%"><br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\red_link_dispositivo_asi_digital.jpeg" alt="red_asi_digital" width="65%"><br>
<br>

Nodo 4: ASI Linker y dispositivo ASI analógico:
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\dispo_asi_analogico.jpeg" alt="dispo_asi_analogico" width="65%"><br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\red_link_dispositivo_asi_analogico.jpeg" alt="red_link_dispositivo_asi_analogico" width="65%"><br>
<br>

### Programas profibus + ASI:

Programa S7-300: <br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\programa_s7-300.jpeg" alt="programa_s7-300" width="65%"><br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\programa_esclavo_4_s7-200.jpeg" alt="programa_esclavo_4_s7-200" width="65%"><br>
<br>
<img src="imagenes\nivel_3_y_4\8-red-profibus+asi\programa_esclavo_5_s7-200.jpeg" alt="programa_esclavo_5_s7-200" width="65%"><br>
<br>

### Prueba de funcionamiento de red:
[Funcionamiento ASI Digital](imagenes\nivel_3_y_4\8-red-profibus+asi\prueba_asi_digital.mp4)
<br>
[Funcionamiento ASI Analogico](imagenes\nivel_3_y_4\8-red-profibus+asi\prueba_asi_analogico.mp4)

