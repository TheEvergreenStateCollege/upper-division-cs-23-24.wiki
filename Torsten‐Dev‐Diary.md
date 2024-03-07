# Torsten Dev Diary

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
The problem is the create() method. 