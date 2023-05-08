# 🚧 THIS PAGE IS UNDER CONSTRUCTION🚧
## AGM-API:


## Overview:
AGM-API is built using NodeJS and the Express framework.  The AGM-API provides clients for accessing resources on AWS, and multiple routes for API requests.
<br><br>
## Getting Started: 
To start the application, cd into the api directory and run <code>npm start</code>.
<br><br>
## API routes:
#### - editLabel 
Replaces the first "disease" value with the passed {{label}} parameter in the request. 
##### Parameters: 
###### - <bold>{{plantId}}</bold> is a number that matches any `Plant_{{plantId}}` JSON file in the api/public/scans directory.  
##### Example: <code>http://localhost:9000/editLabel/plant/{{plantId}}/{{label}}</code>

#### - getGardenNames 


#### - getImage


#### - getPlantJson


#### - getScans



 