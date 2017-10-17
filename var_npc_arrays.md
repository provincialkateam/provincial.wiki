# Массивы описания NPC (Павлово) #

**Где объявлена:** [Group NPC/npc_editor](https://bitbucket.org/eto_project/eto/src/302672c17d38d843ac7514f44147605ced6845fc/Group%20NPC/npc_editor.vb?at=master)

Информация по NPC хранится в массивах, всего их используется 5:

* **$npcName** - имя NPC.
* **$npcSurName** - фамилия NPC.
* **grupNPC** - взаимоотношения с ГГ.
* **grupTipe** - группа, в которой состоит NPC.
* **npcdick** - двойственная переменная: 0 - девушка, больше 0 - парень, цифра - размер члена.

Инициализация массивов происходит в начале игры в локации **begin** с помощью [функций для работы с NPC](https://bitbucket.org/eto_project/eto/wiki/func_npc_editor).

**Группы NPC:**

* *-1 - Изгои*
* *0 - Одиночки*
* *1 - Ботаники*
* *2 - Спортики*
* *3 - Крутые*
* *4 - Гопники*

**[На главную](https://bitbucket.org/eto_project/eto/wiki/Home)**