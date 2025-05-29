# Network analysis 
Let's go through the [procedures](https://github.com/bavla/OpenAlex/blob/main/code/test/first.md#analysis-with-pajek) provided by Vlado.      
## Network construction 
### 1. Read WJ and Ci networks   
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
### 2. Transform both networks:  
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

### 3. Creation of network 
```
transpose WJ -> JW
Ci - 1 mode to 2-mode
multiply JW * Ci -> JciW
multiply JciW * WJ -> JciJ
```
### 4. Transformation     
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

## Blockmodeling: 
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
### Renaming the nodes 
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
Then, I used the following functions in R: 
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
```
We select our file and the fields that we would like to get: 
```
SIDs <- trimws(read.csv("JJsources.dat",head=FALSE)$V1)
head(SIDs)
selS <- "id,issn_l,country_code,type,is_oa,cited_by_count,works_count,display_name"
```
Then this what we are supposed to do: 
```
RS <- unitsInfo(IDs=SIDs,units="sources", select=selS)
head(RS)
write.csv2(RS,file="sourcesJJ100.csv")
```
But by this approach we get the sources in an alphabetical order.      
To preserve the order:   
```
N <- RS[p<-match(SIDs,RS$id),] 
head(N)
write.csv2(N,file="sourcesJJ.csv") 
```
At [Vlado's GitHub](https://github.com/bavla/OpenAlex/blob/main/code/test/unitsInfo.md#parameter-order) it is said that the above solution is included in the function `unitsInfo` by introducing an additional parameter `order `with a default value `alpha` returning the alphabetically ordered list; and `value` input for returning the list following the original input list order. I tried this, but got an error: 
```
IN <- unitsInfo(IDs=SIDs,units="sources",select=selS,order="input")
## Error in unitsInfo(IDs = SIDs, units = "sources", select = selS, order = "input") : unused argument (order = "input")
head(IN)
```
Anyway, I have results in a `SourcesJJ.csv` file.          
Open csv file, import data into different columns, select the column with the title, copy to another page, add `""`to the labels, and copy them to the `net.` file (in TextPad, using Block select mode). I also saved the titles as `txt` file (`JJ_originaltitles.txt`). And then, in the `JJ100_ln.net` file, I shortened the names, and also translated all Russian titles into English one (as in matrix format it is not possible to show Cyrillic). Saved the network file as `JJ100_ln_Labels.net`.     

### Results of BM 

Opened in Pajek again, and for visualization in a matrix format again added constant (because I was working with `JJln` network).      
The obtained matrix is the following:      
![JJ_matrix_labels](https://github.com/user-attachments/assets/eb88c75e-9315-4467-944c-d6092fa6ad88)
To be able to better see the journals, we can also use the file `sourcesJJ` and the following matrix: 
![JJ_matrix](https://github.com/user-attachments/assets/c995004d-b9d0-4995-be74-a04fa7a6fed2)
 
## Line cut analysis 
For the analysis, I'm taking the 
* Network `JJ100titles.net` with not-normalized values (where I also changed the titles as in the ln-file). 
* Vector of weighted degree `JJ100_wDeg.vec`
* Partition of the country `JJcountry.clu` (from `csv` file)

Network info: 
```
Number of vertices (n): 139
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           1549              0
Number of lines with value#1           1605              0
----------------------------------------------------------
Total number of lines                  3154              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.16324207
Density2 [no loops allowed] = 0.16442498
Average Degree = 45.38129496
```

Vector info (weighted all degree): 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         7                  15756.0000   Monitoring obshestvennogo mnenia
         2        17                   1143.0000   Choice Reviews Online
         3        71                   1132.0000   American Sociological Review
         4        57                   1014.0000   J of Economic Sociology
         5        56                    868.0000   American J of Sociology
         6        46                    785.0000   Annual Review of Sociology
         7        43                    707.0000   Routledge eBooks
         8        10                    685.0000   J of Personality and Social Psychology
         9        12                    605.0000   Psychological Bulletin
        10         9                    589.0000   Springer eBooks
        11        36                    555.0000   Science
        12        25                    523.0000   PLoS ONE
        13        14                    499.0000   Contemporary Sociology A J of Reviews
        14         2                    481.0000   Social Indicators Research
        15        11                    461.0000   Oxford University Press eBooks
        16        31                    422.0000   SSRN Electronic Journal
        17        47                    405.0000   New Media & Society
        18       111                    404.0000   J of Marriage and Family
        19        72                    402.0000   European Sociological Review
        20        86                    394.0000   Population and Development Review
--------------------------------------------------------
Sum (all values):                     49425.0000 
```

