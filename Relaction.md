In [Information](Information) there is the possibility of establishing the Name of the relationship he has with another character.

Example:
```renpy
"His name is:"
$ friendI.changeName()
He is my:"
$ friendI.setRelationNameByCharacter(character= mc)
I'm [friend]'s:"
$ mcI.setRelationNameByCharacter(character= friend)
$ relaction = mcI.getRelationNameByCharacter(friend)
friend "Hi my [relaction]"
$ relaction = friendI.getRelationNameByCharacter(mc)
mc "Hi my [relaction]"
```

## Get Relation Name By Character

(**code-snippets**: `DR_RelationGet`)
```renpy
$ relaction = mcI.getRelationNameByCharacter(friend)
```

## Set Relation Name By Character

(**code-snippets**: `DR_RelationSetOrAdd`)
```renpy
$ mcI.setRelationNameByCharacter(character= friend)
```

## relactions dict
Red more here: [Information](Information)