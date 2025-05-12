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
For `MOMWJ.net`:   
```
Network/Create new network/Transform/Remove/Miltiple lines/Sum values [yes]
```
For `MOMCi.net`:      
```
Network/Create new network/Transform/Remove/Miltiple lines/Single line 
Remove loops 
````



for both networks Network/Create new network/Transform/Remove/Miltiple lines/Sum values [yes]
transpose WJ -> JW
multiply JW * Ci -> JciW
multiply JciW * WJ -> JciJ
remove loops (journal self citations) from JciJ -> JciJ'
determine vector of weighted (all) degrees in JciJ'
vector info - node 4 (unknown source)
Network/Create new network/Transform/Remove/Selected vertices [4]
determine vector of weighted (all) degrees
Vector/Make partition/by intervals [100]
extract cluster 2 from JciJ' -> JJ100
Network/Create new network/Transform/Line values/Ln -> JJln
Cluster/Create complete cluster
Operations/Network+Cluster/Dissimilarity/d5 -> D, dendro.eps
select JJln, File/Network/Export as matrix/EPS/Using permutation
using Acrobat reader convert EPS files to PDF