Partition info: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        20   14.3885        20   14.3885 Monitoring obshestvennogo mnenia
         2        59   42.4460        79   56.8345 PubMed
         3        12    8.6331        91   65.4676 Social Indicators Research
         4        36   25.8993       127   91.3669 Personality and Individual Differences
         5         1    0.7194       128   92.0863 Frontiers in Psychology
         6         2    1.4388       130   93.5252 J of Medical Internet Research
        99         9    6.4748       139  100.0000 Springer eBooks
 ----------------------------------------------------------------
       Sum       139  100.0000
```
The codes are: 
```
RU | 1
US | 2
NL | 3
GB | 4
CH | 5
DE | 6
NA | 99
```

Info on line values: 
```
         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]         1549     49.1122         1549   49.1122
 (                1.0000 ...                7.8966]         1296     41.0907         2845   90.2029
 (                7.8966 ...               14.7931]          145      4.5973         2990   94.8003
 (               14.7931 ...               21.6897]           57      1.8072         3047   96.6075
 (               21.6897 ...               28.5862]           37      1.1731         3084   97.7806
 (               28.5862 ...               35.4828]           13      0.4122         3097   98.1928
 (               35.4828 ...               42.3793]           11      0.3488         3108   98.5415
 (               42.3793 ...               49.2759]           14      0.4439         3122   98.9854
 (               49.2759 ...               56.1724]            8      0.2536         3130   99.2391
 (               56.1724 ...               63.0690]            3      0.0951         3133   99.3342
 (               63.0690 ...               69.9655]           10      0.3171         3143   99.6512
 (               69.9655 ...               76.8621]            1      0.0317         3144   99.6829
 (               76.8621 ...               83.7586]            1      0.0317         3145   99.7146
 (               83.7586 ...               90.6552]            2      0.0634         3147   99.7781
 (               90.6552 ...               97.5517]            1      0.0317         3148   99.8098
 (               97.5517 ...              104.4483]            1      0.0317         3149   99.8415
 (              104.4483 ...              111.3448]            0      0.0000         3149   99.8415
 (              111.3448 ...              118.2414]            2      0.0634         3151   99.9049
 (              118.2414 ...              125.1379]            0      0.0000         3151   99.9049
 (              125.1379 ...              132.0345]            0      0.0000         3151   99.9049
 (              132.0345 ...              138.9310]            0      0.0000         3151   99.9049
 (              138.9310 ...              145.8276]            0      0.0000         3151   99.9049
 (              145.8276 ...              152.7241]            0      0.0000         3151   99.9049
 (              152.7241 ...              159.6207]            1      0.0317         3152   99.9366
 (              159.6207 ...              166.5172]            1      0.0317         3153   99.9683
 (              166.5172 ...              173.4138]            0      0.0000         3153   99.9683
 (              173.4138 ...              180.3103]            0      0.0000         3153   99.9683
 (              180.3103 ...              187.2069]            0      0.0000         3153   99.9683
 (              187.2069 ...              194.1035]            0      0.0000         3153   99.9683
 (              194.1035 ...              201.0000]            1      0.0317         3154  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     3154    100.0000
```
I made a line cut at several thresholds, and decided to stop at the level 35. I cut also the partition and vector. Here is the network obtained (showed a hierarchical structure here, bidirected lines were removed to edges). 
![Pic53](https://github.com/user-attachments/assets/5ffdcaa2-d96f-480d-9033-8700e9ae6991)

## Tops in full network 
I also decided to have a look at tops according to indegree and outdegree in the original network of 4077 nodes (without loops). 
```
Number of vertices (n): 4077
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          18133              0
Number of lines with value#1           6054              0
----------------------------------------------------------
Total number of lines                 24187              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00145513
Density2 [no loops allowed] = 0.00145548
Average Degree = 11.86509688
```
**Indegree:** 
```
12. Weighted Input Degree of N10 (4077)
==============================================================================
Dimension: 4077
The lowest value:                         0.0000
The highest value:                     3182.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                   3182.0000   S4210233660
         2        49                   1111.0000   S2764375719
         3       262                    980.0000   S157620343
         4       184                    754.0000   S122471516
         5       142                    635.0000   S4306463855
         6        27                    612.0000   S29984966
         7        40                    496.0000   S4789869
         8       121                    494.0000   S3880285
         9       149                    477.0000   S61274580
        10        29                    454.0000   S75627607
        11        26                    322.0000   S4306463937
        12       369                    301.0000   S32314625
        13       305                    293.0000   S80146597
        14       563                    292.0000   S146344
        15        50                    284.0000   S130611943
        16       241                    273.0000   S135539873
        17       756                    260.0000   S107737141
        18       101                    244.0000   S4210172589
        19         3                    238.0000   S112952035
        20       150                    217.0000   S88603889
