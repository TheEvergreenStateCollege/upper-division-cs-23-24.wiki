[Back](https://github.com/TheEvergreenStateCollege/upper-division-cs/wiki/Riley-Dev-Diary) <br />
### Infrastructure
<details>
<summary>HW 3</summary>
So coming back to this way later, I was able to implement my prisma schema into my final project, specifically to my project and my goals with it. It saves a user model like the username and password, as well as a word model that is used in the user model. This is because I want each user to have a list of favorite words they have. I followed along the tutorial and was able to create typescript handlers for both my words model, as well as the user model. I was having issues getting these actually working, but a couple months back Paul, Duc, Torsten and I were able to get it working(ish) in an 4 hour discord call!

```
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
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  username  String   @unique
  password  String
  Word      Word[]
}

model Word {
  id        Int      @id @default(autoincrement())
  createdAt DateTime @default(now())
  name      String   @db.VarChar(255)
  define    String
  language  String
  authorId  Int
  User      User     @relation(fields: [authorId], references: [id])
}
```

```
import { Router } from "express";
import { body, validationResult } from "express-validator"
import { createWord, deleteWord, getOneWord, getWords } from './handlers/words';
import { getAllUsers } from './handlers/users';
import { create } from "domain";
const path = require('path');
const router = Router();


const wordValidators = [
  body('name').isString(),
  body('define').isString(),
  body('language').isString(),
  body('authorId').isNumeric(),
]
const deleteValidator = [
  body('id').isNumeric()
]

router.get('/word', getWords);
router.get('/word/:name', getOneWord);
router.post('/word', ...wordValidators,
  createWord
);

router.delete('/word', ...deleteValidator,
  deleteWord
);

export default router;
```

```
import prisma from "../db";
import { Word } from '@prisma/client';
import { Request, Response } from 'express';
import { validationResult } from "express-validator";

export const getOneWord = async ( req: Request, res: Response ) => {
    const word = await prisma.word.findFirst({
      where: {
        authorId: Number(req.user!.id)
      }
    });
  
    res.json({ data: word });
}

export const getWords = async ( req: Request, res: Response ) => {
    const allWords = await prisma.word.findMany({
      where: {
        authorId: Number(req.user!.id)
      }
    });
    res.json({ data: allWords });
}

export const deleteWord = async ( req: Request, res: Response ) => {
    const deleted = await prisma.word.delete({
        where: {
            id:Number(req.user!.id)
        }
    });
    res.json({ data: deleteWord });
}

export const createWord = async ( req: Request, res: Response ) => {
    const errors = validationResult(req);
  
    
    if (!errors.isEmpty()) {
      res.statusCode = 400;
      res.json({ errors: errors.array() });
    }

    const word = await prisma.word.create({
        data: {
          name: req.body.name,
          define: req.body.define,
          language: req.body.language,
          authorId: Number(req.user!.id),
        }
      });
      res.json({ data: word });
}
```

![Screenshot 2024-06-12 154637](https://github.com/TheEvergreenStateCollege/upper-division-cs/assets/115034721/fe0d1763-1767-4906-8765-44aba9f6cf5b)


</details>

<details>
<summary>HW 6</summary>
Description </br />
Image
</br />
</details>

<details>
<summary>HW 8</summary>
Description </br />
Image
</br />
</details>