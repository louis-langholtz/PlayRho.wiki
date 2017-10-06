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