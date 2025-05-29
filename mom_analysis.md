# Network analysis 
Let's go through the [procedures](https://github.com/bavla/OpenAlex/blob/main/code/test/first.md#analysis-with-pajek) provided by Vlado.      
1. Read WJ and Ci networks   
```
Info on 2-Mode Network 1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\MOM_Scopus_Data\MOM_Journals\MOMWJ.net [2-Mode] (399549)
==============================================================================
2-Mode Network.
Number of vertices (n): 399549
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 17642              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 64              0
----------------------------------------------------------

2-Mode Network: Rows=395471, Cols=4078
Density [2-Mode] = 0.00001094
Average Degree = 0.08830957
```  
```
2. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\MOM_Scopus_Data\MOM_Journals\MOMCi.net (395471)
==============================================================================
Number of vertices (n): 395471
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               3379783              0
----------------------------------------------------------
Number of loops                         536              0
Number of multiple lines            2764274              0
----------------------------------------------------------

Density [loops allowed] = 0.00002161
Average Degree = 17.09244420
```
2. Transform both networks:  
(modified by me)         
For `MOMCi.net`:      
```
Remove loops 
Network/Create new network/Transform/Remove/Miltiple lines/Single line 
````
The last procedure took 18 min in Pajek3XL. I saved this version of network in the folder.      
```
3. Simplification (Single Line) of N2 (395471)
==============================================================================
Number of vertices (n): 395471
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                614973              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00000393
Density2 [no loops allowed] = 0.00000393
Average Degree = 3.11007887
```

For `MOMWJ.net`:     
```
Network/Create new network/Transform/Remove/Miltiple lines/Sum values [yes]
Line values - Set all line values to 1 
```
```
Info on 2-Mode Network 6. All line values of N5 set to 1 (399549)
==============================================================================
2-Mode Network.
Number of vertices (n): 399549
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 17578              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=395471, Cols=4078
Density [2-Mode] = 0.00001090
Average Degree = 0.08798921
```

3. Creation of network 
```
transpose WJ -> JW
Ci - 1 mode to 2-mode
multiply JW * Ci -> JciW
multiply JciW * WJ -> JciJ
```
4. Transformation     
```
Remove loops (journal self citations) from `JciJ -> JciJ'`      
Determine vector of weighted (all) degrees in JciJ'      
Vector info - node 4 (unknown source)
```
On this stage, I noticed that in Pajek3XL, I can't see the labels of the nodes. I used the simplified `Ci.net` from Pajek3XL for multiplication in regular Pajek. I repeated all procedures above.  
So, top nodes according to loops: 
```   
1. Loops from N8 (4078)
==============================================================================
Dimension: 4078
The lowest value:                         0.0000
The highest value:                      401.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        23                    401.0000   S4210233660
         2         4                    260.0000   Sunknown
         3       186                     93.0000   S4210182383
         4       263                     43.0000   S157620343
         5      1838                     40.0000   S39476178
         6       373                     38.0000   S184793761
         7       145                     38.0000   S44090634
         8       564                     35.0000   S146344
         9       370                     33.0000   S32314625
        10       185                     31.0000   S122471516
--------------------------------------------------------
Sum (all values):                      2411.0000
```
Weighted all degree: 
```
2. Weighted All Degree of N9 (4078)
==============================================================================
Dimension: 4078
The lowest value:                         0.0000
The highest value:                    17060.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        23                  17060.0000   S4210233660
         2         4                   7211.0000   Sunknown
         3        50                   1216.0000   S2764375719
         4       263                   1203.0000   S157620343
         5       186                   1102.0000   S4210182383
         6       185                    924.0000   S122471516
         7       150                    872.0000   S61274580
         8        28                    742.0000   S29984966
         9       143                    739.0000   S4306463855
        10        30                    666.0000   S75627607
--------------------------------------------------------
Sum (all values):                    103360.0000
```
Remove node 4:    
```
Network/Create new network/Transform/Remove/Selected vertices [4]
```
Now extract the nodes with the highest values: 
```
Determine vector of weighted (all) degrees
Vector/Make partition/by intervals [100]
Extract cluster 2 from JciJ' -> JJ100
```
Also save vector of weighted all degrees as `JJ100_wDeg.vec`.

5. Blockmodeling: 
```
Network/Create new network/Transform/Line values/Ln -> JJln
Cluster/Create complete cluster
Operations/Network+Cluster/Dissimilarity/d5 -> D, dendro.eps
select JJln, File/Network/Export as matrix/EPS/Using permutation
using Acrobat reader convert EPS files to PDF
```
In JJln, line values are in range [0, 5.30330]     

I also created 6 clusters, and obtained the following picture: 
![image](https://github.com/user-attachments/assets/150ecfc4-f84d-40e2-888a-5adeea33f5e9)



6. Renaming the nodes 
In the data above, we have IDs of nodes, so the question was how to create the file with the extension .dat, which is then used by unitsInfo function. I asked Vlado about it. I got the following suggestions: 

1) In Pajek labels can be changed using the command
```
  Network/Create new network/Transform/Add/Vertex labels
```
As Vlado have written, `often it is useful to first use the option Default and later on the results From files. It is a bit tricky.`    

2) The other way is to save the result network on file. Afterward cut out from the NET file the labels of the result's nodes and using the [unitsInfo](https://github.com/bavla/OpenAlex/blob/main/code/test/unitsInfo.md) function get the corresponding long names (display_name).      
In most cases, these are too long. Make them shorter. Replace labels in the result's NET file with them (using block mode in Textpad - selected in Configure). Read it back into Pajek.     

 
