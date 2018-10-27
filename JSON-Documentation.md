# Welcome to the *JobToGo_Hackattack2018* wiki!


API: https://jobtogo-504b3.firebaseio.com/job.json
- This is a API which you can use it to get and post a job.
- Structure

```
    "-LPrk49SWsElYRb6NUw3": {             // JOB ID is auto generated
        "detail": "I need someone to wash my car and I pay well!", // String
        "employee": false,                // Bool
        "employer": "user1@gmail.com",    // String
        "location": {
            "latitude": 37.7670169511878, // double
            "longitude": -122.42184275    // double
        },
        "pay": 60.00,                     // double
        "requirement": [                  // array of string
            "A brush",
            "Multiple buckets"
        ],
        "title": "need a car washer"      // String
    }
```