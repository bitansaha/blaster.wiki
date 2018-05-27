### Get all the current Test name's (Home Page - Left Panel)
This API will be called at boot up time of the Home Page to obtain a list of all the names's of predefined Test's
- **Request path:** /tests
- **Response:**
`[  
   "Test1",
   "Test2"
]`

### Get a Test scenario.
This API will be called when a user selects one of the predefined Test's 
- **Request path:** /tests/{testName}
- **Response**
`{
  "trafficDefinition": {
    "userCount": 1, //Integer
    "rampUpDuration": 10, //Integer
    "repeatCount": 1000 //Integer
  },
  "executionPlan": {
    "baseUrl": "URL",
    "headers": [
      {
        "key": "HEADER_NAME",
        "value": "HEADER_VALUE"
      }
    ],
    "scenarios": [
      {
        "name": "SCENARIO_NAME",
        "fileName": "FILE_NAME",
        "dataFileColumnNames": [
          "COLUMN_NAME"
        ],
        "requestMethodType": "GET", //GET, POST etc
        "path": "PATH",
        "requestBody": {
          "paramName": "{Data_File_Column_Name}" // For POST body
        }
      }
    ] 
  }
}`