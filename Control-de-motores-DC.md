El control de la velocidad del motor de corriente continua es una de las características más útiles del motor [Moverica](https://www.moverica.com/control-electronica/dc). Al controlar la velocidad del motor, puede variar la velocidad del motor de acuerdo con los requisitos y puede obtener el funcionamiento requerido.

El mecanismo de control de velocidad es aplicable en muchos casos como el control del movimiento de vehículos robóticos, el movimiento de motores en fábricas de papel y el movimiento de motores en ascensores donde se utilizan diferentes tipos de motores de corriente continua.

## Principio de funcionamiento del motor de corriente continua
Un simple motor de corriente continua funciona según el principio de que cuando se coloca un conductor portador de corriente en un campo magnético, éste experimenta una fuerza mecánica. En un práctico motor de corriente continua, la armadura es la corriente que transporta el conductor, y el campo proporciona campo magnético.

Cuando el conductor (armadura) es alimentado con corriente, produce su propio flujo magnético. El flujo magnético se suma al flujo magnético debido a los devanados de campo en una dirección, o cancela el flujo magnético debido a los devanados de campo. La acumulación de flujo magnético en una dirección en comparación con la otra ejerce una fuerza sobre el conductor y, por lo tanto, comienza a girar.

De acuerdo con la ley de Faraday de inducción electromagnética, la acción rotativa del conductor produce un CEM. Este CEM, según la ley de Lenz, tiende a oponerse a la causa, es decir, la tensión suministrada. Así, un motor de corriente continua tiene una característica muy especial de ajustar su par en caso de carga variable debido al EMF trasero.

Esto implica tres cosas:

La velocidad del motor es directamente proporcional a la tensión de alimentación.
La velocidad del motor es inversamente proporcional a la caída de tensión de la armadura.
La velocidad del motor es inversamente proporcional al flujo debido a los resultados de campo.
Por lo tanto, la velocidad de un motor de corriente continua se puede controlar de tres maneras:

Variando la tensión de alimentación
Variando el flujo, y variando la corriente a través del devanado de campo
Variando el voltaje de la armadura, y variando la resistencia de la armadura

### Método de control de voltaje
![](https://www.elprocus.com/wp-content/uploads/2014/03/55.jpg)
Ambos métodos mencionados anteriormente no pueden proporcionar control de velocidad en el rango deseado. Además, el método de control de flujo puede afectar la conmutación, mientras que el método de control de armadura implica una gran pérdida de potencia debido a su uso de resistencia en serie con la armadura. Por lo tanto, a menudo es deseable un método diferente, el que controla la tensión de alimentación para controlar la velocidad del motor.

En este método, el devanado de campo recibe una tensión fija, y la armadura recibe una tensión variable.
Una de estas técnicas de control de voltaje involucra el uso de un mecanismo de interruptor para proporcionar un voltaje variable a la armadura, y la otra utiliza un generador impulsado por motor de CA para proporcionar voltaje variable a la armadura (el Sistema Ward-Leonard).

Aparte de estas dos técnicas, la más utilizada es la modulación de ancho de pulso para lograr el control de velocidad de un motor de corriente continua. El PWM implica la aplicación de pulsos de ancho variable al conductor del motor para controlar el voltaje aplicado al motor. Este método resulta muy eficiente ya que la pérdida de potencia se mantiene al mínimo y no requiere el uso de ningún equipo complejo.

