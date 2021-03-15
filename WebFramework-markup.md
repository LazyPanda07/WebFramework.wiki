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

Webframework also supports route parameters. You can describe route as follow "route": "init/{string:type}". Now your executor manage all routes with /init/any_text. You can access to any_text through request variable in doGet, doPost, doDelete, doPut, doPatch.
