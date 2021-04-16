# Setup

#### Create new directory for the project and enter into it

```bash
mkdir typescript-crud-api
cd typescript-crud-api
```

#### Git

```
git init -b main
```

```bash
code .gitignore
```

```
node_modules/
build/
.env
```

#### Initialize node

```bash
yarn init --yes
```

#### Add TypeScript

```bash
yarn add typescript --dev
```

```bash
code tsconfig.json
```

```json
{
  "compilerOptions": {
    "lib": ["es5", "es6", "dom"],
    "target": "es6",
    "module": "commonjs",
    "moduleResolution": "node",
    "outDir": "./build",
    "rootDir": "./src",
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "esModuleInterop": true,
    "resolveJsonModule": true
  }
}
```

#### Create application root file

```bash
mkdir ./src
code ./src/index.ts
```

```javascript
console.log('Application is up and running!');
```

#### Add nodemon and concurrently to automate (re)building at development

```bash
yarn add nodemon concurrently
```

```bash
code package.json
```

```javascript
  ...
  "license": ...,
  "scripts": {
    "dev": "concurrently npm:start:*",
    "start:build": "tsc -w",
    "start:server": "nodemon ./build/index.js",
    "start": "node ./build/index.js",
    "build": "tsc",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  ...
```

```bash
yarn dev
```

We should see "Application is up and running!" on terminal output (maybe a restart will be required for the first run).

#### Commit

```bash
git add .
git commit -m "Setup"
```

#### Next step: [Express](02-Express)
