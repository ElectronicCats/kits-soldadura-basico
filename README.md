# Kits básicos de soldadura de Electronic Cats

Elige un gato, arma el circuito y mira cómo se turnan dos LED azules para encenderse. Con estos cuatro kits puedes practicar tus primeras soldaduras y descubrir cómo hacer parpadear luces sin programar.

## Elige tu diseño

Abre la vista frontal y la trasera de tu placa para ubicar las piezas antes de soldar. Si estás en un taller, cada participante puede elegir un personaje y seguir la misma práctica.

| Diseño | Vistas de la placa | Archivos de KiCad |
| --- | --- | --- |
| **Alebrije** | [Frente](hardware/Kit_Alebrije/Kit_Alebrije-Frontal.svg) · [Reverso](hardware/Kit_Alebrije/Kit_Alebrije-Trasera.svg) | [Proyecto](hardware/Kit_Alebrije/Kit_Alebrije.kicad_pro) · [Esquema](hardware/Kit_Alebrije/Kit_Alebrije.kicad_sch) · [PCB](hardware/Kit_Alebrije/Kit_Alebrije.kicad_pcb) |
| **Esotérico** | [Frente](hardware/Kit_Esoterico/Kit_Esoterico-Frontal.svg) · [Reverso](hardware/Kit_Esoterico/Kit_Esoterico-Trasera.svg) | [Proyecto](hardware/Kit_Esoterico/Kit_Esoterico.kicad_pro) · [Esquema](hardware/Kit_Esoterico/Kit_Esoterico.kicad_sch) · [PCB](hardware/Kit_Esoterico/Kit_Esoterico.kicad_pcb) |
| **Mariachi** | [Frente](hardware/Kit_Mariachi/Kit_Mariachi-Frontal.svg) · [Reverso](hardware/Kit_Mariachi/Kit_Mariachi-Trasera.svg) | [Proyecto](hardware/Kit_Mariachi/Kit_Mariachi.kicad_pro) · [Esquema](hardware/Kit_Mariachi/Kit_Mariachi.kicad_sch) · [PCB](hardware/Kit_Mariachi/Kit_Mariachi.kicad_pcb) |
| **Robot** | [Frente](hardware/Kit_Robot/Kit_Robot-frontal.svg) · [Reverso](hardware/Kit_Robot/Kit_Robot-trasera.svg) | [Proyecto](hardware/Kit_Robot/Kit_Robot.kicad_pro) · [Esquema](hardware/Kit_Robot/Kit_Robot.kicad_sch) · [PCB](hardware/Kit_Robot/Kit_Robot.kicad_pcb) |

## Antes de soldar

Prepara un cautín, soldadura para electrónica y pinzas de corte. Compara tus piezas con la tabla, que describe el circuito de cada placa. **Si elegiste Robot, revisa las referencias de los transistores** antes de empezar.

| Referencias | Componentes |
| --- | --- |
| R1 y R4 | 2 resistencias de 330 Ω |
| R2 y R3 | 2 resistencias de 100 kΩ |
| D1 y D2 | 2 LED azules de 3 mm |
| C3 y C4 | 2 capacitores polarizados de 10 µF |
| Q1 y Q2 | 2 transistores BC547 en Alebrije, Esotérico y Mariachi |
| Q3 y Q4 | 2 transistores BC548 en Robot |
| SW2 | 1 interruptor de montaje superficial |
| BT1 | 1 portapila |

## Arma y prueba tu kit

1. Deja la pila fuera durante el armado. Si el interruptor ya viene montado, empieza por las resistencias. Si está suelto, suéldalo primero para tener espacio alrededor de sus terminales.
2. Coloca las resistencias de acuerdo con la tabla. Pueden ir en cualquier sentido.
3. Alinea la cara plana de cada transistor con el dibujo de la placa. Antes de soldar los LED y capacitores, comprueba la polaridad. La pata larga de un LED nuevo es el positivo y la franja del capacitor electrolítico marca el negativo.
4. Monta el portapila si hace falta. Revisa que la soldadura no una terminales vecinas. Coloca la pila respetando la polaridad y enciende el interruptor.

**Los dos LED deben parpadear de forma alternada.** Si ninguno enciende, revisa el contacto y la orientación de la pila. Si uno se queda fijo, retira la pila y revisa la orientación de los transistores, los LED y los capacitores.

## ¿Qué marca el ritmo?

Los dos transistores se turnan para encender los LED. Mientras uno conduce, un capacitor se carga a través de una resistencia hasta que el circuito cambia de estado. El proceso se repite del otro lado. Este circuito se llama **multivibrador astable**.

Para explorar en equipo, abran el esquema de dos personajes distintos en KiCad 10. Localicen R2, R3, C3 y C4, que determinan el ritmo del parpadeo. ¿Esperan que ambos gatos parpadeen al mismo ritmo? Enciéndanlos y cuenten los destellos de D1 durante 15 segundos para comparar.

## Comparte tu armado

¿Adaptaste el diseño para tu taller? Comparte tu versión en un [pull request](https://github.com/ElectronicCats/kits-soldadura-basico/compare) y agrega una foto del resultado. Si encuentras un error en el diseño o en esta guía, [abre un issue](https://github.com/ElectronicCats/kits-soldadura-basico/issues/new) con el nombre del kit, una foto de ambos lados y una descripción de lo que observaste.
