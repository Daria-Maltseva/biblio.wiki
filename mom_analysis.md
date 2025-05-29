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
Close clusters, Hierarchy / Make partition 
select JJln, File/Network/Export as matrix/EPS/Using permutation
using Acrobat reader convert EPS files to PDF
```
In JJln, line values are in range [0, 5.30330]     

I created 6 clusters, and obtained the following picture: 
![image](https://github.com/user-attachments/assets/150ecfc4-f84d-40e2-888a-5adeea33f5e9)
We have the green nodes here, which identify the 0 values (as in ln values we have 0s). To get green cells you need to make the following change in the  before reading the network (or the cells will not appear).  
```
Options/Read-Write/Threshold to -99 (or some other negative number smaller than the smallest weight)
```
To remove the green nodes, I can add some constant to the values [1]: 
```
Line values - Add constant [1]
``` 
6. Renaming the nodes 
In the data above, we have IDs of nodes, so the question was how to create the file with the extension .dat, which is then used by unitsInfo function. I asked Vlado about it. I got the following suggestions: 

1) In Pajek labels can be changed using the command
```
  Network/Create new network/Transform/Add/Vertex labels
```
As Vlado have written, `often it is useful to first use the option Default and later on the results From files. It is a bit tricky.`    

2) The other way is to save the result network on file. Afterward cut out from the NET file the labels of the result's nodes and using the [unitsInfo](https://github.com/bavla/OpenAlex/blob/main/code/test/unitsInfo.md) function get the corresponding long names (display_name).      
In most cases, these are too long. Make them shorter. Replace labels in the result's NET file with them (using block mode in Textpad - selected in Configure). Read it back into Pajek.     

We choose this approach. Save the `JJ100_ln.net`. Copy the nodes (like below) in a separate `JJsources.dat` file.
```
"S4306525036" 
"S112952035"  
"S202734349"  
...
```
Then, use the following functions in R: 
```
wdir <- "C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/MOM_Scopus_Data/MOM_Journals"
setwd(wdir)
library(httr); library(jsonlite)
source("https://raw.githubusercontent.com/bavla/OpenAlex/main/code/OpenAlex2Pajek.R")

unitsInfo <- function(IDs=NULL,units="works",select="id",trace=TRUE,cond=""){
  Units <- paste0("https://api.openalex.org/",units) 
  W <- NULL; ri <- 0; nj <- length(IDs)
  while(TRUE) {
    li <- ri+1; ri <- min(ri+50,nj)
    if(li > ri) break
    wID <- paste(IDs[li:ri],collapse="|")
    Q <- list(filter=paste0("openalex:",wID,cond),select=select,per_page="200",page="1")
    wd <- GET(Units,query=Q)
    if(wd$status_code!=200) {cat("Error:",wd$status_code,"\n"); flush.console(); next}
    wc <- fromJSON(rawToChar(wd$content))
    df <- wc$results; nr <- nrow(df)
    if(trace){cat("li =",li," ri =",ri," nr =",nr,"\n"); flush.console()}
    if(nr>0){df$id <- getID(df$id); W <- rbind(W,df)}
  }
  return(W[order(W$id),])
}

SIDs <- trimws(read.csv("JJsources.dat",head=FALSE)$V1)
selS <- "id,issn_l,country_code,type,is_oa,cited_by_count,works_count,display_name"
RS <- unitsInfo(IDs=SIDs,units="sources",select=selS)
write.csv2(RS,file="sourcesJJ100.csv")
head(RS)
```
This results with a csv file: 
```
> write.csv2(RS,file="sourcesJJ100.csv")
> head(RS)             id    issn_l country_code        type is_oa cited_by_count works_count 128 S100176667 1751-9020           GB     journal FALSE          41915        1740 29   S10288104 0046-2772           GB     journal FALSE         195625        3703 74   S10591207 0011-3921           US     journal FALSE          53642        2499 134 S106560479 0065-2601           US book series FALSE         203806         755 16  S106822843 0277-9536           GB     journal FALSE        1337113       20525 114 S107737141 0021-9916           US     journal FALSE         253354        5090                                   display_name 128                          Sociology Compass 29       European Journal of Social Psychology 74                           Current Sociology 134 Advances in experimental social psychology 16                   Social Science & Medicine 114                   Journal of Communication
--
```
