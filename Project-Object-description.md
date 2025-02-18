Documentation of the project object (often referred to as `dataList` in the code) created from using readProjectData, which contains the main data across MetFamily functionalities.

`dataList` is an object of class list, with length 59. The elements of that list are as follow:

|Name                                    |Class      |   Length|  Description|
|:---------------------------------------|:----------|--------:|:------------|
|dataFrameHeader                         |data.frame |    13666|
|dataFrameMS1Header                      |data.frame |       44|
|dataFrameInfos                          |data.frame |       44| Features as rows, with infos. MS1 values. |
|importParameterSet                      |list       |       18|
|numberOfPrecursors                      |integer    |        1|
|numberOfDuplicatedPrecursors            |integer    |        1|
|grouXXXps                               |character  |        2|
|columnGroupLabels                       |matrix     |        6|
|groupSampleDataFrame                    |data.frame |        4|
|metaboliteProfileColumnNames            |character  |       44|
|tagsSector                              |character  |       44|
|fragmentMasses                          |numeric    |    13622|
|fragmentFrequency                       |integer    |    13622|
|fragmentAbundance                       |numeric    |    13622|
|minimumMass                             |numeric    |        1|
|maximumMass                             |numeric    |        1|
|precursorLabels                         |character  |     2435|
|dataFrameMeasurements                   |data.frame |       13|
|meanAllMax                              |numeric    |        1|
|logFoldChangeMax                        |numeric    |        1|
|logAbsMax                               |numeric    |        1|
|colorMatrixDataFrame                    |matrix     |    31655|
|colorMapAbsoluteData                    |list       |        6|
|colorMapLogFoldChange                   |list       |        6|
|dataColumnsNameFunctionFromGroupName    |function   |        1|
|dataColumnsNameFunctionFromGroupIndex   |function   |        1|
|dataColumnsNameFunctionFromGroupNames   |function   |        1|
|groupNameFunctionFromDataColumnName     |function   |        1|
|lfcColumnNameFunctionFromString         |function   |        1|
|dataMeanColumnNameFunctionFromString    |function   |        1|
|dataColumnIndecesFunctionFromGroupIndex |function   |        1|
|dataMeanColumnNameFunctionFromName      |function   |        1|
|dataMeanColumnNameFunctionFromIndex     |function   |        1|
|lfcColumnNameFunctionFromName           |function   |        1|
|lfcColumnNameFunctionFromIndex          |function   |        1|
|groupNameFromGroupIndex                 |function   |        1|
|groupIdxFromGroupName                   |function   |        1|
|featureMatrix                           |dgCMatrix  | 33169570|
|featureIndeces                          |list       |     2435|
|featureCount                            |numeric    |     2435|
|featureIndexMatrix                      |matrix     |   211845|
|ms2_numberOfFragments                   |integer    |    13622|
|ms2_averageAbundance                    |numeric    |    13622|
|ms2_masses                              |numeric    |    13622|
|colorMapFragmentData                    |list       |        6|
|annotationColumnName                    |character  |        1|
|annotationColorsName                    |character  |        1|
|annotationColumnIndex                   |integer    |        1|
|annotationValueIgnore                   |character  |        1|
|annotationColorIgnore                   |character  |        1|
|annoArrayOfLists                        |list       |     2435|
|annoArrayIsArtifact                     |logical    |     2435|
|annoPresentAnnotationsList              |list       |        7|
|annoPresentColorsList                   |list       |        7|
|orderColumnNames                        |function   |        1|
|excludedSamples                         |function   |        1|
|includedSamples                         |function   |        1|
|includedGroups                          |function   |        1|
|excludedGroups                          |function   |        1|