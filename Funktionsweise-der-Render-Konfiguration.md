# OSMRenderConfiguration

* I am a collection of `OSMRenderConfigurationRule`'s.
* I am used to hold all `OSMRenderConfigurationRule`'s, that together define the appearance of a map.

## Messages

| Message | Description | Return types |
|--- |--- |--- |
| `add: aRule` | Adds a object of `OSMRenderConfigurationRule` class to the instance variable `rules` (`OrderedCollection`). | `self` |
| `applyTo: anElement` | Applies all `OSMRenderConfigurationRule`'s stored in the instance variable `rules` to an `OSMRenderObject`. | `self rules`
| `applyToAll: aCollection` |  Applies all `OSMRenderConfigurationRule`'s stored in the instance variable `rules` to all `OSMRenderObject`'s stored in `aCollection`. | `self`|

* Accessor methods and `initialize` method are not listed.

## Attributes

* Configuration attributes are found in the static messages `defaultConfiguration` and `alternativeConfiguration`.

| Attribute | Type | Required | Example | Note |
|--- |--- |--- |--- |--- |
| visible | Boolean | yes | `true` | |
| color| | yes | `Color yellow lighter.` | Use `Color`class |
| fillColor| | no | `Color darkGray.` | Use `Color`class |
| borderWidth | Integer	| yes | `2` | |
| minZoom | Integer | no | `15` | |
| maxZoom | Integer | no | `16` | |

# OSMRenderConfigurationRule

* I am the abstract superclass of the rules that define the appearance of a `OSMRenderObject`. 

## Messages

| Message | Description | Return type |
|--- |--- |--- |
| `applyTo: anElement` | Adds all attributes stored in the Subclass to `aRenderObject`. Uses filter block to distinguish between different types of the `OSMDataObject` of the `OSMRenderObject` - rule is applied, only if object is of a certain type.| `self` |
| `attributesFor: aRenderObject` | SubclassResponsibility. Uses as a getter for all attributes stored in the Subclass. | `aDictionary` |

* Accessor methods and `initialize` method are not listed.

## OSMComputedRule

* I am a `OSMRenderConfigurationRule`, that can execute code on the `OSMRenderObject` I am applied to. 
* I am more powerful than the `OSMStaticRule`, since I can directly manipulate the `OSMRenderObject`.

## OSMStaticRule

* I am a `OSMRenderConfigurationRule`, that always applies the same attributes to a `OSMRenderObject`.