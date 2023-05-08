# 🚧 THIS PAGE IS UNDER CONSTRUCTION🚧


## Overview:
AGM-API is built using NodeJS and the Express framework.  The AGM-API provides clients for accessing resources on AWS, and multiple routes for API requests.
<br><br>
## Getting Started: 
To start the application, cd into the api directory and run <code>npm start</code>.
<br><br>
## API routes:
#### - editLabel (DELETE)
> <code>http://localhost:9000/editLabel/plant/{{plantId}}/{{label}}</code>
> ##### Parameters: 
> ###### - <bold>{{plantId}}</bold> is a Number that matches any `Plant_{{plantId}}` JSON file in the api/public/scans directory.  
> ###### - <bold>{{label}}</bold> is a String that will replace the first disease label for the passed {{plantId}}.
> ##### Example: <code>http://localhost:9000/editLabel/plant/0/Healthy</code>
> ###### *Note: If the client passes and empty value for {{label}}, no changes will be made to the passed {{plantId}}.<br><br>

#### - getGardenNames (GET) <i> Uses AWS S3 client </i>
> <code>http://localhost:9000/</code>
> ##### Parameters: 
> ###### - <bold>{{}}</bold>   
> ##### Example: <code>http://localhost:9000/</code>
> ###### *Note: <br><br>

#### - getImage (GET) <i> Uses AWS S3 client </i>
> <code>http://localhost:9000/</code>
> ##### Parameters: 
> ###### - <bold>{{}}</bold>   
> ##### Example: <code>http://localhost:9000/</code>
> ###### *Note: <br><br>

#### - getPlantJson (GET)
> <code>http://localhost:9000/</code>
> ##### Parameters: 
> ###### - <bold>{{}}</bold>   
> ##### Example: <code>http://localhost:9000/</code>
> ###### *Note: <br><br>

#### - getScans (GET) <i> Uses AWS DynamoDB client </i>
> <code>http://localhost:9000/</code>
> ##### Parameters: 
> ###### - <bold>{{}}</bold>   
> ##### Example: <code>http://localhost:9000/</code>
> ###### *Note: <br><br>


 