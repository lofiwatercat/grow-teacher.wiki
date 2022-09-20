```
`users` collection
{
  username: "Demolition",
  email: "foobar@yahoo.com",
  hashedPassword: "L39LA03lch30",
}

`posts` collection
{
  "author": {
    "username": "Demolition",
    "email": "demo1@user.io"
  }
  "title": "Need Money",
  "body": "Long Foo Bar Long Foo Bar",
  "items": [
         {
            "name": "pencils",
            "totalCost": 15,
            "amount": 30,
            "comments": "",
            "status": false,
         },
         {
            "name": "markers",
            "totalCost": 25,
            "amount": 30
            "details": "Black or dark colors"
            "status": true
         }
  ]
}

`comments` collection
{
  author: "Demolition",
  post: "Foo Bar",
  body: "Foo Bar Bleh Foo Bar Bleh",
  replies: [
           {
              "author": "Demo2"
              "body": "I am replying to the parent"
           }
  ] 
}
```