[Statistic()](https://github.com/DRincs-Productions/DS-toolkit/blob/6-statistic-class-improvement/game/tool/characters_statistics.rpy): Manages the relationship of possible patners. Using the dictionaries has in memory only the variables to use, I recommend changing the slo values with set(), change(), get()

The best solution is to [extend](https://www.geeksforgeeks.org/extend-class-method-in-python/) this class to implement some other class ex: [SentimentalStatistic(Statistic)](#Sentimental-Statistic), PhysicsStatistic(Statistic), GroceriesStatistic(Statistic)...


```renpy
default mcStatistic = Statistic()
default friendStatistic = Statistic(
    values= {
        "strength"      :   7,
        "intelligence"  :   7,
        "agility"       :   7,
    }
)
```


### Get

(**code-snippets**: `DR_StatisticGet`)

```renpy
$ mc_strength = mcStatistic.get("strength")
```

### Set

(**code-snippets**: `DR_StatisticSet`)

```renpy
$ mcStatistic.set("strength", 2)
$ mcStatistic.set("strength", -1)
$ mcStatistic.set("big", True)
```

### Improvment

(**code-snippets**: `DR_StatisticImprovment`)

```renpy
$ mcStatistic.improve("strength") # +1
$ mcStatistic.improve("strength", 2)
$ mcStatistic.improve("strength", -1)
```

### Compare

(**code-snippets**: `DR_StatisticChallenge`)

```renpy
$ mc_strength = mcStatistic.get("strength")
$ fr_strength = frStatistic.get("strength")
if isGreaterThan(mc_strength, fr_strength ): # mc_strength > fr_strength
    "You have won"
else:
    "You lost"
```

(**code-snippets**: `DR_StatisticCompareMenu`)

```renpy
$ mc_strength = mcStatistic.get("strength")
menu:
    "Can ..." if isGreaterThan(mc_strength, f0 ): # mc_strength > 0
        # ...
```



## Sentimental Statistic
[SentimentalStatistic(Statistic)](https://github.com/DRincs-Productions/DS-toolkit/blob/6-statistic-class-improvement/game/tool/characters_statistics_sentimental.rpy#L54): is a grosse example of an extension of Statistic() thought only of games for adults

```renpy
default girlSentimental = SentimentalStatistic(gender_attracted = "M", virgin = True)
default mcSentimental = SentimentalStatistic(gender_attracted = "F", virgin = False, against = 20)
```
