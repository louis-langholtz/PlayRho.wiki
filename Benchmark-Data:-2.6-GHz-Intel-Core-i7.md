## Data since update to Benchmark code (to do 1000 ops per loop etc to increase Time and comparative sensitivity):

```sh
Run on (8 X 2600 MHz CPU s)
2017-11-13 20:46:45
-------------------------------------------------------------------------
Benchmark                                  Time           CPU Iterations
-------------------------------------------------------------------------
FloatAdd/1000                            600 ns        600 ns    1126307
FloatMul/1000                            592 ns        592 ns    1147673
FloatDiv/1000                           1986 ns       1986 ns     343762
FloatSqrt/1000                          2041 ns       2040 ns     351936
FloatSin/1000                           6694 ns       6692 ns     105891
FloatCos/1000                           7109 ns       7106 ns      91285
FloatSinCos/1000                        6986 ns       6978 ns     100611
FloatAtan2/1000                         6925 ns       6921 ns     100892
FloatHypot/1000                         3996 ns       3995 ns     175358
DoubleAdd/1000                           575 ns        575 ns    1159401
DoubleMul/1000                           593 ns        593 ns    1209169
DoubleDiv/1000                          4020 ns       4020 ns     175157
DoubleSqrt/1000                         4004 ns       4003 ns     174910
DoubleSin/1000                         11454 ns      11448 ns      59521
DoubleCos/1000                         11833 ns      11832 ns      57608
DoubleSinCos/1000                      12848 ns      12848 ns      52811
DoubleAtan2/1000                       25093 ns      25088 ns      27938
DoubleHypot/1000                        4868 ns       4867 ns     144953
AlmostEqual1/1000                       3119 ns       3117 ns     222026
AlmostEqual2/1000                       1249 ns       1249 ns     552827
DiffSignsViaSignbit/1000                 897 ns        896 ns     805227
DiffSignsViaMul/1000                     868 ns        868 ns     819864
ModuloViaTrunc/1000                     1991 ns       1991 ns     331658
ModuloViaFmod/1000                      6533 ns       6532 ns     108726
DotProduct/1000                         1036 ns       1032 ns     663262
CrossProduct/1000                        955 ns        948 ns     773917
LengthSquaredViaDotProduct/1000          942 ns        935 ns     690397
GetLengthSquared/1000                    634 ns        632 ns    1112825
GetLength/1000                          2065 ns       2063 ns     316267
UnitVectorFromVector/1000               4580 ns       4579 ns     152839
UnitVectorFromVectorAndBack/1000        4540 ns       4537 ns     155200
UnitVecFromAngle/1000                   7351 ns       7344 ns      93266
AABB2D/1000                             6301 ns       6300 ns     109764
ConstructAndAssignVC                      26 ns         26 ns   26268585
SolveVC                                   60 ns         60 ns   12005008
MaxSepBetweenAbsRectangles                77 ns         77 ns    8871203
MaxSepBetweenRel4x4                       86 ns         86 ns    8293249
MaxSepBetweenRel2_4x4                     87 ns         87 ns    8216059
MaxSepBetweenRelRectanglesNoStop          98 ns         98 ns    7201720
MaxSepBetweenRelRectangles2NoStop        100 ns        100 ns    6962542
MaxSepBetweenRelRectangles               102 ns        102 ns    6847975
MaxSepBetweenRelRectangles2              102 ns        102 ns    6785247
ManifoldForTwoSquares1                   143 ns        143 ns    4798070
ManifoldForTwoSquares2                   145 ns        145 ns    4766769
AsyncFutureDeferred                      274 ns        274 ns    2564920
AsyncFutureAsync                       21610 ns      19293 ns      36708
ThreadCreateAndDestroy                 24111 ns      18605 ns      37631
MultiThreadQD                          13942 ns       7346 ns      98785
WorldStep                                 67 ns         66 ns   10270706
WorldStepWithStatsStatic/0                79 ns         79 ns    9132420
WorldStepWithStatsStatic/1                82 ns         82 ns    8655118
WorldStepWithStatsStatic/10              111 ns        111 ns    6095384
WorldStepWithStatsStatic/100             339 ns        339 ns    1992179
WorldStepWithStatsStatic/1000           5643 ns       5643 ns     114533
WorldStepWithStatsStatic/10000         90150 ns      90142 ns       7774
DropDisks/0                               65 ns         65 ns   10901559
DropDisks/1                              966 ns        966 ns     785334
DropDisks/10                            9024 ns       9024 ns      74243
DropDisks/100                          93724 ns      93722 ns       7073
DropDisks/1000                        982572 ns     982564 ns        707
DropDisks/10000                     10322862 ns   10322389 ns         72
TumblerAdd100SquaresPlus100Steps    46438637 ns   46422733 ns         15
TumblerAdd200SquaresPlus200Steps   207257355 ns  207238000 ns          3
AddPairStressTest400/0               2929408 ns    2926643 ns        241
AddPairStressTest400/10              1311338 ns    1310838 ns        524
AddPairStressTest400/15              1424575 ns    1424359 ns        485
AddPairStressTest400/16             19623392 ns   19617636 ns         33
AddPairStressTest400/17             46306119 ns   46284333 ns         15
AddPairStressTest400/18             73807674 ns   73802222 ns          9
AddPairStressTest400/19             26703249 ns   26701962 ns         26
AddPairStressTest400/20             21688294 ns   21677903 ns         31
AddPairStressTest400/30              7171648 ns    7171011 ns         94
TilesComesToRest/12                 62321783 ns   62318909 ns         11
TilesComesToRest/20                368663703 ns  368614000 ns          2
TilesComesToRest/36               4188827956 ns 4188309000 ns          1
Program ended with exit code: 0
```

