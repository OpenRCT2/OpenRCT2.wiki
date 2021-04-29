RCT1 has a table of ride types and vehicle types. If a ride types has multiple types of vehicles, the used vehicle can be looked up in the vehicle type table. Many ride types cannot have vehicles, like shops.

## Rides
Rides start from address 19885C and are allocated as follows (see also http://tid.rctspace.com/Sv4/Menutables.html#Ridesmenu )

The DAT name is given when the ride type has no vehicles, and also when it technically has vehicles, but only one type (in which case the DAT name is put between brackets).
index | Name                                    | DAT name  | Remarks
----- | ----                                    | --------  | -------
0     | Wooden Roller Coaster                   |           |
1     | Standup Coaster                         | (TOGST)   |
2     | Suspended Coaster                       |           |
3     | Inverted coaster                        |           |
4     | Steel mini RC (junior RC)               |           |
5     | Miniature railway                       |           |
6     | Monorail                                |           |
7     | Suspended single rail RC                |           |
8     | Boat hire                               |           |
9     | Wooden wild mouse                       |           |
10    | Single rail coaster (Steeplechase)      |           |
11    | Car ride                                |           |
12    | Launched freefall                       | (SSC1)    |
13    | Bobsled coaster                         | (BOB1)    |
14    | Observation tower                       | (OBS1)    |
15    | Steel coaster (Looping RC)              |           |
16    | Water slide (dinghy slide)              | (DING1)   |
17    | Mine train coaster                      | (AMT1)    |
18    | Chairlift                               |           |
19    | Steel corkscrew                         |           |
20    | Hedge maze                              | HMAZE     |
21    | Spiral slide                            | (HSKELT)  |
22    | Go karts                                | (KART1)   |
23    | Log flume                               | (LFB1)    |
24    | River rapids                            | (RAPBOAT) |
25    | Dodgems                                 | (DODG1)   |
26    | Swinging ship                           | (SWSH1)   |
27    | Swinging inverter ship                  | (SWSH2)   |
28    | Ice-cream stall                         | ICECR1    |
29    | Chip shop                               | CHPSH     |
30    | Drinks stall                            | DRNKS     |
31    | Candyfloss stall                        | CNDYF     |
32    | Burger bar                              | BURGB     |
33    | Merry-go-round                          | (MGR1)    |
34    | Balloon stall                           | BALLN     |
35    | Information kiosk                       | INFOK     |
36    | Toilets                                 | TLT1      |
37    | Ferris wheel                            | (FWH1)    |
38    | Motion simulator                        | (SIMPOD)  |
39    | 3D cinema                               | (C3D)     |
40    | Top spin                                | (TOPSP1)  |
41    | Space rings                             | (SRINGS)  |
42    | Reverse Freefall Coaster                | (REVF1)   |
43    | Souvenir stall                          | SOUVS     |
44    | Vertical coaster                        | (BMVD)    |
45    | Pizza stall                             | PIZZS     |
46    | Twist                                   | (TWIST1)  |
47    | Haunted house                           | (HHBUILD) |
48    | Popcorn stall                           | POPCS     |
49    | Circus show                             | (CIRCUS1) |
50    | Ghost train                             | (GTC)     |
51    | Steel twister coaster                   |           |
52    | Wooden twister coaster                  | (MFT)     |
53    | Side friction coaster                   | (SFRIC1)  |
54    | Steel mouse coaster                     |           |
55    | Hot dog stall                           | HOTDS     |
56    | Tentacle stand                          | SQDST     |
57    | Hat stall                               | HATST     |
58    | Toffee apple stall                      | TOFFS     |
59    | Virginia reel                           | (VREEL)   |
60    | Splash boats                            | (SPBOAT)  |
61    | Monorail bicycles                       | (MONBK)   |
62    | Flying coaster                          | (VEKST)   | Confusingly, this is called Lay-down RC in RCT2. It has no relation to the RCT2 Flying RC.
63    | Suspended monorail                      | (SMONO)   |
64    | unused                                  |           |
65    | Wooden reverser RC                      | (REVCAR)  |
66    | Heartline twister                       |           |
67    | Mini golf                               | (GOLF1)   |
68    | unused                                  |           |
69    | Roto-drop                               | (GDROP1)  |
70    | Flying saucers                          | (FSAUC)   |
71    | Crooked house                           | (CHBUILD) |
72    | Helicycles                              | (HELICAR) |
73    | Suspended looping (Compact Inverted RC) |           |
74    | Water coaster                           | (CSTBOAT) |
75    | Air powered vertical                    | (THCAR)   |
76    | Inverted wild mouse (Inverted hairpin?) | (IVMC1)   |
77    | Jet skis                                | (JSKI)    |
78    | T-shirt stall                           | TSHRT     |
79    | River rafts                             | (RFTBOAT) |
80    | Doughnut shop                           | DOUGH     |
81    | Enterprise                              | (ENTERP)  |
82    | Coffee shop                             | COFFS     |
83    | Fried chicken                           | CHCKS     |
84    | Lemonade stall                          | LEMST     |
85    | unused                                  |           |
86    | unused                                  |           |
87    | unused                                  |           |

## Vehicles
The vehicle types table starts at 19887C and its entries are allocated as follows:
(DAT names between brackets denote no direct equivalents, in which case the closest match is specified.)
index | Name                                             | DAT name | Remarks
----- | ----                                             | -------- | -------
0     | Steel Roller Coaster Train                       | SCHT1    | Modified design
1     | Steel Roller Coaster Train (facing backwards)    | (SCHT1)  |
2     | Wooden Roller Coaster Train                      | PTCT1    |
3     | Inverted Coaster Train                           | (SLCT)   | Not the same coaster type!
4     | Suspended Swinging Cars                          | ARRSW1   |
5     | 'Ladybird' Cars                                  | ZLDB     |
6     | Stand-Up Roller Coaster Cars                     | TOGST    |
7     | Spinning Cars                                    | (WMSPIN) | Not the same coaster type!
8     | Single-Person Swinging Chairs                    | BATFL    | RCT2's version has place for two!
9     | Swan Pedal-Boats                                 | SWANS    |
10    | Large Monorail Train                             | MONO1    |
11    | Canoes                                           | CBOAT    |
12    | Rowing Boats                                     | RBOAT    |
13    | Steam Train                                      | NRL      |
14    | Mouse Cars                                       | WMOUSE   |
15    | Bumper Boats                                     | BBOAT    |
16    | Wooden Roller Coaster Train (backwards)          | (PTCT1)  |
17    | 'Rocket' Cars                                    | (RCKC)   | Not the same coaster type, but otherwise equivalent
18    | Horses                                           | STEEP1   |
19    | Sportscars                                       | SPCAR    |
20    | Lying-Down Swinging Cars                         | SKYTR    |
21    | Mine Cars                                        | WMMINE   |
22    | Suspended Swinging Airplane Cars                 | ARRSW2   |
23    | Small Monorail Cars                              | MONO2    |
24    | Water Tricycles                                  | TRIKE    |
25    | Launched Freefall car                            | SSC1     |
26    | Bobsleigh Cars                                   | BOB1     |
27    | Dinghies                                         | DING1    |
28    | Rotating Cabin                                   | OBS1     |
29    | Mine Train                                       | AMT1     |
30    | Chairlift Cars                                   | CLIFT1   |
31    | Corkscrew Roller Coaster Train                   | ARRT1    |
32    | Motorbikes                                       | STEEP2   |
33    | Racing Cars                                      | RCR      |
34    | Trucks                                           | TRUCK1   |
35    | Go Karts                                         | KART1    |
36    | Rapids Boats                                     | RAPBOAT  |
37    | Log Flume Boats                                  | LFB1     |
38    | Dodgems                                          | DODG1    |
39    | Swinging Ship                                    | SWSH1    |
40    | Swinging Inverter Ship                           | SWSH2    |
41    | Carousel                                         | MGR1     |
42    | Ferris Wheel                                     | FWH1     |
43    | Simulator Pod                                    | SIMPOD   |
44    | Cinema Building                                  | C3D      |
45    | Top-spin Car                                     | TOPSP1   |
46    | Space Rings                                      | SRINGS   |
47    | Reverse Freefall RC car                          | REVF1    |
48    | Vertical Roller Coaster Cars                     | BMVD     |
49    | 'Cat' Cars                                       | CTCAR    |
50    | Twist Arms and Cars                              | TWIST1   |
51    | Haunted House Building                           | HHBUILD  |
52    | 'Log' Cars                                       | ZLOG     |
53    | Circus Tent                                      | CIRCUS1  |
54    | Ghost Train Cars                                 | GTC      |
55    | Steel Twister Roller Coaster Train               | BMSD     |
56    | Wood Twister Roller Coaster Train                | MFT      |
57    | Wooden Side-Friction Cars                        | SFRIC1   |
58    | Vintage Cars                                     | VCR      |
59    | Steam Train (Covered Cars)                       | NRL2     |
60    | Steel Twister Roller Coaster Train (Stand-up)    | BMSU     |
61    | Floorless Steel Twister Roller Coaster Train     | BMFL     |
62    | Steel Mouse Cars                                 | SMC1     |
63    | Chairlift Cars (Alternative)                     | CLIFT2   |
64    | Suspended Monorail Train                         | SMONO    |
65    | Helicopter Cars                                  | HELICAR  |
66    | Virginia Reel Tubs                               | VREEL    |
67    | Reverser Cars                                    | REVCAR   |
68    | Golfers                                          | GOLF1    |
69    | River Ride Boats                                 | SPBOAT   |
70    | Flying Roller Coaster Train                      | VEKST    | 'Lay-down RC train' in RCT2 terminology. (Also see the Rides table.)
71    | Steel Twister Roller Coaster Train (Non-Looping) | BMRB     | 'Wide cars' for hyper-twister in RCT2|
72    | Heartline Twister Cars                           | UTCAR    |
73    | Heartline Twister Cars (Reversed)                | UTCARR   |
74    | (reserved)                                       |          |
75    | Rotodrop/Freefall Car                            | GDROP1   |
76    | Flying Saucers                                   | FSAUC    |
77    | Crooked House Building                           | CHBUILD  |
78    | Bicycles                                         | MONBK    |
79    | Hypercoaster train                               | ARRT2    |
80    | 4-across inverted coaster train                  | NEMT     |
81    | Water coaster boats                              | CSTBOAT  |
82    | Face-off cars                                    | SLCFO    |
83    | Jet Skis                                         | JSKI     |
84    | Raft boats                                       | RFTBOAT  |
85    | American style steam train                       | AML1     |
86    | Air powered coaster train                        | THCAR    |
87    | Suspended Wild Mouse Cars                        | IVMC1    |
88    | Enterprise Wheel                                 | ENTERP   |
