CharacterInfo about a character
        to use: default ... = CharacterInfo("NPC name", age)
        exemple:
        default girlI = CharacterInfo("Eileen", 18, "university student" [or job.university_student if it is a registered job], rel.get('engaged'), mc,
        "she has always been before class. as a child they made fun of her because she had the appliance. ...")
        default boyI = CharacterInfo("Unknown Boy")

## Add Character

(**code-snippets**: `DR_CharacterAdd`)

```renpy
default chI = CharacterInfo(name = "Name", sname = "Surname", age = 18, 
other_values ={
    story: __("Story.")
}, 
relationships = {
    mc : relactions["boyfriend"],
})
define ch = Character("{b}[chI.name]{/b}", color="#0702ff", who_outlines=[(2,"#000000")], what_prefix="\"", what_suffix="\"", what_outlines=[(2,"#000000")])
```

### Other Values
use `get`, `set`, `remove` to modify them

### relationships
Red more here: [Relaction](Relaction)

## Change Name 

(**code-snippets**: `DR_CharacterInfo_ChangeName`)

```renpy
"Player" "My name is:"
$ mcI.changeName()
```

### renaming_mc

```renpy
call renaming_mc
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