--------------------------------------------------------
Sum (all values):                     44469.0000
```
```
Monitoring   obЕќestvennogo mneniГў: ГЁkonomiДЌeskie i socialnye peremeny
Choice Reviews Online
American Sociological Review
American Journal of Sociology
Routledge eBooks
Journal of Personality and Social   Psychology
Contemporary Sociology A Journal of   Reviews
Science
Annual Review of Sociology
Psychological Bulletin
Springer eBooks
Population and Development Review
American Psychologist
Journal of Marriage and Family
Social Forces
Public Opinion Quarterly
Journal of Communication
SSRN Electronic Journal
Social Indicators Research
New Media & Society
```

Outdegree: 
```
Weighted Degree
==============================================================================
 Time spent:  12:00:00 am

==============================================================================
13. Weighted Output Degree of N10 (4077)
==============================================================================
Dimension: 4077
The lowest value:                         0.0000
The highest value:                    12574.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                  12574.0000   S4210233660
         2       185                    932.0000   S4210182383
         3        72                    311.0000   S202381698
         4       149                    308.0000   S61274580
         5        28                    275.0000   S4306463708
         6        26                    267.0000   S4306463937
         7         3                    243.0000   S112952035
         8       231                    207.0000   S2737056322
         9      2451                    207.0000   S4210217000
        10       372                    201.0000   S184793761
        11        64                    197.0000   S9692511
        12       263                    193.0000   S159327246
        13        95                    188.0000   S4210169680
        14       150                    188.0000   S88603889
        15      1182                    183.0000   S4306531871
        16       960                    179.0000   S4210168428
        17       191                    179.0000   S4210226328
        18       101                    178.0000   S4210172589
        19       431                    168.0000   S4210203947
        20       528                    166.0000   S2765024263
--------------------------------------------------------
Sum (all values):                     44469.0000
```
```
Monitoring   obŝestvennogo mneniâ: èkonomičeskie i socialʹnye peremeny
Journal of Economic Sociology
PLoS ONE
Annual Review of Sociology
Oxford University Press   eBooks
Springer eBooks
Social Indicators Research
Экономические и социальные перемены факты тенденции прогноз / Economic   and social changes facts trends forecast
REGIONOLOGY
Demographic Research
Frontiers in Psychology
European Sociological Review
Полис Политические   исследования
New Media & Society
Terra Economicus
Vysshee Obrazovanie v Rossii = Higher Education in Russia
Voprosy Obrazovaniya/   Educational Studies Moscow
SSRN Electronic Journal
social & labor   researches
Integration of Education
```
I also decided to have a look **how many works we have in journals**. I took `WJ` network and looked at indegree: 
```
15. Input Degree of N3 (399549)
==============================================================================
Dimension: 399549
The lowest value:                         0.0000
The highest value:                     2523.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    395494                   2523.0000   S4210233660
         2    395475                   1227.0000   Sunknown
         3    395521                    156.0000   S2764375719
         4    395614                    153.0000   S4306463855
         5    395734                    125.0000   S157620343
         6    395498                    120.0000   S4306463937
         7    395573                    116.0000   S4210172589
         8    395692                     98.0000   S58059009
         9    395500                     92.0000   S4306463708
        10    395512                     88.0000   S4789869
        11    395656                     73.0000   S122471516
        12    395803                     67.0000   S4210210864
        13    395544                     67.0000   S202381698
        14    395581                     65.0000   S4306463716
        15    395576                     65.0000   S4306487520
        16    395663                     64.0000   S4210226328
        17    395522                     63.0000   S130611943
        18    395499                     63.0000   S29984966
        19    395657                     62.0000   S4210182383
        20    395622                     60.0000   S88603889
        21    395713                     58.0000   S135539873
--------------------------------------------------------
Sum (all values):                     17642.0000
```
Titles
```
Monitoring obŝestvennogo mneniâ: èkonomičeskie i socialʹnye peremeny
Choice Reviews Online
Routledge eBooks
American Sociological Review
Springer eBooks
SSRN Electronic Journal
Sotsiologicheskie issledovaniya
Oxford University Press eBooks
Contemporary Sociology A Journal of Reviews
American Journal of Sociology
Sociological Journal
PLoS ONE
Palgrave Macmillan UK eBooks
Federal Center of Theoretical and Applied Sociology of the Russian Academy of Sciences, Moscow, Russian Federation eBooks
Voprosy Obrazovaniya/ Educational Studies Moscow
Social Forces
Journal of Personality and Social Psychology
Journal of Economic Sociology
New Media & Society
Public Opinion Quarterly
```