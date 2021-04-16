# Validations

#### Add express-rate-limit

```bash
yarn add express-rate-limit
yarn add @types/express-rate-limit --dev
```

#### Create middleware

```bash
mkdir ./src/middlewares
code ./src/middlewares/rateLimiter.ts
```

```javascript
import rateLimit from 'express-rate-limit';

export const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100,
  message: {
    status: 429,
    message: 'Too many requests, please try again later.',
  },
});
```

#### Add middleware to app

```bash
code ./src/app.ts
```

```javascript
...
import { rateLimiter } from './middlewares/rateLimiter';

export const app = async (port: number) => {
  ...
  app.use(cors());
  app.use(rateLimiter);
  ...
};
```

#### Test application

```bash
yarn dev
```

```bash
curl "http://localhost:4000/articles?[1-101]"
# ...
# {"status":429,"message":"Too many requests, please try again later."}
```

#### Commit

```bash
git add .
git commit -m "Rate Limit"
```

#### Next step: [Seed](07-Seed)
