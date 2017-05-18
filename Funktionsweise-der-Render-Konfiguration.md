# OSMRenderConfiguration

* Wrapper for objects of `OSMRenderConfigurationRule` class

| Message | Description |
|--- |--- |
| `add: aRule` | Adds a object of `OSMRenderConfigurationRule` class to the instance variable `rules` (`OrderedCollection`). |
| `applyTo: anElement` | Applies **one** object of `OSMRenderConfigurationRule` class to an instance of `OSMRenderObject`. |
| `applyToAll: aCollection` | Applies **multiple** objects of `OSMRenderConfigurationRule` class to an instance of `OSMRenderObject`. |

* Accessor methods and initialize method are not listed

# OSMRenderConfigurationRule

* Wrapper for objects of `OSMRenderConfigurationRule` class

| Message | Description |
|--- |--- |
| `add: aRule` | Adds a object of `OSMRenderConfigurationRule` class to the instance variable `rules` (`OrderedCollection`). |
| `applyTo: anElement` | Applies all objects of `OSMRenderConfigurationRule` class stored into the instance variable `rules` to an instance of `OSMRenderObject`. |
| `applyToAll: aCollection` |  Applies all objects of `OSMRenderConfigurationRule` class stored into the instance variable `rules` to all instances of `OSMRenderObject` stored into `aCollection`. |

* Accessor methods and initialize method are not listed

## OSMComputedRule

## OSMStaticRule

| Attribute | Type | Required | Example | Note |
|--- |--- |--- |--- |--- |
| visible | Boolean | yes | `true` | |
| color| | yes | `Color yellow lighter.` | Use `Color`class |
| fillColor| | no | `Color darkGray.` | Use `Color`class |
| borderWidth | Integer	| yes | `2` | |
| minZoom | Integer | no | `15` | |
| maxZoom | Integer | no | `16` | |