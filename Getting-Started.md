This page details the initial steps to get started with DREditor for your project.

## Character Database Asset

Most of the DREditor revolves around the usage of Character assets to reference students or other characters in your project. These will often be referenced in your dialogues, trials, etc... Details of what data is stored in these assets are covered later. Before creating Character assets, the user must first create a Character Database asset which stores all Character assets. As with most assets provided by DREditor, the Character Database asset can be made via right-clicking a location in the Unity Project Window and navigating to `Create` > `DREditor` > `Characters` > `Character Database`.

![](https://i.gyazo.com/8e4b523c17104fea8ab9e4ce976365f2.png)

Clicking on the fresh asset should display a bare menu with a single option: `Add New Character`.

![](https://i.gyazo.com/24128acae29c60890f8b6a51a299492d.png)

Now we're ready to create a Character Asset.

## Character Asset

DREditor categorizes characters as three different types: `Headmaster`, `Student`, and `Protagonist`. Hierarchically, `Protagonist`s are `Student`s, but not the inverse is not necessarily true. `Headmaster`s and `Student`s are `Character`s. When scripting, this hierarchy is respected when casting.

```csharp
private Student CastToStudent(Protagonist protagonist)
{
  return protagonist as Student:
}
```

Student assets can be created via `Create` > `DREditor` > `Characters` > `Student`.

![](https://i.imgur.com/mUV5sBx.png)

Fill out the fields of the Character assets. You may also optionally provide a color for each Character in case you want to use it for UI (or other) purposes.

Under the `Sprites` sub-menu, you'll find an `Add Sprite` button. These sprites are where you'll store character expressions by their textures (as Unity's `Texture2D` or `Material` depending on version) and their respective names. These expressions will be easily referred to by the [Dialogue Editor](Dialogue-Editor).

![](https://i.imgur.com/oiPP1DF.png)

Now, with a `Character` asset, return to the `Character Database` asset and store the newly created `Character` asset here.

![](https://i.imgur.com/CRqX1vt.png)
