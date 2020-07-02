## Introduction

These functions relate to complete entities. Although very convenient to use, they will generally be much slower than the [record\*](Record%20functions) equivalents. For more information on the EspoCRM record functions these functions are derived from, [see here](https://docs.espocrm.com/administration/formula/#recordfindrelatedmany).

### Entity\GetMany

`LIST-OF-ENTITY = Entity\GetMany(ENTITY-TYPE, LIMIT, [ORDER_BY, ORDER, KEY1, VALUE1, KEY2, VALUE2 ...])`

Example:

```javascript
$entities = Entity\GetMany('Contact', 100, 'lastName', 'asc', 'code!=', '99');
$n = array\length($entities);
$i = 0;
while($i < $n,
  $c = array\at($entities, $i);
  logAdd(log, 'info', 'contact - ', attr($c, 'name'));
  $i = $i + 1;
);
```

### Entity\GetRelatedMany

`LIST-OF-ENTITY = Entity\GetRelatedMany(ENTITY-TYPE, LINK, LIMIT, [ORDER_BY, ORDER, KEY1, VALUE1, KEY2, VALUE2 ...])`

Example:

```javascript
logAdd(log, 'info', 'Contact ', name, ' has following stores');
$entities = Entity\GetRelatedMany('Contact', 'accounts', 100, 'lastName', 'asc', 'accountType=', 'store');
$n = array\length($entities);
$i = 0;
while($i < $n,
  $store = array\at($entities, $i);
  logAdd(log, 'info', 'Store - ', attr($store, 'name'));
  $i = $i + 1;
);
```
