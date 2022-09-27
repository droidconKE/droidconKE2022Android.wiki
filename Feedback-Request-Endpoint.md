- REQUEST 
` POST `
- ENDPOINT
`{{baseUrl}}events/droidconke-2022-797/feedback/sessions/android-architecture-1584106972 `
- REQUEST BODY
``` 
{
  "feedback": "awesome",
  "rating": 2
}
```
- RESPONSE PAYLOAD

``` 
{
  "message": "The given data was invalid.",
  "errors": {
    "feedback": [
      "The feedback field is required."
    ],
    "rating": [
      "The rating field is required."
    ]
  }
}
```