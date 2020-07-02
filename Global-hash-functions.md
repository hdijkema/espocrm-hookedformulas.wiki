### Global\Set

`Global\Set(KEY, VALUE)`

Stores the value globally. This can e.g. be used when a recalculation is triggered during 'afterSave' and we don't want to get into an endless save loop.

Example:
```javascript
// For an entity Entity

begin:afterSave

  // If we get saved in OtherEntity during the recalculation process, 
  // we don't want to trigger another recalculation

  $key = string\concatenate('my-entity-guard-', id);
  ifThenElse(Global\IsSet($key),
     log('info', 'prevent recursion');
     ,
     Global\Set($key, true);
     record\recalculate('OtherEntity', 'year=', year);
     Global\Unset($key);
  );
 
end:afterSave
```