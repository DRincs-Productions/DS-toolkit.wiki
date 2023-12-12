# Screen & Translations

...

## Character Info

![image](https://github.com/DRincs-Productions/DS-toolkit/assets/67595890/84e1dc1e-efe4-4892-a06d-857d00441128)

I have created a screen that allows you to display information about the character. The screen is called `menu_userinfo_character_info` and is located [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/ds_screens/screens_ds.rpy#L8)

### How to use

```renpy
use menu_userinfo_character_info(mcI)
```

## Character Statistic

I have created a screen that allows you to display statistic about the character. The screen is called `menu_userinfo_character_statistic` and is located [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/ds_screens/screens_ds_component.rpy)

### How to use

```renpy
use menu_userinfo_character_statistic(mcStatistic)
```

## Translation

For the translation dictionary keys, you can create a dictionary called `ds_translations`.

For example:

```renpy
define ds_translations = {
    "friendship"            :   _("Friendship"),
    "favour"                :   _("Favour"),
    "love"                  :   _("Love"),
    "corruption"            :   _("Corruption"),
    "virgin"                :   _("Virgin"),
    "bisexual"              :   _("Bisexual"),
    "against"               :   _("Against"),
    "addiction"             :   _("Addiction"),
    "max_values"            :   _("Max_values"),
    "strength"              :   _("Strength"),
    "intelligence"          :   _("Intelligence"),
    "agility"               :   _("Agility"),
}
```

### NQTR implementation

For open ths DS screen into NQTR: Read [Character Info button](https://github.com/DRincs-Productions/NQTR-System/wiki/Screens#character-info-button)
