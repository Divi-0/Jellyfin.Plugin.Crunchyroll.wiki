## Folder structure
To assign the Crunchyroll series and episodes to the Jellyfin items, the folder structure must be adapted to the Crunchyroll structure.
There are several rules that must be followed.

#### _Seasons with the same season-number_
Some Seasons have the same season-number, in that case create a duplicate folder for the same season.
Here is an example for `One Piece` & `Attack on Titan`
```
One Piece/
├─ Season .../
├─ Season 9 - (630-699)/
├─ Season 9 - (700-746)/ (Change the foldername slightly, but so that Jellyfin still recognizes it as the same season)
├─ Season .../
```


#### _Season without a season-number_
Some series have seasons without a season-number, like `Attack on Titan` or `One Piece`. 
In that case the `Season`-folder has to be named to the exact Crunchyroll-Season-Name.

Here is an example for `One Piece` & `Attack on Titan`
```
One Piece/
├─ Season 1/
│  ├─ Episode 1
│  ├─ Episode 2
├─ Season 2/
├─ Season .../
├─ ONE PIECE FAN LETTER/
│  ├─ Episode 1124
```

```
Attack on Titan/
├─ Season 1/
│  ├─ Episode 1
│  ├─ Episode 2
├─ Season 2/
├─ Season .../
├─ Attack on Titan OADs/
│  ├─ Episode 1
```

#### _Decimal episode numbers_
Episodes numbers with decimals are currently not supported (e.g. "6.5").
It will just be ignored.