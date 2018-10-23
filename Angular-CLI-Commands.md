
## Generate Libs


```
ng g lib core-data
```


```
ng g lib material
```


```
ng g lib ui-login -p=ui
```


```
ng g lib ui-toolbar -p=ui
```


## Generate Components

```
ng g m home --routing
```

```
ng g c home
```

```
ng g m projects --routing
```

```
ng g c projects
```

```
ng g m customers --routing
```

```
ng g c customers
```

## Generate Core Data

```
ng g s projects/projects --project core-data
```

```
ng g i projects/project --project core-data
```

```
ng g s customers/customers --project core-data
```

```
ng g i customers/customer --project core-data
```

```
ng g s auth/auth --project core-data
```

```
ng g s notifications/notifications --project core-data
```

```
ng g p status/status --project core-data
```

```
ng g s error/error-interceptor --project core-data
```

## Generate UI Libs

```
ng g c login --project ui-login
```

```
ng g c toolbar --project ui-toolbar
```
