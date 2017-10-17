# Функция "relations"#
**Расположение кода:**  [zz_temporary/zz_funcs](https://bitbucket.org/eto_project/eto/src/1f279620cd9d6075922941597dbc853c83007d31/zz_temporary/zz_funcs.vb?at=master)

**Для чего:** функция возвращает текстовое описание отношений: 
```
#!vb.net
$zz_rel[0] = 'плохие отношения'
$zz_rel[1] = 'напряженные отношения'
$zz_rel[2] = 'нормальные отношения'
$zz_rel[3] = 'хорошие отношения'
$zz_rel[4] = 'отличные отношения'
$result = '<br>У вас ' + $zz_rel[iif(args[1]/20>4,4,args[1]/20)] + '.'
killvar '$zz_rel'
```

**Как использовать:**

**func('zz_funcs','relations',числовое_значение_отношений)**

Числовое значение отношений находится в границах 0-100.

**[На главную](https://bitbucket.org/eto_project/eto/wiki/Home)**