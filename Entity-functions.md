## Introduction

These functions relate to complete entities. Although very convenient to use, they will generally be much slower than the [record\*](Record%20functions) equivalents. For more information on the EspoCRM record functions these functions are derived from, [see here](https://docs.espocrm.com/administration/formula/#recordfindrelatedmany).

See also the [Attr](Main-functions#n1) and the [SetAttr](Main-functions#n1) functions in the main section.

### Entity\GetMany

`ENTITY = Entity\Get(ENTITY-TYPE, ID)`

Returns the entity of type 'entity-type' for the given id, or null if non existent.

Example:

```javascript
$account_id = account.id;
$account = Entity\Get('Account', $account_id);
setAttr($account, 'lastRead', datetime\now());
logAdd(log, 'info', 'Account: ', attr($account, 'name'));
entity\save($account);
```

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

### Entity\GetRelated

`LIST-OF-ENTITY = Entity\GetRelated(ENTITY-TYPE, LINK, LIMIT, [ORDER_BY, ORDER, KEY1, VALUE1, KEY2, VALUE2 ...])`

Example:

```javascript
logAdd(log, 'info', 'Contact ', name, ' has following stores');
$stores = Entity\GetRelated('Contact', 'accounts', 10000, 'lastName', 'asc', 'accountType=', 'store');
$n = array\length($stores);
$i = 0;
while($i < $n,
  $store = array\at($stores, $i);
  logAdd(log, 'info', 'Store - ', attr($store, 'name'));
  $i = $i + 1;
);
```


