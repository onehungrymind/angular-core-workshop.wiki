
### Create the workspace

```
create-nx-workspace angular-core-workshop
```

### Update nx.json
```
{
  "npmScope": "workshop",
  "implicitDependencies": {
    "angular.json": "*",
    "package.json": "*",
    "tsconfig.json": "*",
    "tslint.json": "*",
    "nx.json": "*"
  },
  "projects": {
  }
}
```

### Set default styles preprocessor
```
ng config schematics.@nrwl/schematics:component.styleext scss
```

### Create the dashboard app

```
ng g app dashboard --routing -p=app --style=scss
```

### Add Angular Material

```
ng add @angular/material
```

### Running the app

```
ng serve
```

```
ng serve --project=dashboard
```

```
ng test
```

```
ng build 
```

## Important!

1. Copy `server` folder into workspace root from `RESOURCES`

2. Install server dependencies
```
npm i --save-dev concurrently json-server jsonwebtoken`
```

3. Update package.json
```
"server:all": "concurrently \"npm run server\" \"ng serve\" \"npm run server:auth\"",
"server:auth": "node server/server.js",
```

4. Copy `styles.scss` from `RESOURCES` into `app/dashboard/src`
5. Copy `assets` from `RESOURCES` into `app/dashboard/src`