# Scraper
BDOScraper provides a group of functions, each mapping to a different entity type.

##### Example
```javascript
const { Item, Recipe, LANGS } = require('bdo-scraper')

async () => {
    // Scrape data for item 9233 in english
    const itemData   = await Item(9233, LANGS.en)

    // Scrape data for recipe 122 in portuguese
    const recipeData = await Recipe(122, LANGS.pt)
}
```

##### Parameters
```javascript
Item(id, lang, full_data_flag)
```
| Parameter Name | Type | Default | Possible Values |
| --- | --- | --- | --- |
| `id` | `Number` | `undefined` | The entity id (used to parse the URI). |
| `lang` | `Enum: ['en', 'pt']` | `en` | The language in which to retrieve the information. |
| `full_data_flag` | `Bool` | `true` | If true, make extra requests and get all data. |

##### Supported Entity Types
| Scraper Name | Used for |
| --- | --- |
| ```Item``` | Equipments, consumables, materials, etc |
| ```Recipe``` | Any type of recipe (cooking, alchemy, processing) |
| ```MaterialGroup``` | Material groups (cereals, fruits, etc) |