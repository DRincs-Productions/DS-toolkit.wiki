# Relaction

In [Information](Information) there is the possibility of establishing the Name of the relationship he has with another character.

Example:

```renpy
He is my:"
$ friendI.setRelationNameByCharacter(character= mc)
I'm [friend]'s:"
$ mcI.setRelationNameByCharacter(character= friend)
$ relaction = mcI.getRelationNameByCharacter(friend)
friend "Hi my [relaction]"
$ relaction = friendI.getRelationNameByCharacter(mc)
mc "Hi my [relaction]"
```

## How to use

You must first create a dictionary with the names of the `relactions` (the names are important).

The key is the name of the relationship that you use. The value is a string or a tuple of strings is used [When the player writes the name of the relationship into the input box](#set-relation-name-by-character). The first item's value is used for the Translation into the screen.

For example:

```renpy
define relactions = {
    "mom": (__("Mom"), __("Mother"), __("Mum"), __("Mummy"), __("Mommy")),
    "dad":( __("Dad"), __("Father"), __("Daddy"), __("Daddey")),
    "son": __("Son"),
    "daughter": (__("Daughter"), __("Daugther")),
    "brother": __("Brother"),
    "sister": __("Sister"),
    "uncle": __("Uncle"),
    "aunt": __("Aunt"),
    "cousin": __("Cousin"),
    "friend": __("Friend"),
    "girlfriend": __("Girlfriend"),
    "boyfriend": __("Boyfriend"),
}
```

## Get Relation Name By Character

(**code-snippets**: `DR_RelationGet`)

```renpy
relaction = mcI.getRelationNameByCharacter(friend)
```

## Set Relation Name By Character

(**code-snippets**: `DR_RelationSetOrAdd`)

```renpy
mcI.setRelationNameByCharacter(character= friend)
```

## relactions dict

Red more here: [Information](Information)