This dump includes some new benchmarking I'm trying out: `AsyncFutureDeferred`, `AsyncFutureAsync`, `ThreadCreateAndDestroy`, and `MultiThreadQD`.

Basically the output shows 13942 ns to be a minimum of delay incurred by synchronization via mutexes and condition variables. That's like the equivalent of over 6000 floating point divisions.

Presumably spin locks would be faster but waiting threads would be spinning a significant portion of their time. That might well tank performance then in other ways. I'll be looking into it though.

## Data From Commit [9cb82a5](https://github.com/louis-langholtz/PlayRho/commit/9cb82a5bcdbfeac139016c0ff49fe52dca948193) Onward

```sh
Run on (8 X 2600 MHz CPU s)
2017-10-06 10:55:54
--------------------------------------------------------------------------
Benchmark                                   Time           CPU Iterations
--------------------------------------------------------------------------
FloatAdd                                    2 ns          2 ns  327078349
FloatMult                                   2 ns          2 ns  338966636
FloatDiv                                    2 ns          2 ns  356350160
FloatAlmostEqual1                           2 ns          2 ns  347341104
FloatAlmostEqual2                           2 ns          2 ns  331114864
DifferentSignsViaSignbit                    2 ns          2 ns  366114531
DifferentSignsViaMultiplication             2 ns          2 ns  342141021
FloatPositiveDivTrunc                       3 ns          3 ns  271865776
FloatPositiveDivModf                        4 ns          4 ns  174288033
FloatPositiveFmod                           7 ns          7 ns  107866554
FloatSqrt                                   2 ns          2 ns  348974016
FloatSin                                    8 ns          8 ns   93304720
FloatCos                                    6 ns          6 ns  114731528
FloatSinCos                                 7 ns          7 ns  106943702
FloatAtan2                                  7 ns          7 ns   93400582
AABB                                        2 ns          2 ns  342759212
DotProduct                                  2 ns          2 ns  355351595
CrossProduct                                2 ns          2 ns  373612297
LengthSquaredViaDotProduct                  2 ns          2 ns  345004337
GetLengthSquared                            2 ns          2 ns  365437925
GetLength                                   2 ns          2 ns  345791715
hypot                                       4 ns          4 ns  172946263
UnitVectorFromVector                        2 ns          2 ns  340183991
UnitVectorFromVectorAndBack                 2 ns          2 ns  344381417
UnitVecFromAngle                            8 ns          8 ns   85136401
TwoRandValues                              13 ns         13 ns   54497186
FloatAddTwoRand                            13 ns         13 ns   53383768
FloatMultTwoRand                           13 ns         13 ns   53092647
FloatDivTwoRand                            13 ns         13 ns   53561864
FloatSqrtTwoRand                           14 ns         14 ns   52119786
FloatSinTwoRand                            34 ns         34 ns   20443328
FloatCosTwoRand                            34 ns         34 ns   20151192
FloatAtan2TwoRand                          27 ns         27 ns   25378686
ThreeRandValues                            19 ns         19 ns   35886946
FloatAlmostEqualThreeRand1                 21 ns         21 ns   33355729
DoubleAddTwoRand                           13 ns         13 ns   49690499
DoubleMultTwoRand                          13 ns         13 ns   51431258
DoubleDivTwoRand                           16 ns         16 ns   43607458
DoubleSqrtTwoRand                          16 ns         16 ns   42215977
DoubleSinTwoRand                           43 ns         43 ns   16010210
DoubleCosTwoRand                           43 ns         43 ns   16229099
DoubleAtan2TwoRand                         60 ns         60 ns   11848141
LengthSquaredViaDotProductTwoRand          13 ns         13 ns   53577442
GetLengthSquaredTwoRand                    13 ns         13 ns   52739834
GetLengthTwoRand                           13 ns         13 ns   53785335
hypotTwoRand                               14 ns         14 ns   50245485
UnitVectorFromVectorTwoRand                18 ns         18 ns   37860759
UnitVectorFromVectorAndBackTwoRand         17 ns         17 ns   39193948
FourRandValues                             25 ns         25 ns   27369837
DotProductFourRand                         26 ns         26 ns   26983270
CrossProductFourRand                       27 ns         27 ns   24968433
ConstructAndAssignVC                       31 ns         31 ns   22246093
SolveVC                                    41 ns         41 ns   16855042
DefaultWorldStep                           52 ns         52 ns   13615234
MaxSepBetweenAbsRectangles                 58 ns         58 ns   12027698
MaxSepBetweenRel4x4                        85 ns         85 ns    8312947
MaxSepBetweenRel2_4x4                      85 ns         85 ns    8365601
MaxSepBetweenRelRectanglesNoStop           92 ns         92 ns    7409681
MaxSepBetweenRelRectangles2NoStop          92 ns         92 ns    7181034
MaxSepBetweenRelRectangles                 96 ns         96 ns    7327848
MaxSepBetweenRelRectangles2                96 ns         96 ns    7373621
ManifoldForTwoSquares1                    130 ns        130 ns    5288807
ManifoldForTwoSquares2                    130 ns        130 ns    4988420
malloc_free_random_size                   226 ns        226 ns    2999991
random_malloc_free_100                  68614 ns      68594 ns      11846
TumblerAdd100Squares200Steps         41726668 ns   41725529 ns         17
AddPairStressTest/0                   2922759 ns    2922646 ns        237
AddPairStressTest/10                  1315100 ns    1314162 ns        537
AddPairStressTest/15                  1464151 ns    1464025 ns        473
AddPairStressTest/16                 21479481 ns   21477125 ns         32
AddPairStressTest/17                 45215525 ns   45215750 ns         16
AddPairStressTest/18                 74331938 ns   74332143 ns          7
AddPairStressTest/19                 25070886 ns   25070143 ns         28
AddPairStressTest/20                 20248769 ns   20248000 ns         34
AddPairStressTest/30                  6922205 ns    6921480 ns        102
TilesComesToRest12                   49319442 ns   49302077 ns         13
TilesComesToRest20                  343918694 ns  343914000 ns          2
TilesComesToRest36                 4089570599 ns 4089158000 ns          1
```

