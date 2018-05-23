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
