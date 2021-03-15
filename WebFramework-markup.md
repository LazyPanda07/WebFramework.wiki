All executors must be described as follows: 
```yaml
{ 
  "ExecutorName": { 
    "route": "/urlRoute", 
    "loadType": "initialization or dynamic", 
    "initParameters": { 
      "key": "value", 
      "anotherKey": "anotherValue" 
    } 
  } 
}
```

Example: 
```yaml
{
  "Authorization": {
    "route": "/authorization",
    "loadType": "initialization"
  },
  "DynamicForm": {
    "route": "/dynamic/form",
    "loadType": "dynamic"
    "initParameters": {
      "firstType": "authorization",
      "secondType": "registration"
    }
  }
}
```