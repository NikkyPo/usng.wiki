## USNG map 

The following provides a description of steps taken to complete the project.

**Folder structure**
Created top-level folder _usng_map finders_ with all data. The folder structure is the same as the ia.sharedgeo.net/index.html (aka Iowa) map except for the following changes to complete the project. 
1. In the _data _folder, the original iowa data is stored in its own folder _iowa_. Two other files have been added.
2. A new folder js was created that contains the javascript for the web map, and another file for the jquery.


**Data Preparation**
All data that is contained within the Iowa map was downloaded off the server and saved into their respective folders. In order to combine this map with the google fusion table on the USNG website, the following was completed:
1. The fusiontable spreadsheet was downloaded and cleaned:
   a. In total, there were 490 records that represented areas, cities, counties and fire districts. After review, it was determined that there were unnecessary duplicates within the polygons.
      i. 210 centerpoints were eliminated
      ii. Duplicates were removed from: Monroe County, FL, Aransas TX, Calhoun TX, Dare NC, Dukes MA, Fairfax VA.
   b. The records were divided into two:
      i. Points (69) containing Fire Districts, Cities and Areas
      ii. Polygons (187) containing Counties and Parishes
      iii. Total of 256 records
2. Polygon layer preparation
   a. Columns were cleaned and duplicate data was removed:
   b. A US Counties geoJSON dataset was downloaded from: eric.clst.org/tech/usgeojson
      i. This dataset was joined to the polygon spreadsheet and saved as a new geojson layer.
3. Point layer preparation
   a. Columns were cleaned and duplicate data was removed. 
   b. Lat and Long columns were created that contain the centerpoint of each city and/or location based on the description. From this, a new geojson layer was created.