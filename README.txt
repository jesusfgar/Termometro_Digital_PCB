# Sistema de Instrumentación Electrónica: Termómetro Digital Industrial

Este repositorio contiene el diseño de hardware, simulación y archivos de fabricación para un termómetro electrónico capaz de medir temperatura en el rango de **[-10 °C, 40 °C]** con una salida de voltaje proporcional de **[-1 V, 4 V]** ($10 \text{ mV/°C}$), cumpliendo con los requisitos de la asignatura Instrumentación Electrónica.

## Especificaciones Técnicas y Diseño
* **Sensor:** RTD Pt100 (Punto de operación a $15\text{ °C} \rightarrow 105.77\ \Omega$).
* **Acondicionamiento:** Puente de Wheatstone configurado para máxima sensibilidad ($K=1$) con corriente limitada a $0.1\text{ mA}$ mediante fuente de corriente constante para evitar el autocalentamiento de la Pt100.
* **Referencia de Tensión:** Suministrada mediante diodo Zener (TL431ACD) a $2.5\text{ V}$.
* **Etapa de Amplificación y Desplazamiento:** * Amplificador de instrumentación **INA128** (simulado inicialmente con AD620) con una ganancia calculada para el rango de la recta de funcionamiento.
  * Amplificador inversor (**LT1490CMS8**) para la introducción de un Offset de $1.5\text{ V}$.
  * Ganancia total del circuito: $9433.96$.

## Normalización y Componentes Reales
Para el paso del modelo idealizado a la placa física (PCB), se sustituyeron los bloques teóricos por componentes comerciales normalizados:
* **Resistencias del puente:** $100\ \Omega$ (Valor comercial aproximado para evitar configuraciones en serie y mitigar ruido).
* **Calibración:** Inclusión de potenciómetros de precisión para el ajuste iterativo de la ganancia ($100\ \Omega$ con resistencia fija de $22\ \Omega$) y del desplazamiento/offset ($1\text{ k}\Omega$ con resistencia de $2.7\text{ k}\Omega$).
* **Protección:** Condensadores de desacoplo de $100\text{ nF}$ en las líneas de alimentación de los integrados para el filtrado de ruido en alta frecuencia.

## Estructura del Repositorio
* `/diseño/multisim/`: Esquemas eléctricos y simulaciones de barrido de temperatura (*Temperature Sweep*).
* `/diseño/ultiboard/`: Layout físico de la placa de circuito impreso.
* `/fabricacion/`: Archivos industriales de salida (Gerber y mapas de taladrado NC Drill) exportados manualmente pin a pin para fabricación real.
* `/imagenes/`: Capturas del circuito, curvas de transferencia y la topología final de las pistas de cobre.

## Documentación Completa
Puedes consultar la memoria técnica completa de la práctica, que incluye los cálculos teóricos detallados, el análisis de errores comerciales y las conclusiones del proyecto en el siguiente enlace:
* [Memoria Técnica del Proyecto](./documentacion/Memoria_Tecnica_Termometro_Digital.pdf)

##Resultados Experimentales
El sistema físico fue validado en laboratorio mostrando un comportamiento lineal estable, alcanzando un error absoluto máximo del 11% en las condiciones más desfavorables del rango térmico.