Arduino Augmented Reality Smart Glasses — Multimeter
Lentes de realidad aumentada que muestran en tiempo real las lecturas de un multímetro Bluetooth directamente en tu campo de visión. Sin cables, sin apartar la vista del trabajo.

¿Cómo funciona?
El multímetro Steren MUL-115 usa Bluetooth 4.0 (BLE) — un protocolo incompatible con el módulo HC-05, que habla Bluetooth clásico 2.0. Para resolver esto construí una app intermedia en MIT App Inventor que actúa como puente:
MUL-115 (BLE) → App Android → HC-05 (BT 2.0) → Arduino Nano → OLED
La app recibe los datos crudos del multímetro, los reenvía al HC-05, y el Arduino los decodifica y los muestra en la pantalla OLED con efecto espejo e invertidos para que al reflejarse en el visor se vean correctamente.

El reto más difícil
El multímetro no envía texto legible — manda paquetes binarios de 14 bytes en formato del chip FS9721-LP3. Cada byte representa segmentos de display de 7 segmentos. Para decodificarlos correctamente tuve que:

Capturar los bytes raw en el Monitor Serial
Medir valores conocidos con el multímetro (4.16V, 8.82V, etc.)
Comparar los bytes recibidos con los dígitos esperados
Construir el mapa de segmentos carácter por carácter hasta dar con el patrón exacto

Un proceso que parecía imposible al inicio pero que con paciencia y las herramientas correctas resultó muy satisfactorio.

Apoyo con IA
Gran parte del desarrollo de este proyecto — desde identificar el protocolo BLE del multímetro hasta depurar los bloques de App Inventor y construir el mapa de segmentos — se hizo con el apoyo de Claude (claude.ai).
La IA fue fundamental para:

Identificar por qué el HC-05 no podía conectarse directamente al multímetro
Diseñar la arquitectura de la app puente en App Inventor
Depurar errores de bloques que no encajaban
Construir y corregir el decodificador de bytes del FS9721-LP3
Explicar conceptos de óptica para entender el funcionamiento de la lente

Lo que hubiera tomado semanas de investigación se resolvió en días. Si vas a replicar este proyecto, usar IA como asistente técnico te ahorrará muchísimo tiempo.

Componentes
Todos los componentes electrónicos fueron comprados en AliExpress para mantener el costo bajo:
ComponenteDescripciónArduino NanoMicrocontrolador principalHC-05Módulo Bluetooth clásico 2.0OLED SSD1306 64x48 0.66"Pantalla I2CLente biconvexa D31mm FL70mmÓptica del visor (acrílico PMMA)Espejo acrílico autoadhesivo 2mmReflector a 45°Batería LiPo 3.7V 850mAhAlimentaciónMódulo cargador LiPoCarga de batería

La lente recomendada es la biconvexa acrílica de 31mm de diámetro y 70mm de distancia focal. El acrílico es fácil de cortar. Compra 2 por si acaso.


Archivos STL y créditos
El diseño de la carcasa no es mío. Todos los derechos del archivo STL y la inspiración original del proyecto pertenecen a Alain Mauer:

🔗 https://hackaday.io/project/12211-arduino-glasses-a-hmd-for-multimeter

Puedes encontrar los archivos STL para imprimir en 3D en su perfil de Hackaday. Si usas su diseño, menciona al autor y agrega el link a su página. Es lo mínimo cuando se trabaja con open source.
La carcasa fue impresa en ABS. En mi caso la batería quedó fuera del visor porque no cabía con todos los componentes adentro — se recomienda probar el montaje antes de cerrar definitivamente.

Software

App Android: construida en MIT App Inventor — no se distribuye como APK, la idea es que la construyas tú siguiendo el tutorial.
Código Arduino: multimetro_oled.ino — incluido en este repositorio.


Notas importantes

Prueba y verifica todo el funcionamiento antes de hacer el montaje final
El GPS del celular debe estar encendido para que el escaneo BLE funcione en Android
Si tu Arduino Nano es un clon chino, selecciona ATmega328P (Old Bootloader) al cargar el código
Desconecta el HC-05 siempre antes de cargar código al Arduino


Licencia
El código de este proyecto es libre para uso personal y educativo.
El diseño de la carcasa (STL) pertenece a Alain Mauer — respeta sus términos de uso.
