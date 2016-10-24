# [Main board circuit diagram](https://github.com/polovik/asa/blob/master/schematic/for_wiki/main_board.sch.png)

![Main board circuit diagram](https://github.com/polovik/asa/blob/master/schematic/for_wiki/main_board.sch.png)
The diagram may be divided on 3 blocks:
* input buffer with amplifying (based on U1A) - used for amplify signal from LineOut port on PC's audio card
* input signal presence checker (based on U1B) - for visualization presence of signal from LineOut port
* output buffers with voltage reducing (based on U1C and U1D) - used for detecting influence of testing signal on checked components.

RV1 potentiometer allows to adjust testing signal's amplitude - almost to power voltage.

RV2 potentiometer also allows to adjust amplify factor, but for display presence of any signal on LineOut.

RV3 and RV4 potentiometer's reduce measured voltage according to LineIn port specification.

Diodes D3-D6 are used for protect LineIn port from incorrect adjustment.

# [Power supply circuit diagram](https://github.com/polovik/asa/blob/master/schematic/for_wiki/power_supply.png)

[[https://github.com/polovik/asa/blob/master/schematic/for_wiki/power_supply.png|alt=Power supply circuit diagram]]
This circuit diagram is obvious. I've assembled it just for fun.

P.S. There are present some kind of Soviet's components - it unnecessary to use the same. The circuit isn't required particular components.