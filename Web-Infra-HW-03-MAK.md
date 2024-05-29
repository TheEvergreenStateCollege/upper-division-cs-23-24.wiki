### [<- back to MAK Dev Diary](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/MAK-Dev-Diary)

page index
* [readings and watchings](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#readings-and-watchings)
  * [prisma](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#prisma)
  * [Routes & Middleware](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#routes--middleware)
* [tasks](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#tasks)
* [Instructions](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#Instructions)
  * [Discord instructions](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#discord-instructions)
  * [wiki page of info](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Web-Infra-HW-03-MAK#page-of-info)

# [Web Infrastructure - Homework 03](https://canvas.evergreen.edu/courses/6249/assignments/114549?module_item_id=494669)
# Lap 1: Cloud Hosting
All students in SOS will do Lap 1 for Web Infra in order to host their projects in a high-availability way.

Our goal in this homework for Lap 1 is
* connect our Postgres database to our Express API server using the Prisma Object Relational Modeling.
* design a data schema for our Postgres database.
  * you may design a schema for your final project idea if you have one instead of the general product idea in the FrontendMasters tutorial
* create services for two projects using systemd, that will automatically restart if the service is not running, for high-availability
  * the python HTTP server for one your front-end projects, or the front-end project for a classmate who isn't taking Web Infra
  * your Express API server that is offering data that we started in class on Thursday, Jan 25th
# Prerequisites
Install tmux for terminal multiplexing and easier management of services and infrastructure tasks.
sudo apt install -y tmux

You can work[ the four videos on FrontendMasters on working with tmux](https://frontendmasters.com/courses/developer-productivity/tmux/), or check out this handy cheatsheet.
You may also wish to install neovim with a modern plugin setup like chad , since the t2.micro AWS server is too weak to run VSCode with the remote explorer.
https://nvchad.com/docs/quickstart/install
You can become more familiar with vim (neovim has identical keybindings) with this[ vim Fundamentals FrontEndMasters course](https://frontendmasters.com/courses/vim-fundamentals/).

# Readings and Watchings
Read and/or watch these two sections of the API design with NodeJS and Express course.[ Section 3: Object Relational Mapping with Prisma](https://frontendmasters.com/courses/api-design-nodejs-v4/object-relational-mapper-orm/)  Section 4: Routes and Middleware
The entire course, just for reference. https://frontendmasters.com/courses/api-design-nodejs-v4/ 


watch and follow along
## Prisma 
### [Object Relational Mapper (ORM)](https://frontendmasters.com/courses/api-design-nodejs-v4/object-relational-mapper-orm/) 
https://hendrixer.github.io/API-design-v4/lessons/intro-to-prisma/what-is-prisma 


### [Prisma & Render Setup](https://frontendmasters.com/courses/api-design-nodejs-v4/prisma-render-setup/) 
https://hendrixer.github.io/API-design-v4/lessons/intro-to-prisma/what-is-prisma 
https://hendrixer.github.io/API-design-v4/lessons/intro-to-prisma/db-setup 

get a postgres database https://dashboard.render.com/ 
created database https://dashboard.render.com/d/dpg-cpbm7jun7f5s73ffehi0-a 

External Database URL 
postgres://mak_database_user:KesnesBmdounqkVEyAn1XOYgXvEgG4mh@[dpg-cpbm7jun7f5s73ffehi0-a.oregon-postgres.render.com/mak_database](http://dpg-cpbm7jun7f5s73ffehi0-a.oregon-postgres.render.com/mak_database) 

made codespace to work in https://silver-orbit-x77rqgp7gpw39pr4.github.dev/ 
 
Installing Prisma
	npm i typescript ts-node @types/node prisma --save-dev

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm i typescript ts-node @types/node prisma --save-dev

added 26 packages in 9s
npm notice
npm notice New minor version of npm available! 10.5.2 -> 10.8.0
npm notice Changelog: https://github.com/npm/cli/releases/tag/v10.8.0
npm notice Run npm install -g npm@10.8.0 to update!
npm notice
@MKrause-code ➜ /workspaces/codespaces-blank $
```
create a tsconfig.json

```json
{
    "compilerOptions": {
      "sourceMap": true,
      "outDir": "dist",
      "lib": ["esnext"],
      "esModuleInterop": true
    }
  }
```

###  [Prisma Overview](https://frontendmasters.com/courses/api-design-nodejs-v4/prisma-overview/) 
https://hendrixer.github.io/API-design-v4/lessons/intro-to-prisma/db-setup 

initialize Prisma
npx prisma init

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npx prisma init

✔ Your Prisma schema was created at prisma/schema.prisma
  You can now open it in your favorite editor.

Next steps:
1. Set the DATABASE_URL in the .env file to point to your existing database. If your database has no tables yet, read https://pris.ly/d/getting-started
2. Set the provider of the datasource block in schema.prisma to match your database: postgresql, mysql, sqlite, sqlserver, mongodb or cockroachdb.
3. Run prisma db pull to turn your database schema into a Prisma schema.
4. Run prisma generate to generate the Prisma Client. You can then start querying your database.

More information in our documentation:
https://pris.ly/d/getting-started

┌────────────────────────────────────────────────────────────────┐
│  Developing real-time features?                            	│
│  Prisma Pulse lets you respond instantly to database changes.  │
│  https://pris.ly/cli/pulse                                 	│
└────────────────────────────────────────────────────────────────┘
    
@MKrause-code ➜ /workspaces/codespaces-blank $

```

installed prisma extension to codespace

edit .env change DATABASE_URL to my External Database URL 
```env
DATABASE_URL="postgres://mak_database_user:KesnesBmdounqkVEyAn1XOYgXvEgG4mh@dpg-cpbm7jun7f5s73ffehi0-a.oregon-postgres.render.com/mak_database "
```

add server.ts
```ts
import express from 'express'


const app = express()


app.get('/', (req, res) => {
    console.log('express says hello')
    res.status(200)
    res.json({message: 'hello'})
})


export default app
```

and add index.ts
```ts
import app from './server'


app.listen(3001, () => {
    console.log('hello on http://localhost:3001')
})
```

package.json add to line 8
```json
"dev": "ts-node scr/index.ts"
```

mine does not look like this

### [Designing a Schema](https://frontendmasters.com/courses/api-design-nodejs-v4/designing-a-schema/) 
https://hendrixer.github.io/API-design-v4/lessons/data-modeling/design-a-schema 
go to https://www.framer.com/templates/chronos/ changelog
	going to make a schema for this app

https://hendrixer.github.io/API-design-v4/lessons/data-modeling/creating-models 


in schema.prisma add user schema 
```prisma
model User{
  id String @id @default(uuid())
  createdAt DataTime @default(now())
  username String @unique
  password String
}
```

### [Product Model](https://frontendmasters.com/courses/api-design-nodejs-v4/product-model/) 
https://hendrixer.github.io/API-design-v4/lessons/data-modeling/creating-models

make product model in schema.prisma 

```prisma
model Product{
  id String @id @default(uuid())
  createdAt DataTime @default(now())


  name String @db.VarChar(255)
  belongsToId String
  belongsTo User @relation(fields: [belongsToId], references: [id])
}
```

format npx
```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npx prisma format
Error: Unexpected non-whitespace character after JSON at position 10
```
I will fix that later

add products manually to user
```prisma
  products Product[]
```

### [Update & UpdatePoint Models](https://frontendmasters.com/courses/api-design-nodejs-v4/update-updatepoint-models/) 
https://hendrixer.github.io/API-design-v4/lessons/data-modeling/creating-models 
https://www.framer.com/templates/chronos/ 

add updates to schema.prisma 
```prisma
model Update{
  id String @id @default(uuid())
  createdAt DataTime @default(now())
  UpdatedAt DataTime


  title Stringbody String
}
```

and update status
```prisma
enum UPDATE_STATUS {
  IN_PROGRESS
  SHIPPED
  DEPRECATED
}
```

add connect UPDATE_STATUS to update
	and version and asset optional 
product stuff
```prisma
model Update{
  id String @id @default(uuid())
  createdAt DataTime @default(now())
  UpdatedAt DataTime


  title String
  body String
  status UPDATE_STATUS @default(IN_PROGRESS)
  version String?
  asset String?


  productId String
  product Product @relation(fields: [productId], references: [id])
}
```

add updates to product
```prisma
updates Update[]
```

new model, update point
```prisma
model UpdatePoint {
  id String @id @default(uuid())
  createdAt DateTime @default(now())
  updatedAt DateTime


  name String @db.VarChar(255)
  description String


  updateId String
  update Update @relation(fields: [updateId], references: [id])
}
```

### [Migrations](https://frontendmasters.com/courses/api-design-nodejs-v4/migrations/) 
https://hendrixer.github.io/API-design-v4/lessons/data-modeling/first-migrations 

Migrations:
teaches database what data looks like
also for moving data around

install
	npm i @prisma/client --save

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm i @prisma/client --save
npm ERR! code EJSONPARSE
npm ERR! path /workspaces/codespaces-blank/package.json
npm ERR! JSON.parse Unexpected non-whitespace character after JSON at position 10 while parsing near "\n\"scripts\":{\n  \"dev\": \"ts-node..."
npm ERR! JSON.parse Failed to parse JSON data.
npm ERR! JSON.parse Note: package.json must be actual JSON, not just JavaScript.

npm ERR! A complete log of this run can be found in: /home/codespace/.npm/_logs/2024-05-29T18_20_24_217Z-debug-0.log
```

### FIX package.json
https://frontendmasters.com/courses/api-design-nodejs-v4/prisma-overview/ 
ok I'm going to fix json now
rename package.json to package1.json so can generate a new package.json

generate new package.json
```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm init --yes
Wrote to /workspaces/codespaces-blank/package.json:

{
  "name": "codespaces-blank",
  "version": "1.0.0",
  "main": "index.js",
  "dependencies": {
	"acorn": "^8.11.3",
	"acorn-walk": "^8.3.2",
	"arg": "^4.1.3",
	"create-require": "^1.1.1",
	"diff": "^4.0.2",
	"make-error": "^1.3.6",
	"prisma": "^5.14.0",
	"ts-node": "^10.9.2",
	"typescript": "^5.4.5",
	"undici-types": "^5.26.5",
	"v8-compile-cache-lib": "^3.0.1",
	"yn": "^3.1.1"
  },
  "devDependencies": {},
  "scripts": {
	"test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": ""
}
```

fixed package.json
```json
{
  "name": "codespaces-blank",
  "version": "1.0.0",
  "main": "index.js",
   "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "ts-node scr/index.ts"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express":"^4.18.1"
  },
  "devDependencies": {
    "@types/node": "^20.12.13",
    "prisma": "^5.14.0",
    "ts-node": "^10.9.2",
    "typescript": "^5.4.5"
  }


}
```

try formatting prisma
```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npx prisma format
Prisma schema loaded from prisma/schema.prisma

Error: Prisma schema validation - (validate wasm)
Error code: P1012
error: Type "DataTime" is neither a built-in type, nor refers to another model, composite type, or enum.
  -->  prisma/schema.prisma:18
   |
17 |   id    	String	@id @default(uuid())
18 |   createdAt DataTime  @default(now())
   |
error: Type "DataTime" is neither a built-in type, nor refers to another model, composite type, or enum.
  -->  prisma/schema.prisma:26
   |
25 |   id    	String   @id @default(uuid())
26 |   createdAt DataTime @default(now())
   |
error: Type "DataTime" is neither a built-in type, nor refers to another model, composite type, or enum.
  -->  prisma/schema.prisma:42
   |
41 |   id    	String   @id @default(uuid())
42 |   createdAt DataTime @default(now())
   |
error: Type "DataTime" is neither a built-in type, nor refers to another model, composite type, or enum.
  -->  prisma/schema.prisma:43
   |
42 |   createdAt DataTime @default(now())
43 |   UpdatedAt DataTime
   |

Validation Error Count: 4
[Context: validate]

Prisma CLI Version : 5.14.0
```
new error, progress
miss type DataTime should be DateTime
fixed schema.prisma
```prisma
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema


// Looking for ways to speed up your queries, or scale easily with your serverless or edge functions?
// Try Prisma Accelerate: https://pris.ly/cli/accelerate-init


generator client {
  provider = "prisma-client-js"
}


datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}


model User{
  id String @id @default(uuid())
  createdAt DateTime @default(now())
  username String @unique
  password String
  products Product[]
}


model Product{
  id String @id @default(uuid())
  createdAt DateTime @default(now())


  name String @db.VarChar(255)
  belongsToId String
  belongsTo User @relation(fields: [belongsToId], references: [id])
  updates Update[]
}


enum UPDATE_STATUS {
  IN_PROGRESS
  SHIPPED
  DEPRECATED
}


model Update{
  id String @id @default(uuid())
  createdAt DateTime @default(now())
  UpdatedAt DateTime


  title String
  body String
  status UPDATE_STATUS @default(IN_PROGRESS)
  version String?
  asset String?


  productId String
  product Product @relation(fields: [productId], references: [id])
}


model UpdatePoint {
  id String @id @default(uuid())
  createdAt DateTime @default(now())
  updatedAt DateTime


  name String @db.VarChar(255)
  description String


  updateId String
  update Update @relation(fields: [updateId], references: [id])
}
```
try formatting angina
```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npx prisma format
Prisma schema loaded from prisma/schema.prisma
Formatted /workspaces/codespaces-blank/prisma/schema.prisma in 40ms 🚀
```

success!

```
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema


// Looking for ways to speed up your queries, or scale easily with your serverless or edge functions?
// Try Prisma Accelerate: https://pris.ly/cli/accelerate-init


generator client {
  provider = "prisma-client-js"
}


datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}


model User {
  id        String    @id @default(uuid())
  createdAt DateTime  @default(now())
  username  String    @unique
  password  String
  products  Product[]
}


model Product {
  id        String   @id @default(uuid())
  createdAt DateTime @default(now())


  name        String   @db.VarChar(255)
  belongsToId String
  belongsTo   User     @relation(fields: [belongsToId], references: [id])
  updates     Update[]
}


enum UPDATE_STATUS {
  IN_PROGRESS
  SHIPPED
  DEPRECATED
}


model Update {
  id        String   @id @default(uuid())
  createdAt DateTime @default(now())
  UpdatedAt DateTime


  title   String
  body    String
  status  UPDATE_STATUS @default(IN_PROGRESS)
  version String?
  asset   String?


  productId   String
  product     Product       @relation(fields: [productId], references: [id])
  UpdatePoint UpdatePoint[]
}


model UpdatePoint {
  id        String   @id @default(uuid())
  createdAt DateTime @default(now())
  updatedAt DateTime


  name        String @db.VarChar(255)
  description String


  updateId String
  update   Update @relation(fields: [updateId], references: [id])
}
``` 
look how pretty

### back to [Migrations](https://frontendmasters.com/courses/api-design-nodejs-v4/migrations/) 
https://hendrixer.github.io/API-design-v4/lessons/data-modeling/first-migrations 

Migrations:
teaches database what data looks like
also for moving data around

install
	npm i @prisma/client --save

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm i @prisma/client --save

added 65 packages, and audited 92 packages in 7s

12 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```
works now

run the migration:
npx prisma migrate dev --name init

to reset (don't need to do this)
npx prisma migrate –reset\


```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npx prisma migrate dev --name init
Environment variables loaded from .env
Prisma schema loaded from prisma/schema.prisma
Datasource "db": PostgreSQL database "mak_database", schema "public" at "dpg-cpbm7jun7f5s73ffehi0-a.oregon-postgres.render.com"

Applying migration `20240529185154_init`

The following migration(s) have been created and applied from new schema changes:

migrations/
  └─ 20240529185154_init/
	└─ migration.sql

Your database is now in sync with your schema.

✔ Generated Prisma Client (v5.14.0) to ./node_modules/@prisma/
client in 109ms
```

now have a migrations folder


## Routes & Middleware
### [Defining Routes](https://frontendmasters.com/courses/api-design-nodejs-v4/defining-routes/) 
https://hendrixer.github.io/API-design-v4/lessons/routes-and-middleware/creating-routes 

make new file router.ts in scr folder
```ts
import {Router} from 'express'


const router = Router()
```

app is entire API, 
router is a subpart of the API

make product
```ts
/*--------------------Product------------------*/
router.get('/product', () => {})
router.get('/product/:id', () => {})
router.put('/product/:id', () => {})
router.post('/product', () => {})
router.delete('/product/:id', () => {})
```

same for update
```ts
/*--------------------Update------------------*/
router.get('/update', () => {})
router.get('/update/:id', () => {})
router.put('/update/:id', () => {})
router.post('/update', () => {})
router.delete('/update/:id', () => {})
```

same for update point
```ts
/*--------------------Update Point------------------*/
router.get('/updatepoint', () => {})
router.get('/updatepoint/:id', () => {})
router.put('/updatepoint/:id', () => {})
router.post('/updatepoint', () => {})
router.delete('/updatepoint/:id', () => {})
```

### [Importing the Application Router](https://frontendmasters.com/courses/api-design-nodejs-v4/importing-the-application-router/) 
https://hendrixer.github.io/API-design-v4/lessons/routes-and-middleware/creating-routes 

making route

router.ts
```ts
export default router
```
server.ts
```ts
import router from './router'
.
.
.
app.use('/api', router)
```
now need /api to get to router 

### [Testing the API with Thunder Client](https://frontendmasters.com/courses/api-design-nodejs-v4/testing-the-api-with-thunder-client/) 
https://hendrixer.github.io/API-design-v4/lessons/routes-and-middleware/middleware 

get VS code plugin Thunder Client for codespace
	used to test out API calls 

open thunder client 
	New request 
	GET
	(can't seem to be able to edit request, It works now)
	http://localhost:3001/api/product

Does not work, API is pinging 

add a message to get send (in product router.ts)
```ts
router.get('/product', (req, res) => {
    res.json({message: 'hello'})
})
```
start server 
	npm run dev

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm run dev

> codespaces-blank@1.0.0 dev
> ts-node scr/index.ts

node:internal/modules/cjs/loader:1148
  throw err;
  ^

Error: Cannot find module './index.ts'
Require stack:
- /workspaces/codespaces-blank/scr/imaginaryUncacheableRequireResolveScript
	at Module._resolveFilename (node:internal/modules/cjs/loader:1145:15)
	at Function.resolve (node:internal/modules/helpers:190:19)
	at requireResolveNonCached (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:549:16)
	at getProjectSearchDir (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:519:40)
	at phase3 (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:267:27)
	at bootstrap (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:47:30)
	at main (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:33:12)
	at Object.<anonymous> (/workspaces/codespaces-blank/node_modules/ts-node/dist/bin.js:579:5)
	at Module._compile (node:internal/modules/cjs/loader:1358:14)
	at Module._extensions..js (node:internal/modules/cjs/loader:1416:10) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
	'/workspaces/codespaces-blank/scr/imaginaryUncacheableRequireResolveScript'
  ]
}

Node.js v20.13.1
```
more stuff to fix
another miss type
package.ts, scr → src

try 2

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm run dev

> codespaces-blank@1.0.0 dev
> ts-node src/index.ts

hello on http://localhost:3001/
```
problem fixed 

open thunder client 
	New request 
	GET
	http://localhost:3001/api/product

Status: 200 OK	Size: 19 Bytes	Time: 8 ms	response
```
{
  "message": "hello"
}
```




### [Middleware](https://frontendmasters.com/courses/api-design-nodejs-v4/middleware/) 
https://hendrixer.github.io/API-design-v4/lessons/routes-and-middleware/middleware 

Middleware: functions that can run right before handlers

install some middleware

morgan 
	npm i morgan --save

```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm i morgan --save

added 5 packages, and audited 97 packages in 765ms

12 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

add morgan to server.ts
```ts
import morgan from 'morgan'


const app = express()


app.use(morgan('dev'))
```

start the server
```terminal
@MKrause-code ➜ /workspaces/codespaces-blank $ npm run dev

> codespaces-blank@1.0.0 dev
> ts-node src/index.ts

hello on http://localhost:3001/
```

open thunder client 
	New request 
	GET
	http://localhost:3001/api/product

sent back in terminal
```terminal
GET /api/product 200 1.503 ms - 19
```


### [Creating a Custom Middleware](https://frontendmasters.com/courses/api-design-nodejs-v4/creating-a-custom-middleware/) 

server.ts
```ts
app.use(express.json())
app.use(express.urlencoded({extended: true}))
```
lets user send stuff

make own middleware 
server.ts
```ts
/*custom middleware*/
app.use((req, res, next) => {
    req.sh_secret = 'cat'
    next()
})
```
router.ts
```ts
router.get('/product', (req, res) => {
    res.json({message: req.sh_secret})
})
```
send secret as message

stop and start server
```terminal
^C
@MKrause-code ➜ /workspaces/codespaces-blank $ npm run dev

> codespaces-blank@1.0.0 dev
> ts-node src/index.ts

hello on http://localhost:3001/
```

open thunder client 
	New request 
	GET
	http://localhost:3001/api/product

Status: 200 OK	Size: 17 Bytes	Time: 9 ms
{
  "message": "cat"
}

middleware change request object, middleware came first in code 

can end response (server.ts)
```ts
/*end request, do not go to further route*/
app.use((req, res, next) => {
    res.status(401)
    res.send('Nope')
})
```


# Tasks
Log into your AWS server. Use your registered subdomain with dynamic DNS if you have completed[ Week 2 of the AWS Server Setup](https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/docs/AWS-EC2-Setup.md#week-3), otherwise you can use the public IPv4 address.

Create a directory in your assignments folder and commit your work there. <repo_root> is wherever you cloned the monorepo upper-division-cs on your AWS server.

cd <repo_root>/web24-wi/assignments/<your_github_username>
mkdir -p infra/week3
cd infra/week3

Create an Express API server in here, which we started in class together on Thursday, January 25th, following these notes and[ in these Discord messages](https://discord.com/channels/1025093480848035850/1195432037818040391/1200188847640821760).
https://hendrixer.github.io/API-design-v4/ 

* Install Postgres via a docker container following[ Week 3 of the AWS Server Setup](https://github.com/TheEvergreenStateCollege/upper-division-cs/blob/main/web-24wi/docs/AWS-EC2-Setup.md#week-3).
* Add Prisma data mappings and migrations up to and including this video https://frontendmasters.com/courses/api-design-nodejs-v4/migrations/
  * Use your local Postgres URL at localhost:5432 instead of the render.com platform
* Add custom middleware to your Express API server up to and including this video https://frontendmasters.com/courses/api-design-nodejs-v4/creating-a-custom-middleware/ 
* Start your database a systemd unit file.
  * [Example of starting any dockerized service with systemd](https://blog.container-solutions.com/running-docker-containers-with-systemd)
  * [@poperigby's systemd example for running any unix command](https://discord.com/channels/1025093480848035850/1195432037818040391/1199074394505486346) this is almost enough, but we want to add[ restarting if the service crashes](https://freshman.tech/snippets/linux/auto-restart-systemd-service/).
* UPDATE: Don't worry about making a systemd file for the API server with node/npm. The original version of this assignment asked you to do this, but there are issues with using `nvm` in a production deploy when it is meant for single-user installs. We are investigating dockerizing the API service.
Commit and push these changes on a branch to the monorepo, create a pull request. Ask a classmate to be a reviewer.

# Instructions

## Discord instructions

We'll be following these Express API notes for today
https://hendrixer.github.io/API-design-v4/lessons/intro-to-express/easy-mode-with-express
Easy Mode with Express – API Design with Node.js V4
Learn to build APIs with Node.js

 On your AWS server
```terminal 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
. ~/.nvm/nvm.sh
nvm install v20
npm i -g pnpm
```


```terminal 
	# make and change into an assignment directory for today
mkdir -p <repo_root>/web-24wi/assignment/ppham/week3/api-server
cd -p <repo_root>/web-24wi/assignment/ppham/week3/api-server
pnpm init
pnpm i express
vim server.js
```


paste in the express server from the notes above
```terminal 
# create the hello world placeholder
mkdir -p pages
vim pages/index.html # add hello world in this file
node server.js
```
then in your browser try  http://<YOUR_SUBDOMAIN>.arcology.builders:5000


Express URL route parameters
https://expressjs.com/en/guide/routing.html

Paul Pham — 01/25/2024 2:34 PM
What we're working on now:

* Continue copying google search results and pasting them into files that match this directory structure
```terminal 
├── package.json
├── pages
│   ├── index.html
│   ├── search-hit-1.html
│   ├── search-hit-2.html
│   └── search-hit-3.html
├── pnpm-lock.yaml
└── server.js
```
Add the following lines to your server.js to handle another route, with a route parameter :hit
```terminal 
// Return search hit given :hit  URL route parameters
app.get("/search-hit/:hit", (req, res) => {
  // sending back an HTML file that a browser can render on the screen.
  res.sendFile(path.resolve(`pages/search-hit-${req.params.hit}.html`));
});
```
You can use tmux to run server.js in one pane and edit it with vim in another pane
Restart your node server.js (Ctrl +C to kill the existing process, then run it again)

In your browser, you want to try and get all these search hits by trying
```
http://<YOUR_SUBDOMAIN>.arcology.builders/search-hit/1
http://<YOUR_SUBDOMAIN>.arcology.builders/search-hit/2
http://<YOUR_SUBDOMAIN>.arcology.builders/search-hit/3
```

To install tmux
sudo apt install -y tmux

Paul Pham — 01/25/2024 2:56 PM
```terminal
sudo apt install -y tree
```

will give you a terminal filesystem visualizer
Here's a quick tutorial on using vim to create the search-hit-x.html

```terminal
vim pages/search-hit-1.html
# press i to enter INSERT mode
# in a browser, inspect google search results
# hover over div's until it highlights in blue the search result you want
# right click and choose copy -> innerHTML or copy -> Element
# return to your VIM window
# Ctrl + V or Cmd + V to paste
# :wq   in vim to write quit
```

If your node server.js process is a zombie because AWS disconnected you, you can grep for the process ID and kill it.
```
ps -a | grep node
```

you'll get a number, like 10026 
then you kill it with
```
sudo kill -KILL <pid>
```

and then try again
```
node server.js
```

in your api server directory.
To let you maintain visibility of your long-running node server.js process, consider using tmux are listed above.

## wiki page of info
[wiki page for Infrastructure Backend 25Jan](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Infrastructure-Backend-25Jan)