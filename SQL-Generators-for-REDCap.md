Any site administrator who has access to REDCap databases can choose to write custom SQL generators that can generate queries for REDCap data.

In sitealgo, you may add functions to `rc_sql_gen.py` which look like this:

```
def gen_X(options):

   # Returns the SQL query
   def generate():
       … generate an SQL query for X using options
       return query
  
   # Validates options
   def validate():
       return {
          "valid": False, 
          "error": "a field is missing in sql-options"
       }
       [OR]
       return {"valid": True}

   ret = {
       "generate": generate,
       "validate": validate
   }
   return ret
```