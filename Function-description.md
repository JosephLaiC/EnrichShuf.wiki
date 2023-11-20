# **InputDATA.R**

## FactorElementCorrelate

Input factors and associate them with elements. The output data.frame contains information about factors and their nearest elements with the distance.

| Parameter | Description |
| --- | --- |
| factor | Input the factor data.frame or the path to the bed file. |
| element | Input the element data.frame or the path to bed file. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| tag | If a character is assigned, the tag information will be outputted in the final table column. |
| outloc | The location of the output file. |

## FactorShufCorrelate

The input factors are shuffled and associated with elements. The output data.frame contains information about the random shuffle factors and their nearest elements with the distance.

| Parameter | Description |
| --- | --- |
| factor | Input the factor data.frame or the path to the bed file. |
| element | Input the element data.frame or the path to bed file. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| tag | If a character is assigned, the tag information will be outputted in the final table column. |
| outloc | The location of the output file. |
| genome | This parameter specifies the data or file path containing the names and sizes of chromosomes or contigs. Each name-size pair should be listed on a separate line and delimited by a tab. |
| incl | The interval information to include the input regions. |
| excl | The interval information to exclude the input regions. |
| seed | A number used to initialize the random character generator in R, ensuring consistent results. |

## CountCorrelation

Input the data processed by `RegionAnnoFromData` and tally the occurrences for each condition (e.g., intersections or specific distance ranges).

