
### Create the workspace

```
create-nx-workspace angular-core-workshop --npmScope=workshop
```

### Follow the prompts
```
What to create in the new workspace angular

Application name dashboard

Default stylesheet format SASS(.scss)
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

1. Install server dependencies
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