In den 2010ern wurden Wiederveröffentlichungen der Fire Emblem GBA-Spiele über Nintendos Virtual Console durchgeführt. Hierbei wurden alle Spiele für die WiiU öffentlich kaufbar und Fire Emblem 8: The Sacred Stones für den 3DS durch das Botschafter-Programm verfügbar gemacht. 

Diese Seite soll irgendwann eine vollständige Dokumentation aller Unterschiede in diesen Veröffentlichungen darstellen, ist aber momentan noch unvollständig und wird fürs Erste nur rohe Hexwerte ohne genauere technische Erklärung beinhalten. Ursprünglich wurde eine Dokumentation bei (https://feuniverse.us/t/differences-between-gba-version-and-wiiu-vc-version/6364) durchgeführt, aber es wurden nur die US-Versionen von FE7 und FE8 untersucht. Wir werden alle Versionen irgendwann durchsucht haben(Momentan nur FE6).

# 3DS:
Etwas unspektakulär, aber es existieren auf der ROM-Ebene keine Unterschiede in der 3DS-Virtual Console von FE8, es sind 1:1 die GBA-Versionen des Spiels(Alle Regionalen Varianten wurden in einem Hexeditor auf Unterschiede verglichen).

# WiiU:
Im Zuge der WiiU GBA Virtual Console bekamen die Fire Emblem GBA Spiele leicht veränderte Versionen, welche theoretisch als "Revision 1" oder eine "1.1" angesehen werden könnten. Da sie den originalen GBA Versionen sehr ähnlich sind können sie problemlos durch FEBuilder-DE genau wie sie bearbeitet werden. Sie können lediglich nicht als Basisrom für die Erstellung eines .UPS-Patches verwendet werden, dafür benötigt es die originale GBA Version des jeweiligen Spiels.

## FE6:

Ab 0x3C28(Laut FEBuilder die Funktion "Delete6C"):

FE6 GBA: 80 B5 82 B0 6F 46 38 60 38 68 78 60 78 68 00 28 00 D1 06 E0 79 68 08 1C 00 F0 74 F8 38 68 FF F7 85 FF 02 B0 80 BC 01 BC 00 47<br/>
FE6 WiiU: 00 49 08 47 01 F8 7F 08 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00

0x051482:

FE6 GBA: 37<br/>
FE6 WiiU: 39

Ab 0x051484:

FE6 GBA: 28 1C 64<br/>
FE6 WiiU: 01 20 00

Ab 0x051488:

FE6 GBA: FB F7 E2 FD 28 1C 64 21 00 F0 EE F9 00 97 01 97 28 1C 50 21 14 22 10 23 FB F7 72 FC 11 4A 28 1C 64 21 FB F7 DD FB<br/>
FE6 WiiU: 08 E8 28 1C 64 21 FB F7 DF FD 28 1C 64 21 00 F0 EB F9 00 97 01 97 28 1C 50 21 14 22 10 23 FB F7 6F FC 11 4A 28 1C

Ab 0x0514AF:

FE6 GBA: 20 00 F0 BE<br/>
FE6 WiiU: 21 FB F7 DA

Ab 0x0514B4:

FE6 GBA: 28 1C<br/>
FE6 WiiU: 64 20

Ab 0x0514B8:

FE6 GBA: AD FA 0D 48 80 21 49 00 78 22 00 23 0B F0 9E F9 09 20 29 8A 08 43 28 82 34 1C 29 34 21 78 28<br/>
FE6 WiiU: BB FB 28 1C 00 F0 AA FA 0C 48 80 21 49 00 78 22 00 23 0B F0 9B F9 09 20 29 8A 08 43 28 82 34

Ab 0x0514D8:

FE6 GBA: F6 F7 92 F8 20 78 00 28 18 D1 28 1C 0A F0 38 FF 14 E0 00 00 01 1C 05 08 2F 01 00 00 20 1C FA 30 81 42 0B D0 82 22 52 00 A0 18 81 42 06 D1<br/>
FE6 WiiU: 29 34 21 78 28 1C F6 F7 8F F8 20 78 00 28 15 D1 28 1C 0A F0 35 FF 11 E0 01 1C 05 08 2F 01 00 00 82 22 52 00 A0 18 81 42 08 D1 F5 F7 DB FF

0x051508:

FE6 GBA: D0<br/>
FE6 WiiU: 27

Ab 0x05150A:

FE6 GBA: F5 F7 25 FF 30 1C B2 F7 A6 FC<br/>
FE6 WiiU: 30 1C B2 F7 A8 FC 00 20 00 E8

0x51880:

FE6 GBA: 03<br/>
FE6 WiiU: 00

0x9AB80:

FE6 GBA: 10<br/>
FE6 WiiU: 08

0x09ABCC:

FE6 GBA: 08<br/>
FE6 WiiU: 04

0x09AD00:

FE6 GBA: 10<br/>
FE6 WiiU: 08

0x11A510:

FE6 GBA: 02<br/>
FE6 WiiU: 05

0x11A514:

FE6 GBA: 02<br/>
FE6 WiiU: 05

0x11A518:

FE6 GBA: 02<br/>
FE6 WiiU: 05

0x11A51C:

FE6 GBA: 02<br/>
FE6 WiiU: 05

Ab 0x7FF800:

FE6 GBA: FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF<br/>
FE6 WiiU: 00 28 0E D0 01 68 00 29 0B D0 10 B5 04 1C 05 49 8E 46 00 F8 20 1C 04 49 8E 46 00 F8 10 BC 01 BC 00 47 70 47 2D 3D 00 08 55 3B 00 08

## FE7J:
*Kommt noch*

