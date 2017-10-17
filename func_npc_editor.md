# Функции для работы с NPC (Павлово) #

**Расположение кода:**  [Group NPC/npc_editor](https://bitbucket.org/eto_project/eto/src/302672c17d38d843ac7514f44147605ced6845fc/Group%20NPC/npc_editor.vb?at=master)

### init ###

Данные по NPC хранятся в [массивах](https://bitbucket.org/eto_project/eto/wiki/var_npc_arrays). Массивы NPC заполняются в начале игры:

```
#!vb.net

gs 'npc_editor','init'
```

Функция служебная и нигде, кроме локации **begin** использоваться не должна!


### get_npc_profile ###

Функция для вывода полного профиля NPC - полное имя, фото, описание, группа, взаимотношения с ГГ.

**Как использовать:**

```
#!vb.net

gs 'npc_editor','get_npc_profile',номер_NPC
```

Для обслуживания созданы функции get_npc_text, get_npc_link, get_npc_group. Могут использоваться отдельно от функции get_npc_profile.

### get_npc_text ###

Возвращает описание NPC - текст вынесен с массивов и хранится прямо в коде.

**Как использовать:**

```
#!vb.net

func('npc_editor','get_npc_text',номер_NPC)
```

### get_npc_link ###

Формирует и возвращает ссылку на профиль NPC.

**Как использовать:**

```
#!vb.net

func('npc_editor','get_npc_link',номер_NPC)
```

### get_npc_group ###

Возвращает текущую группу, в которой состоит NPC.

**Как использовать:**

```
#!vb.net

func('npc_editor','get_npc_group',номер_NPC)
```

Также используется функция для вывода взаимоотношений с ГГ - [relations](https://bitbucket.org/eto_project/eto/wiki/func_relations).


### make_npc_group ###
Для вывода всей группы NPC используется функция make_npc_group. Может принимать вид процедуры или функции.

**Как использовать:**

```
#!vb.net

func('npc_editor','get_npc_group',id_группы,функция_процедура,разделитель)
! или
gs 'npc_editor','get_npc_group',id_группы,функция_процедура,разделитель
```

* id_группы - номер [группы NPC](https://bitbucket.org/eto_project/eto/wiki/var_npc_arrays).
* функция_процедура - флаг, обозначающий, как вернуть результат выполнения: как процедуру **gs** - 0 (по умолчанию), как результат выполнения функции **func** - 1.
* разделитель - если надо вывести членов группы NPC в "столбик" - 0 (по умолчанию), если в строчку - 1.

**Примеры:**

```
#!vb.net

! Выводим список всех спортсменов в строчку:
gs 'npc_editor','get_npc_group',2,0,1
! Выводим список всех гопников в столбик:
gs 'npc_editor','get_npc_group',4
```

**[На главную](https://bitbucket.org/eto_project/eto/wiki/Home)**