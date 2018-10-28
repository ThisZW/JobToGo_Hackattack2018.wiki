# Welcome to the *JobToGo_Hackattack2018* wiki!


API: https://jobtogo-504b3.firebaseio.com/job.json
- This is a API which you can use it to get and post a job.
- Structure

```
    "-LPrk49SWsElYRb6NUw3": {             // JOB ID is auto generated
        "detail": "I need someone to wash my car and I pay well!", // String
        "employee": NULL,                 // user_email(String) or NULL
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
***
API: https://jobtogo-504b3.firebaseio.com/users.json
- This is for updating the review for a user
- Updating the job posted, job completed
```
{
	"email": "user1@gmail.com",                           // string
	"job_completed": 3,                                   // int
	"job_posted": 2,                                      // int
	"review": [                                           // [ [int, string] ]
		[5, "This man is so good."],
		[5, "Awesome"],
		[5, "Easy job and give reasonable pay."]
		]
}
```

## API Query Parameters
[API Query Parameters](https://firebase.google.com/docs/reference/rest/database/#section-query-parameters)