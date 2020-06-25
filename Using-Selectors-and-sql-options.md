### Selectors and sql-options

A selector defines criteria on which data is selected (from any data source) and is a part of the LEAP API.

There are three main types of selectors:

#### 1. Simple selector
```
selector = "[field1] = 1 and [field2] < 1960"
```

#### 2. Selector for `getData` REDCap endpoint
```
selector = {
"type": "default",  
"filter": "[field1] = 1 and [field2] < 1960",
"fields": ["field3", "field4"] or "field5"
}
```

#### 3. Selector for `getQueryResult` REDCap endpoint
``` 
selector = {
"type": "sql", 
"sql_func": "count", 
"sql_options": {...}
}
```

Here, `sql_options` can contain any object that the [SQL generator function](https://github.com/leap-project/leap/wiki/SQL-Generators-for-REDCap) will require.
