# OpenAlex2Pajek 
To get information about citations of works from MOM Journal (citing and cited works) I used the program [OpenAlex2Pajek](https://github.com/bavla/OpenAlex/tree/main/OpenAlex2Pajek) (developed by Vladimir Batagelj). Below I describe the main step of the process.    

## 1st try: using regular functions of OpenAlex2Pajek       
I used the procedure as it was in the procedure description of the program.      
Install libraries and sources for the program:    
```
wdir <- ....
setwd(wdir)
library(httr)
library(jsonlite)
source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")
source("https://raw.githubusercontent.com/bavla/OpenAlex/main/code/OpenAlex2Pajek.R")
```
We need to form a search query `Q` for OpenAlex API. I looked at the API search query from OpenAlex: 
```
https://api.openalex.org/works?page=1&filter=publication_year:2016-2025,default.search:pajek&sort=relevance_score:desc&per_page=10
```  
That's how I got the names of the fields for the query: 
```
Q <- list(
  filter=paste("primary_location.source.id:s4210233660",",publication_year:2016-2025",sep=""),
  select=selCite,
  per_page="200"
  )
```
Then we need to construct **Cite network**. As written in the instructions, I used `OpenAlex2PajekCite` to create this network: 
```
OpenAlex2PajekCite(Q,1, name="MOMcite",step=500,prop=TRUE)
```
(!) Interestingly, the amount of works was different if I used `publication_year` and `,publication_year` in `Q`.     
* with `publication_year` - 2522 works: 14951 (from 1994; so filter is not working here)     
* with `,publication_year` - 1160 works: 13485 (the correct number)    

Then I used `OpenAlex2PajekAll` to generate all networks. 
```
Q <- list(
  filter=paste("primary_location.source.id:s4210233660",",publication_year:2016-2025",sep=""),
  select=selAll,
  per_page="200"
)

OpenAlex2PajekAll(Q,name="MOMall")
```
The result was: 
```
hits: 1160 works: 13485 authors: 1482 anon: 6 sources: 1  
```
To get source names we run: 
```
sourceNames(netF="MOMallWJ.net",namF="MOMSources.nam")
```
And then I realized that actually I have only one source - the journal itself.     
It was also possible to extract all networks except for Citation network, using `OpenAlex2PajekUni` function. 
```
Q <- list(
  filter=paste("primary_location.source.id:s4210233660",",publication_year:2016-2025",sep=""),
  select=selUni,
  per_page="200"
)
OpenAlex2PajekUni(Q,name="MOM_uni")
```
I had to ask Vlado about this issues with one source. 

## 2nd try: using OpenAlexSources function  
Here I insert some links with the comments and special functions provided by Vladimir Batagelj. According to Vlado, the simplest solution was to program a special function that creates the set of relevant works W and afterward apply the procedure `OpenAlex2PajekAll`. All the comments can be found at [OpenAlex GitHub page [Journals](https://github.com/bavla/OpenAlex/blob/main/code/test/jour.md).      

The programming of the function `OpenAlexSources` resulted into two functions [OpenAlexSources](https://github.com/bavla/OpenAlex/blob/main/code/test/OpenAlexSources.md) and [unitsInfo](https://github.com/bavla/OpenAlex/blob/main/code/test/unitsInfo.md). 

The idea is the following. To build networks for a selected source sID, first we create a vector `R` of all works from sID, works citing them, and works cited by them. Below I put the code of Vlado:    
```
> setwd(wdir <- "C:/test/OpenAlex/sources")
> library(httr); library(jsonlite)
> source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")
> source("https://raw.githubusercontent.com/bavla/OpenAlex/main/code/OpenAlex2Pajek.R")
> sID <- "s4210233660" ## this is MOM journal 
> R <- OpenAlexSources(sID,step=250)
```
My results: 
```
# 2522 source s4210233660 works collected Tue May  6 22:03:44 2025 
# 4092 citing works collected Tue May  6 22:10:38 2025 
# 14515 cited works collected Tue May  6 22:10:50 2025 
# 17642 different works Tue May  6 22:10:50 2025 
```
Then we save the vector `R` in a file: 
```
csv <- file("worksTest.csv","w",encoding="UTF-8")
write(R,sep="\n",file=csv)
close(csv)
```
To get the networks we apply `OpenAlex2PajekAll` to R: 
```
OpenAlex2PajekAll(NULL,name="MOM",listF="worksTest.csv")
```
The procedure took some time (several hours), and unfortunately I didn't save my output. Here is the results that Vlado has on his page: 
```
OpenAlex2Pajek / All - Start Tue May  6 20:39:20 2025 
*** OpenAlex2Pajek / All - Process Tue May  6 20:39:20 2025 
*** OpenAlex2Pajek / All - Data Collected Tue May  6 23:30:01 2025 
hits: 17642 works: 395471 authors: 29993 anon: 388 sources: 4078 
>>> Citation Cite
>>> publication year
>>> type of publication
>>> language of publication
>>> cited by count
>>> countries distinct count
>>> referenced works
>>> Authorship WA
>>> Sources WJ
>>> Countries WC
>>> Keywords WK
*** OpenAlex2Pajek / All - Stop Tue May  6 23:33:18 2025 
```
I have the files in `MOM_Scopus_Data\MOM_Journals`. 