| Parameter | Description |
| --- | --- |
| data | Input data.frame or compressed/uncompressed file. Data should be in the format outputted by RegionAnnoFromData . It contain the information of: <br> column 1: Name of the interval for the input factor. <br> column 2: Name of the interval for the input element. <br> column 3: Relative position information of factors with respect to the nearest element. <br> column 4: Distance from the factors to the nearest element. |
| intersect | If set to TRUE, the output result will place the number of intersecting peaks (where column 4's "distance" is equal to 0) in the first row. |
| condition | A list of two numbers separated by a hyphen ("-"). Input the annotated data and tally the occurrences for each condition (e.g., intersections or specific distance ranges). |

## BinsDefine

Given the input of bin size, minimum, and maximum values, generate intervals from the minimum to the maximum in specified bin increments. This string could be used in counting the occurrences of factors with associated elements.

| Parameter | Description |
| --- | --- |
| bin | Interval size of each window. |
| min | Minimum number of conditions. |
| max | Maximum number of conditions |
| type | Could be specify: <br> "continue" - Output a string of intervals with the range of distances between 0 and a series of consecutive numbers. <br> ”eachBin”- Output a string of intervals based on specified bin sizes, dividing the range of distances into equal segments. |

## CountCorrelationByBin

Input the data processed by `RegionAnnoFromData` and tally the occurrences for each condition (e.g., intersections or specific distance ranges) build by `BinsDefine`. 

| Parameter | Description |
| --- | --- |
| data | Input data.frame or compressed/uncompressed file. Data should be in the format outputted by RegionAnnoFromData . It contain the information of: <br> column 1: Name of the interval for the input factor. <br> column 2: Name of the interval for the input element. <br> column 3: Relative position information of factors with respect to the nearest element. <br> column 4: Distance from the factors to the nearest element. |
| intersect | If set to TRUE, the output result will place the number of intersecting peaks (where column 4's "distance" is equal to 0) in the first row. |
| bin | Interval size of each window. |
| min | Minimum number of conditions. |
| max | Maximum number of conditions |
| count.type | Could be specify: <br> "continue" - Output a string of intervals with the range of distances between 0 and a series of consecutive numbers. <br> ”eachBin”- Output a string of intervals based on specified bin sizes, dividing the range of distances into equal segments. |

## ObsExpObj

Create an object that integrates both the observed and expected data by merging the `FactorElementCorrelate` , `FactorShufCorrelate`  and `CountCorrelation` components.

| Parameter | Description |
| --- | --- |
| factor | Input the factor data.frame or the path to the bed file. |
| element | Input the element data.frame or the path to bed file. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| tag | If a character is assigned, the tag information will be outputted in the final table column. |
| outloc | The location of the output file. |
| genome | This parameter specifies the data or file path containing the names and sizes of chromosomes or contigs. Each name-size pair should be listed on a separate line and delimited by a tab. |
| incl | The interval information to include the input regions. |
| excl | The interval information to exclude the input regions. |
| random.n | Times of randomization. |
| intersect | If set to TRUE, the output result will place the number of intersecting peaks (where column 4's "distance" is equal to 0) in the first row. |
| condition | A list of two numbers separated by a hyphen ("-"). Input the annotated data and tally the occurrences for each condition (e.g., intersections or specific distance ranges). |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |

## ObsExpObjEachBin

Create an object that integrates both the observed and expected data by merging the `FactorElementCorrelate` , `FactorShufCorrelate`  and `CountCorrelationByBin` components.

| Parameter | Description |
| --- | --- |
| factor | Input the factor data.frame or the path to the bed file. |
| element | Input the element data.frame or the path to bed file. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| tag | If a character is assigned, the tag information will be outputted in the final table column. |
| outloc | The location of the output file. |
| genome | This parameter specifies the data or file path containing the names and sizes of chromosomes or contigs. Each name-size pair should be listed on a separate line and delimited by a tab. |
| incl | The interval information to include the input regions. |
| excl | The interval information to exclude the input regions. |
| random.n | Times of randomization. |
| intersect | If set to TRUE, the output result will place the number of intersecting peaks (where column 4's "distance" is equal to 0) in the first row. |
| bin | Interval size of each window. |
| min | Minimum number of conditions. |
| max | Maximum number of conditions |
| count.type | Could be specify: <br> "continue" - Output a string of intervals with the range of distances between 0 and a series of consecutive numbers. <br> ”eachBin”- Output a string of intervals based on specified bin sizes, dividing the range of distances into equal segments. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |  

# **Stat.R**

## ObsExpSTATbyName

Calculate the p-value by comparing the observed value to an empirical model constructed from expected values with specific range of distances (condition).

| Parameter | Description |
| --- | --- |
| data (object) | The input object contained the information of observed and expected number. |
| name (condition) | A character used to extract a specific object for calculating significance by comparing observed values with empirical models built from expected values. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |

## ObsExpSTAT

Calculate the p-value by comparing the observed value to an empirical model constructed from expected values with each range of distances (condition).

| Parameter | Description |
| --- | --- |
| data (object) | The input object contained the information of observed and expected number. |
| name (condition) | A character used to extract a specific object for calculating significance by comparing observed values with empirical models built from expected values. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |

## randomFactor

Randomly select a character from a character list.

| Parameter | Description |
| --- | --- |
| list (character) | The input list contained characters. |
| seed | A number used to initialize the random character generator in R, ensuring consistent results. |
| n | Number of characters to select |

## TargetFactorSTAT

Determine significance by associating factors with elements in the complete list.

| Parameter | Description |
| --- | --- |
| factor | Characters determined as factors. |
| total | The complete list is utilized to extract randomized factors for calculating significance. |
| element | Characters determined as element. |
| random.num (random.n) | Times of randomization. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of:<br> ”mclapply”: Apply malapply to perform the run in parallel.<br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |

## twoFactorElementSTAT

Associate two interval-based factors on the genome within elements, compute their correlation, and determine their statistical significance.

| Parameter | Description |
| --- | --- |
| factorA | A path to a bed file or an intervals information, determine as factorA. |
| factorA.min | Minimum distance of factorA to element. If factorA falls within this range of distances, it will be included. |
| factorA.max | Maximum distance of factorA to element. If factorA falls within this range of distances, it will be included. |
| factorB | A path to a bed file or an intervals information, determine as factorB. |
| factorB.min | Minimum distance of factorB to element. If factorB falls within this range of distances, it will be included. |
| factorB.max | Maximum distance of factorB to element. If factorB falls within this range of distances, it will be included. |
| element | A path to a bed file or an intervals information, determine as element. |
| random.num (random.n) | Times of randomization. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of:<br> ”mclapply”: Apply malapply to perform the run in parallel.<br> ”bplapply”: Apply bplapply to perfrom the run in parallel. | 

# **CompilePeak.R**

## FactorElementCorObj

Associate the factors to each element with specified distance, and compile the information to an object.

| Parameter | Description |
| --- | --- |
| element | Input the element data.frame or the path to bed file. |
| factor | Input the factor data.frame or the path to the bed file. |
| dist | Distance information for associating factors to each element. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |

## ShufFactorElementCorObj

Shuffle factors across the genome, then associate them to each element with specified distance, and compile the information to an object.

| Parameter | Description |
| --- | --- |
| element | Input the element data.frame or the path to bed file. |
| factor | Input the factor data.frame or the path to the bed file. |
| dist | Distance information for associating factors to each element. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |
| genome | This parameter specifies the data or file path containing the names and sizes of chromosomes or contigs. Each name-size pair should be listed on a separate line and delimited by a tab. |
| incl | The interval information to include the input regions. |
| excl | The interval information to exclude the input regions. |
| seed | A number used to initialize the random character generator in R, ensuring consistent results. |

## CompileInfo

Input the object produced by `FactorElementCorObj` and `ShufFactorElementCorObj`, and filter them for proper statistic. 

| Parameter | Description |
| --- | --- |
| data | Input the element data.frame or the path to bed file. |
| factor | Input the factor data.frame or the path to the bed file. |
| dist | Distance information for associating factors to each element. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. |

### binomialPeakCompile

Perform the statistic to identify factor-enriched element by comparing observed with expected compile information with binomial test.

| Parameter | Description |
| --- | --- |
| data | Input the element data.frame or the path to bed file. |
| factor | Input the factor data.frame or the path to the bed file. |
| dist | Distance information for associating factors to each element. |
| strand | If set to TRUE, it means that the input element contains strand information in column 6, and the analysis will take the strand information into consideration. |
| parallel | If a number greater than 1 is assigned, the function will run in parallel. |
| parallel.type | Could be specify one of: <br> ”mclapply”: Apply malapply to perform the run in parallel. <br> ”bplapply”: Apply bplapply to perfrom the run in parallel. | 