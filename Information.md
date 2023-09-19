# Character Info

For add a character info use `CharacterInfo` class. CharacterInfo is a class that contains essential information about a character and used for rename, change age, etc.

## Add Character Info

(**code-snippets**: `DR_CharacterAdd`)

```renpy
default chI = CharacterInfo(name = "Name", sname = "Surname", age = 18, 
    other_values ={
        story: __("Story.")
    },
    # Read more into Relaction
    relationships = {
        mc : relactions["boyfriend"],
    }
)
define ch = Character("{b}[chI.name]{/b}", color="#0702ff", who_outlines=[(2,"#000000")], what_prefix="\"", what_suffix="\"", what_outlines=[(2,"#000000")])
```

### Other Values

use `get`, `set`, `remove` to modify them

### Relationships

Red more here: [Relaction](Relaction)

## Change Name

(**code-snippets**: `DR_CharacterInfo_ChangeName`)

```renpy
"Player" "My name is:"
$ mcI.changeName()
```

### renaming_mc

Is a raccomandedfunction that used for rename mc. It's a good run it when game start.

```renpy
call renaming_mc(mcI)
```

## Change Surname

(**code-snippets**: `DR_CharacterInfo_ChangeSurname`)

```renpy
"Player" "My surname is:"
$ mcI.changeSurname()
```

## Change Age

(**code-snippets**: `DR_CharacterInfo_ChangeAge`)

```renpy
mc "I am ... years old"
$ mcI.changeAge()
```

## Screen

Read more here: [Screen & Translations](Screen-&-Translations#Character-Info)
