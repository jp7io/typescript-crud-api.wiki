# Associations

#### Create entity for Author

```bash
code ./src/entity/Author.ts
```

```javascript
import { Entity, Column, PrimaryGeneratedColumn, OneToMany } from 'typeorm';
import { Article } from './Article';

@Entity()
export class Author {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany((type) => Article, (article) => article.author, {
    cascade: ['insert', 'update'],
  })
  articles: Article[];
}
```

#### Include Author association in Article entity

```bash
code ./src/entity/Article.ts
```

```javascript
import { ..., ManyToOne } from 'typeorm';
import { Author } from './Author';

@Entity()
export class Article {
  ...

  @ManyToOne((type) => Author, (author) => author.articles, {
    onDelete: 'CASCADE',
  })
  author: Author;
}
```
#### Create authors router

```bash
code ./src/routes/authors.ts
```

```javascript
import { Router } from 'express';
import { authorsController } from '../controllers/authors';

export const authorsRoutes = (router: Router) => {
  const { findAll, findOne, create, update, remove } = authorsController();

  router.get('/authors', findAll);
  router.get('/authors/:id', findOne);
  router.post('/authors', create);
  router.put('/authors/:id', update);
  router.delete('/authors/:id', remove);

  return router;
};
```

#### Create authors controller

```bash
code ./src/controllers/authors.ts
```

```javascript
import { getRepository } from 'typeorm';
import { Author } from '../entity/Author';
import { recordsController } from './records';

export const authorsController = () => {
  const repository = getRepository(Author);

  return recordsController<Author>(repository);
};
```

#### Allow relations in records controller

```bash
code ./src/controllers/records.ts
```

```javascript
  ...
  const findAll = async (...) => {
    ...
    const results = await repository.find(req.query);
    ...
  });

  const findOne = async (...) => {
    ...
    const results = await repository.findOne(..., req.query);
    ...
  });
  ...
```

#### Add authors routes to Express

```
code ./src/app.ts
```

```javascript
...
import { articlesRoutes } from './routes/articles';
import { authorsRoutes } from './routes/authors';

  ...
  app.use(articlesRoutes(router));
  app.use(authorsRoutes(router));
  ...
```

#### Test application

```bash
yarn dev
```

```bash
curl -X POST  -H "Content-Type: application/json" \
-d '{"name":"Author Name"}' \
http://localhost:4000/authors
# {"name":"Author Name","id":1}
```

```bash
curl -X POST  -H "Content-Type: application/json" \
-d '{"title":"Article With Author", "text":"Article Text", "author":1}' \
http://localhost:4000/articles
# {"title":"Article With Author","text":"Article Text","author":1,"id":2}
```

```bash
curl "http://localhost:4000/articles?relations[]=author"
# [{...},{"id":2,"title":"Article With Author","text":"Article Text","author":{"id":1,"name":"Author Name"}}]
```

#### Commit

```bash
git add .
git commit -m "Associations"
```

#### Next step: [Validations](05-Validations)
