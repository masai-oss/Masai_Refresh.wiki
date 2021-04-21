# Get Topics and proficiency
POST `/api/scraper/`

BODY
```
{
    "url": "https://momentum.medium.com/guilty-guilty-guilty-ce153300f1a7"
}
```

RESPONSE 

Success : (Status Code: 200)
```
{
    "error": false,
    "data": {
        "site_name": "Medium",
        "icon": "https://miro.medium.com/fit/c/152/152/1*sHhtYhaCe2Uc3IU0IgKwIQ.png",
        "title": "Guilty. Guilty. Guilty.",
        "description": "Derek Chauvin found guilty on three counts and the nation is stunned",
        "image": "https://miro.medium.com/max/1200/1*2rUJS64drimH8oNHhttUlQ.jpeg",
        "type": "article",
        "url": "https://momentum.medium.com/guilty-guilty-guilty-ce153300f1a7"
    }
}
```

Failure : (Status Code: 400) - if URI is invalid

```
{
    "error": true,
    "message": "\"url\" must be a valid uri"
}
```

Failure : (Status Code: 400) - if URI cant be found

```
{
    "error": true,
    "message": "getaddrinfo ENOTFOUND momenum.com"
}
```