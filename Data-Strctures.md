# Data Structures

Artwork

```
{
       id: Int,
       landscapeUrl: String, // detail: big image
       portraitUrl: String, // home
       thumbUrl: String // related
       description: String,
       title: String,
       trivia: String,
       related: Array<Int>,
       categoryId: Int,
       tags: Array<String>
       date: Int
}
```

Category

```
     id: Int,
     name: String,
     color: String
```

Favorites

```
{
       favoritesId: Array<ArtworkId>
}
```

Badge 

```
{
     id: Int,
     categoryId: Int,
     name: String,
     subtitle: String,
     // 0 = no star, 1 = 1 star, etc... up to thresholds.count
     obtained: Int,
     views: Int,
     thresholds: Array<Int>
}
```

Badges

```
{
    list: Array<Badge>
    getBadge(forCategory: Int) -> Badge
}
```