## Data From Commits After [9d48f3d](https://github.com/louis-langholtz/PlayRho/commit/9d48f3dfaa46094169b8130e137084478a16b6c5)

```sh
Run on (8 X 2600 MHz CPU s)
2017-10-03 11:55:01
--------------------------------------------------------------------------
Benchmark                                   Time           CPU Iterations
--------------------------------------------------------------------------
FloatAdd                                    2 ns          2 ns  327775202
FloatMult                                   2 ns          2 ns  338419292
FloatDiv                                    2 ns          2 ns  389256520
FloatAlmostEqual1                           2 ns          2 ns  341158868
FloatAlmostEqual2                           2 ns          2 ns  327148666
DifferentSignsViaSignbit                    2 ns          2 ns  376534378
DifferentSignsViaMultiplication             2 ns          2 ns  333703585
FloatSqrt                                   2 ns          2 ns  370772531
FloatSin                                    8 ns          8 ns  115403004
FloatCos                                    6 ns          6 ns  114162698
FloatSinCos                                 7 ns          7 ns   96168377
FloatAtan2                                  7 ns          7 ns   95628415
AABB                                        2 ns          2 ns  327607994
DotProduct                                  2 ns          2 ns  327808972
CrossProduct                                2 ns          2 ns  340012143
LengthSquaredViaDotProduct                  2 ns          2 ns  387496056
GetLengthSquared                            2 ns          2 ns  346714877
GetLength                                   2 ns          2 ns  379294837
hypot                                       4 ns          4 ns  169325070
UnitVectorFromVector                        2 ns          2 ns  343576831
UnitVectorFromVectorAndBack                 2 ns          2 ns  337958537
UnitVecFromAngle                            8 ns          8 ns   83961042
TwoRandValues                              13 ns         13 ns   51214141
FloatAddTwoRand                            14 ns         14 ns   48963375
FloatMultTwoRand                           14 ns         14 ns   49527367
FloatDivTwoRand                            13 ns         13 ns   51881059
FloatSqrtTwoRand                           14 ns         14 ns   49899844
FloatSinTwoRand                            36 ns         36 ns   19809770
FloatCosTwoRand                            35 ns         35 ns   20208611
FloatAtan2TwoRand                          28 ns         28 ns   25143317
ThreeRandValues                            19 ns         19 ns   35288661
FloatAlmostEqualThreeRand1                 21 ns         21 ns   31910868
DoubleAddTwoRand                           13 ns         13 ns   52865698
DoubleMultTwoRand                          13 ns         13 ns   52251284
DoubleDivTwoRand                           16 ns         16 ns   43663219
DoubleSqrtTwoRand                          16 ns         16 ns   41954102
DoubleSinTwoRand                           45 ns         45 ns   15446196
DoubleCosTwoRand                           43 ns         43 ns   16207606
DoubleAtan2TwoRand                         60 ns         60 ns   11787290
LengthSquaredViaDotProductTwoRand          13 ns         13 ns   53052006
GetLengthSquaredTwoRand                    13 ns         13 ns   51262898
GetLengthTwoRand                           13 ns         13 ns   51666617
hypotTwoRand                               14 ns         14 ns   49736044
UnitVectorFromVectorTwoRand                18 ns         18 ns   38235696
UnitVectorFromVectorAndBackTwoRand         18 ns         18 ns   38634118
FourRandValues                             26 ns         26 ns   27281833
DotProductFourRand                         26 ns         26 ns   27315687
CrossProductFourRand                       26 ns         26 ns   26726228
ConstructAndAssignVC                       31 ns         31 ns   22571544
SolveVC                                    41 ns         41 ns   16757918
MaxSepBetweenAbsRectangles                 60 ns         60 ns   12110098
MaxSepBetweenRel4x4                        84 ns         84 ns    8041356
MaxSepBetweenRel2_4x4                      87 ns         87 ns    8324414
MaxSepBetweenRelRectanglesNoStop           92 ns         92 ns    7739425
MaxSepBetweenRelRectangles2NoStop          92 ns         92 ns    7472645
MaxSepBetweenRelRectangles                 97 ns         97 ns    7165377
MaxSepBetweenRelRectangles2                96 ns         96 ns    6513931
ManifoldForTwoSquares1                    137 ns        137 ns    5268744
ManifoldForTwoSquares2                    129 ns        129 ns    5546971
malloc_free_random_size                   242 ns        242 ns    3069435
random_malloc_free_100                  56161 ns      56158 ns      12456
TumblerAdd100Squares200Steps         42207550 ns   42180875 ns         16
TilesComesToRest12                   49431563 ns   49427308 ns         13
TilesComesToRest20                  344701073 ns  344699500 ns          2
TilesComesToRest36                 4127377348 ns 4126757000 ns          1
Program ended with exit code: 0
```

