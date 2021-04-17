# Deploy

#### Create new app

```bash
heroku create
```

#### Add Postgres

```bash
heroku addons:create heroku-postgresql:hobby-dev
```

#### Config

```bash
heroku config:set \
       APP_URL="https://`heroku domains | grep herokuapp.com`" \
       TYPEORM_DRIVER_EXTRA='{"ssl":{"rejectUnauthorized":false}}' \
       TYPEORM_ENTITIES='build/entity/*.js' \
       TYPEORM_SYNCHRONIZE=true \
       TYPEORM_URL=`heroku config:get DATABASE_URL`
```

#### Deploy

```bash
git push heroku main
```

#### Seed database

```bash
heroku run yarn seed
```

#### Open

```bash
heroku open
```
