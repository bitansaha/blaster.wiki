### Get all the current Test name's (Home Page - Left Panel)
This API will be called at boot up time of the Home Page to obtain a list of all the names's of predefined Test's
- **Request path:** /tests
- **HTTP Method:** GET
- **Response:**
`[  
   "Test1",
   "Test2"
]`

### Get a Test.
This GET API will be called when a user selects one of the predefined Test's 
- **Request path:** /tests/{testName}
- **HTTP Method:** GET
- **Response**
`{
  "testDefinition": {
    "testName": "TEST_NAME",
    "userCount": 1,
    "rampUpDuration": 10,
    "repeatCount": 1000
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
        "requestMethodType": "GET",
        "path": "PATH",
        "requestBody": {
          "paramName": "{Data_File_Column_Name}"
        }
      }
    ] 
  }
}`

### Add a New Test
This POST call will be called to create a new Test
- **Request path:** /tests/{testName}
- **HTTP Method:** POST
- **Request BODY:**
`{
  "testDefinition": {
    "testName": "TEST_NAME",
    "userCount": 1,
    "rampUpDuration": 10,
    "repeatCount": 1000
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
        "requestMethodType": "GET",
        "path": "PATH",
        "requestBody": {
          "paramName": "{Data_File_Column_Name}"
        }
      }
    ] 
  }
}`

### Modify an Existing Test
This PUT call will be called to modify an existing Test
- **Request path:** /tests/{testName}
- **HTTP Method:** PUT
- **Request BODY:**
`{
  "testDefinition": {
    "testName": "TEST_NAME",
    "userCount": 1,
    "rampUpDuration": 10,
    "repeatCount": 1000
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
        "requestMethodType": "GET",
        "path": "PATH",
        "requestBody": {
          "paramName": "{Data_File_Column_Name}"
        }
      }
    ] 
  }
}` 