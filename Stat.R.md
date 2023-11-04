
## Stat.R

### ObsExpSTATbyName

Calculate the p-value by comparing the observed value to an empirical model constructed from expected values with specific range of distances (condition).

| Parameter | Description |
| --- | --- |
| data (object) | The input object contained the information of observed and expected number. |
| name (condition) | A character used to extract a specific object for calculating significance by comparing observed values with empirical models built from expected values. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |

### ObsExpSTAT

Calculate the p-value by comparing the observed value to an empirical model constructed from expected values with each range of distances (condition).

| Parameter | Description |
| --- | --- |
| data (object) | The input object contained the information of observed and expected number. |
| name (condition) | A character used to extract a specific object for calculating significance by comparing observed values with empirical models built from expected values. |
| log.p | If set to TRUE, the logarithm of the p-value will be returned. |

### randomFactor

Randomly select a character from a character list.

| Parameter | Description |
| --- | --- |
| list (character) | The input list contained characters. |
| seed | A number used to initialize the random character generator in R, ensuring consistent results. |
| n | Number of characters to select |

### TargetFactorSTAT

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

### twoFactorElementSTAT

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