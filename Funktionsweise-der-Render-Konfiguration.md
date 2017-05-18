# OSMRenderConfiguration

* I am a collection of `OSMRenderConfigurationRule`'s.
* I am used to hold all `OSMRenderConfigurationRule`'s, that together define the appearance of a map.

| Message | Description |
|--- |--- |
| `add: aRule` | Adds a object of `OSMRenderConfigurationRule` class to the instance variable `rules` (`OrderedCollection`). |
| `applyTo: anElement` | Applies all `OSMRenderConfigurationRule`'s stored in the instance variable `rules` to an `OSMRenderObject`. |
| `applyToAll: aCollection` |  Applies all `OSMRenderConfigurationRule`'s stored in the instance variable `rules` to all `OSMRenderObject`'s stored in `aCollection`. |

* Accessor methods and `initialize` method are not listed.

# OSMRenderConfigurationRule

* I am the abstract superclass of the rules that define the appearance of a `OSMRenderObject`. 

| Message | Description |
|--- |--- |
| `add: aRule` | Adds a object of `OSMRenderConfigurationRule` class to the instance variable `rules` (`OrderedCollection`). |
| `applyTo: anElement` | Applies **one** object of `OSMRenderConfigurationRule` class to an instance of `OSMRenderObject`. |
| `applyToAll: aCollection` | Applies **multiple** objects of `OSMRenderConfigurationRule` class to an instance of `OSMRenderObject`. |

* Accessor methods and `initialize` method are not listed.

## OSMComputedRule

* I am a `OSMRenderConfigurationRule`, that can execute code on the `OSMRenderObject` I am applied to. 
* I am more powerful than the `OSMStaticRule`, since I can directly manipulate the `OSMRenderObject`.

## OSMStaticRule

* I am a `OSMRenderConfigurationRule`, that always applies the same attributes to a `OSMRenderObject`.

| Attribute | Type | Required | Example | Note |
|--- |--- |--- |--- |--- |
| visible | Boolean | yes | `true` | |
| color| | yes | `Color yellow lighter.` | Use `Color`class |
| fillColor| | no | `Color darkGray.` | Use `Color`class |
| borderWidth | Integer	| yes | `2` | |
| minZoom | Integer | no | `15` | |
| maxZoom | Integer | no | `16` | |