# Screen & Translations

The best screen for performance and customisation reasons in this case is a screen that does not generate itself. The big reason for this is so that you don't have to make loops and that you can customise it as needed.

To customise the screen code, it is important to know:

* that characters are included [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/tool/screens_ds.rpy#L66)
* This is where you choose which statistics to include: [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/tool/screens_ds.rpy#L171)
* translations are inserted: [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/tool/screens_ds.rpy#L13)

## Character Info

![image](https://github.com/DRincs-Productions/DS-toolkit/assets/67595890/84e1dc1e-efe4-4892-a06d-857d00441128)

I have created a screen that allows you to display information about the character. The screen is called `menu_userinfo_character_info` and is located [here](https://github.com/DRincs-Productions/DS-toolkit/blob/main/game/ds_screens/screens_ds.rpy#L8)

### How to use

```renpy
use menu_userinfo_character_info(mcI)
```

## Character Statistic

I have created a screen that allows you to display statistic about the character. The screen is called `menu_userinfo_character_statistic` and is located [here]()

### How to use

```renpy
use menu_userinfo_character_statistic(mcStatistic)
```
