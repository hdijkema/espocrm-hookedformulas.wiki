### Record\Recalculate

`BOOL = Record\Recalculate(ENTITY_TYPE, CONDITION_KEY1, VALUE1, ...)`

Triggers recalculation of the records of ENTITY_TYPE that satisfy the conditions. It does this by setting the 'modifiedAt' attribute of the record and saving the record, which will trigger the 'beforeSave' and the 'afterSave' hooks of the ENTITY_TYPE, thus making it recalculate.

Returns false if something went wrong.

Example
```javascript
Record\Recalculate('RelatedTotals', 'year=', 2020);
```