## Data from commit(s) after [31c0890](https://github.com/louis-langholtz/PlayRho/commit/31c089064fd858e38ed854bb398abc213b250008):

```sh
Run on (8 X 2600 MHz CPU s)
2017-09-29 10:20:33
--------------------------------------------------------------------------
Benchmark                                   Time           CPU Iterations
--------------------------------------------------------------------------
FloatAdd                                    2 ns          2 ns  330498912
FloatMult                                   2 ns          2 ns  352011747
FloatDiv                                    2 ns          2 ns  363795111
FloatAlmostEqual1                           2 ns          2 ns  345177865
FloatAlmostEqual2                           2 ns          2 ns  342243061
DifferentSignsViaSignbit                    2 ns          2 ns  369779506
DifferentSignsViaMultiplication             2 ns          2 ns  334987534
FloatSqrt                                   2 ns          2 ns  362690542
FloatSin                                    7 ns          7 ns  106169993
FloatCos                                    6 ns          6 ns  113547885
FloatAtan2                                  7 ns          7 ns   94776463
AABB                                        2 ns          2 ns  326116834
DotProduct                                  2 ns          2 ns  345569795
CrossProduct                                2 ns          2 ns  358981723
LengthSquaredViaDotProduct                  2 ns          2 ns  341718453
GetLengthSquared                            2 ns          2 ns  347983436
GetLength                                   2 ns          2 ns  342794460
hypot                                       4 ns          4 ns  171899365
UnitVectorFromVector                        2 ns          2 ns  350966914
UnitVectorFromVectorAndBack                 2 ns          2 ns  330336707
UnitVecFromAngle                            9 ns          9 ns   81987374
TwoRandValues                              13 ns         13 ns   51868373
FloatAddTwoRand                            13 ns         13 ns   52402270
FloatMultTwoRand                           13 ns         13 ns   54164893
FloatDivTwoRand                            13 ns         13 ns   52201019
FloatSqrtTwoRand                           13 ns         13 ns   53471442
FloatSinTwoRand                            34 ns         34 ns   20580729
FloatCosTwoRand                            34 ns         34 ns   20569904
FloatAtan2TwoRand                          27 ns         27 ns   25373719
ThreeRandValues                            19 ns         19 ns   35111655
FloatAlmostEqualThreeRand1                 21 ns         21 ns   32363357
DoubleAddTwoRand                           13 ns         13 ns   54338123
DoubleMultTwoRand                          13 ns         13 ns   51393498
DoubleDivTwoRand                           16 ns         16 ns   41824254
DoubleSqrtTwoRand                          16 ns         16 ns   42307576
DoubleSinTwoRand                           43 ns         43 ns   16201079
DoubleCosTwoRand                           43 ns         43 ns   16096320
DoubleAtan2TwoRand                         63 ns         63 ns   11147384
LengthSquaredViaDotProductTwoRand          13 ns         13 ns   50648298
GetLengthSquaredTwoRand                    13 ns         13 ns   53703221
GetLengthTwoRand                           13 ns         13 ns   52580185
hypotTwoRand                               14 ns         14 ns   51035287
UnitVectorFromVectorTwoRand                18 ns         18 ns   38992001
UnitVectorFromVectorAndBackTwoRand         18 ns         18 ns   38305161
FourRandValues                             25 ns         25 ns   27401228
DotProductFourRand                         26 ns         26 ns   27014406
CrossProductFourRand                       26 ns         26 ns   26520275
ConstructAndAssignVC                       31 ns         31 ns   22693895
SolveVC                                    42 ns         41 ns   16630752
MaxSepBetweenAbsRectangles                 62 ns         62 ns   11212558
MaxSepBetweenRel4x4                        75 ns         75 ns    9509061
MaxSepBetweenRel2_4x4                      74 ns         74 ns    9519535
MaxSepBetweenRelRectanglesNoStop           92 ns         92 ns    7637752
MaxSepBetweenRelRectangles2NoStop          93 ns         93 ns    7434549
MaxSepBetweenRelRectangles                 97 ns         97 ns    7321869
MaxSepBetweenRelRectangles2                98 ns         98 ns    7262692
ManifoldForTwoSquares1                    125 ns        125 ns    5393411
ManifoldForTwoSquares2                    121 ns        121 ns    5813374
malloc_free_random_size                   232 ns        232 ns    3142946
random_malloc_free_100                  66334 ns      66280 ns       8739
TilesComesToRest12                   50247628 ns   50212538 ns         13
TilesComesToRest20                  344614178 ns  344206500 ns          2
TilesComesToRest36                 4167957522 ns 4164765000 ns          1
Program ended with exit code: 0
```

