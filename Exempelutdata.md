Innehållet i `program.py`:

    from lyftplan import *

    pass_a = [
    Line(kb_bred, "Långsam ned",                [(30,3), (40,3),(40,3),(40,3),(40,3),(40,3),(40,3),(40,3)]),
    Line(kb, "Fokus: hastighet, fulldjup",      [(50,2), (52.5,2), (55,2), (57.5, 2), (60,2), (65,1), (65,1), (65,1), (65,1), (65,1), (70,1), (70,1), (50,5)]),
    Line(rygg_hangande_rodd, "",                [(5,), (5,)]),
    Line(rygg_latsdrag, "Lätt: kontakt & pymp", [(10,), (10,)]),
    Line(bp, "",                                [(40,5), (50,5), (60,1), (62.5,1), (62.5,1), (62.5,1)]),
    Line(bp_pinpress, "",                       [(45,5), (47.5,5), (55,2), (55,2), (55,2), (55,2), (55,2)]),
    Line(rygg_tryndrag, "Tungt",                [(20,), (15,), (10,)]),
    Line(ml_klotsving, "",                      [(16,20), (16,20)]),
    Line(ml_sumo, "",                           [(50,5), (60,5), (70,5), (80,3), (85,2), (90,1), (85,2), (85,2)]),
    Line(ml_klotsving, "",                      [(20,10), (24,8)]),
    Line(rygg_lyft, "Tungt",                    [(10,0), (5,10), (10,10), (10,10), (10,10), (10,10)])
    ]

    print_lines(pass_a)

Körning av `program.py`:

    KB  : Knäböj (bredböj)               : 30x3, 40x3, 40x3, 40x3, 40x3, 40x3, 40x3, 40x3
    Långsam ned

    KB  : Knäböj (tävling)               : 50x2, 52.5x2, 55x2, 57.5x2, 60x2, 65x1, 65x1, 65x1, 65x1, 65x1, 70x1, 70x1, 50x5
    Fokus: hastighet, fulldjup
  
    Rygg: Ryggövningar (hängande rodd)   : 5, 5
    Rygg: Ryggövningar (latsdrag)        : 10, 10
    Lätt: kontakt & pymp

    BP  : Bänkpress (tävling)            : 40x5, 50x5, 60x1, 62.5x1, 62.5x1, 62.5x1
    BP  : Bänkpress (pinpress)           : 45x5, 47.5x5, 55x2, 55x2, 55x2, 55x2, 55x2
    Rygg: Ryggövningar (tryndrag)        : 20, 15, 10
    Tungt

    ML  : Marklyft (klotsving)           : 16x20, 16x20
    ML  : Marklyft (sumo)                : 50x5, 60x5, 70x5, 80x3, 85x2, 90x1, 85x2, 85x2
    ML  : Marklyft (klotsving)           : 20x10, 24x8
    Rygg: Ryggövningar (rygglyft)        : 10x0, 5x10, 10x10, 10x10, 10x10, 10x10
    Tungt
