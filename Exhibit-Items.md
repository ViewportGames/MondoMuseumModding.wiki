![](https://i.ibb.co/L8scP6L/scriptableobject-exhibititem.png)

- **Item Type**: `Exhibit Item`
- **Sub Type**: `Display Case` is the standard display type, placed on the floor with customizable tables. `Wall Frame` is for objects placed on walls with customizable frames.
- **UI Sorting Tags**: `Exhibit Items` should always be selected for now. The other ones will be used when additional item modding is added.
- **Name**: Item name displayed in game.
- **Description**: Item description displayed in game.
- **Collection Id**: This determines how the exhibit item is sorted into Collections. The format is "Category/Collection". You can create your own or use existing ones.
- **Rarity**: Influences the prestige received from visitors viewing the item.
- **Icon Sprite**: The icon for the item that appears in the game UI. See [Assets: Icon Sprites](https://github.com/ViewportGames/MondoMuseumModding/wiki/Icon-Sprites)
- **Main Prefab**: The exhibit item. See [Assets: Prefabs](https://github.com/ViewportGames/MondoMuseumModding/wiki/Prefabs)
- **Wall Frame Dimensions** (Wall Frame Sub Type): Used to generate an appropriately sized frame.
- **Frame Padding** (Wall Frame Sub Type): The space between the item and its frame.
- **Placement Size**: The size of the Display Case that will be used for this item. For Wall Frame items, it's the rough length of the item (1x1, 1x2, 1x3, or 1x4).
- **Visitor Viewing Spots**: The spots surrounding the exhibit item display case which visitors will move to. For Wall Frame items, only the bottom row of checkboxes should be selected (the "front").
- **Visitor Stopping Distance**: Advanced setting that probably shouldn't be changed.
- **Max Visitors Allowed Per Spot**: Advanced setting that probably shouldn't be changed.

***

**Exhibit Collections**

In Mondo Museum each Exhibit Item belongs to a Collection, which in turn is part of a Category. The `Collection Id` of an exhibit item determines this in the format "Category/Collection". If you'd like to add an exhibit item to an existing collection, their Ids are:

- Civilizations/Ancient Egypt
- Civilizations/Han China
- Natural History/Geology
- Natural History/Dinosaurs
- Science and Technology/Space Exploration