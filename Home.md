# DATA MANAGEMENT
## github repo 
* JB cloned to "C:\Users\JBEAULIE\OneDrive - Environmental Protection Agency (EPA)\ENSB Methane\reservoir_methane_jb"

## input data
* chl, gc, LGR, chem, eqAreaData, shapefiles, QAPP and other project documents are at "C:\Users\JBEAULIE\OneDrive - Environmental Protection Agency (EPA)\ENSB Methane"
* John initially put some of these data at "O:\Public\Walker_John".  I migrated to OneDrive.
* See below for shapefiles

## sample id
* Unique sampling date/site/depth/replicate are identified with an 27 digit code with the following fields:

|Field|Interpretation|Notes|
|-----|--------------|-----|
|yyyymmdd|collection date| |
|SiteID|Two digit lake name, period, two digit site (FL.01)|FL  = Falls Lake|
|LongID|Sample depth, meters (i.e. 0.1)||
|replicate|Replicate. 1 or 2.|2 if duplicate, else 1|
|Matrix type|soil, sediment, etc|SW for surface water|
|Type|UKN for unknown. DUP for duplicate. BLK for field blank.|Replicate 1 of a duplicate sample will be reported as UKN.  Rep 2 will be reported as DUP.|

- 20180124.FL.02.0.1.1.SW.UNK corresponds to:  
  - collection date = 20180124  
  - SiteID = Falls Lake, site 02  
  - Sample depth = 0.1  
  - replicate = 1  
  - Matrix type = surface water  
  - Type = unknown  

 

# SURVEY DESIGN
* Design code was at "C:\Users\JBEAULIE\GitRepository\mulitResSurvey\ohio2016\grts\fallsLake.R".
* First design was based on the full extent of the Falls Lake polygon (see "L:\Priv\Cin\NRMRL\ReservoirEbullitionStudy\multiResSurvey2016\grtsDesign\fallsLake"). John tested this design in April 2016 and found that several areas were inaccessible.  
* Sarah trimmed inaccessible areas from the polygon and created a new design (see "L:\Priv\Cin\NRMRL\ReservoirEbullitionStudy\multiResSurvey2016\grtsDesign\fallsLakeNew").
* On 10/18/2019 I copied the design script (fallsLake.R) to "C:\Users\JBEAULIE\OneDrive - Environmental Protection Agency (EPA)\ENSB Methane\reservoir_methane_jb\scripts" and associated in/out shapefiles (trimmed versions) to "C:\Users\JBEAULIE\OneDrive - Environmental Protection Agency (EPA)\ENSB Methane\grtsInputOutput".  However, when I ran the code, I was unable to reproduce the design.  This must be an issue with the seed.  This is unfortunate, but not critical.  My plan is to just use the design shapefile Sarah produced.
* The design shapefiles are also in the '2016 Multi Reservoir Survey' group on the GeoPlatform.