## Data from around commit [0599bd9](https://github.com/louis-langholtz/PlayRho/commit/0599bd94af33656a9af07f7393a34f88397c2c0a#diff-fa5aebaa583953177281a9822e1ea337):

```sh
Run on (8 X 2600 MHz CPU s)
2017-08-08 20:51:19
--------------------------------------------------------------------------
Benchmark                                   Time           CPU Iterations
--------------------------------------------------------------------------
FloatAdd                                    2 ns          2 ns  368982294
FloatMult                                   2 ns          2 ns  366233291
FloatDiv                                    2 ns          2 ns  358505544
FloatSqrt                                   2 ns          2 ns  382018915
FloatSin                                    7 ns          7 ns  113156916
FloatCos                                    6 ns          6 ns  110023105
FloatAtan2                                  7 ns          7 ns   99072960
DotProduct                                  2 ns          2 ns  373072680
CrossProduct                                2 ns          2 ns  363119508
LengthSquaredViaDotProduct                  2 ns          2 ns  351751724
GetLengthSquared                            2 ns          2 ns  379617779
GetLength                                   2 ns          2 ns  384497078
hypot                                       4 ns          4 ns  175868792
UnitVectorFromVector                        2 ns          2 ns  294130005
UnitVectorFromVectorAndBack                 2 ns          2 ns  297693724
UnitVecFromAngle                            8 ns          8 ns   80838877
TwoRandValues                              13 ns         13 ns   54730686
FloatAddTwoRand                            13 ns         13 ns   54026102
FloatMultTwoRand                           13 ns         13 ns   53356505
FloatDivTwoRand                            13 ns         13 ns   53571702
FloatSqrtTwoRand                           13 ns         13 ns   53826280
FloatSinTwoRand                            36 ns         36 ns   18716828
FloatCosTwoRand                            35 ns         35 ns   20197240
FloatAtan2TwoRand                          28 ns         28 ns   25564146
DoubleAddTwoRand                           14 ns         14 ns   53771288
DoubleMultTwoRand                          14 ns         14 ns   51642604
DoubleDivTwoRand                           18 ns         17 ns   40536706
DoubleSqrtTwoRand                          18 ns         18 ns   38975718
DoubleSinTwoRand                           49 ns         49 ns   14750226
DoubleCosTwoRand                           48 ns         48 ns   14213313
DoubleAtan2TwoRand                         69 ns         69 ns   10425199
LengthSquaredViaDotProductTwoRand          14 ns         14 ns   50312657
GetLengthSquaredTwoRand                    15 ns         15 ns   48167237
GetLengthTwoRand                           14 ns         14 ns   50834780
hypotTwoRand                               15 ns         15 ns   44679900
UnitVectorFromVectorTwoRand                17 ns         17 ns   43387444
UnitVectorFromVectorAndBackTwoRand         17 ns         17 ns   41706884
FourRandValues                             28 ns         28 ns   24096717
DotProductFourRand                         29 ns         29 ns   24427097
CrossProductFourRand                       29 ns         29 ns   24291133
ConstructAndAssignVC                       33 ns         33 ns   20916126
SolveVC                                    44 ns         44 ns   15413987
MaxSepBetweenAbsRectangles                 74 ns         74 ns    9816020
MaxSepBetweenRel4x4                        80 ns         80 ns    8796069
MaxSepBetweenRel2_4x4                      82 ns         82 ns    8408913
MaxSepBetweenRelRectanglesNoStop          104 ns        104 ns    6918432
MaxSepBetweenRelRectangles2NoStop         103 ns        103 ns    6850119
MaxSepBetweenRelRectangles                104 ns        104 ns    6884275
MaxSepBetweenRelRectangles2               100 ns        100 ns    7195058
ManifoldForTwoSquares1                    156 ns        155 ns    4617475
ManifoldForTwoSquares2                    157 ns        157 ns    4675863
TilesComesToRest12                   57637128 ns   57506769 ns         13
TilesComesToRest20                  375657450 ns  375055500 ns          2
TilesComesToRest36                 3974857636 ns 3973611000 ns          1
Program ended with exit code: 0
```