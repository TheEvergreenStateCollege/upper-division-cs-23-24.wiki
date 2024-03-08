# Torsten Dev Diary

[Back to dev diaries](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Home/_edit#developer-diaries)


## 2024/3/7 Thursday

in my api directory, I ran `node server.js`, then using thunder client, attempted to create a new user. 

<img width="1304" alt="Screen Shot 2024-03-07 at 11 14 55 AM" src="https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/146137721/54ca87e8-aef8-4925-817b-afe7bb766e28">

```
Server listening on port 5000
TypeError: Cannot read properties of undefined (reading 'create')
    at exports.createNewUser (/Users/torstenspieler/workspace/upper-division-cs/web-24wi/projects/AppleWatchHeathData/api-server/handlers/user.js:9:40)
    at Layer.handle [as handle_request] (/Users/torstenspieler/workspace/upper-division-cs/web-24wi/projects/AppleWatchHeathData/api-server/node_modules/.pnpm/express@4.18.3/node_modules/express/lib/router/layer.js:95:5)

``` 
```javascript
const prisma = require('../db');
const { hashPassword, comparePasswords } = require('../modules/auth');
const { createJWT } = require('../modules/auth');

    console.log(JSON.stringify(Object.keys(prisma)));

    exports.createNewUser = async function(req, res) {
    try {
        const user = await prisma.user.create({
            data: {
                username: req.body.username,
                password: await hashPassword(req.body.password)
            }
        });
```

(*paul: the prisma reference looks like it's null. I think we are not exporting it from another module correctly. )
once I added the last line of code in my db.js file:
```
const { PrismaClient } = require('@prisma/client');
const{ parsed } = require('dotenv').config();

console.log(parsed['DATABASE_URL']);
console.log(process.env['DATABASE_URL']);
const prisma = new PrismaClient();

module.exports = prisma;
'''
The create error went away, but now an error about username appeared. 
```
TypeError: Cannot read properties of undefined (reading 'username')
    at exports.createNewUser (/Users/torstenspieler/workspace/upper-division-cs/web-24wi/projects/AppleWatchHeathData/api-server/handlers/user.js:11:36)
```
This that in the line 'username: req.body.username,' that body is undefined.
```
### New error
Now when I run `ssh -o ControlMaster=auto -o ControlPath=/tmp/mysshcontrolpath -fNT -L 5432:localhost:5432 ubuntu@tor.arcology.builders`, I get a new error:
```
PrismaClientValidationError: 
Invalid `prisma.user.create()` invocation in
/Users/torstenspieler/workspace/upper-division-cs/web-24wi/projects/AppleWatchHeathData/api-server/handlers/user.js:9:40
```
This error is due to my schema expecting a passwordHash, but it got a password. 

## 2024/3/8

Today during hackathon, Paul gave me a script I can use to upload my csv into my database. You can see the file at `WEB-24WI/projects/appleWatchHealthData/api-server/handlers`. 

# After