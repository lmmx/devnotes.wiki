[Wikidata has a query service](https://query.wikidata.org/) with examples like
[cats, with pictures](https://query.wikidata.org/#%23Cats%2C%20with%20pictures%0A%23defaultView%3AImageGrid%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Fpic%0AWHERE%0A%7B%0A%3Fitem%20wdt%3AP31%20wd%3AQ146%20.%0A%3Fitem%20wdt%3AP18%20%3Fpic%0ASERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22%20%7D%0A%7D)

```sparql
#Cats, with pictures
#defaultView:ImageGrid
SELECT ?item ?itemLabel ?pic
WHERE
{
?item wdt:P31 wd:Q146 .
?item wdt:P18 ?pic
SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" }
}
```

The first line is read as 4 components:
- `?item` means 
- `wdt:P31` means [“instance of”](https://www.wikidata.org/wiki/Property:P31)
- `wd:Q146 .` means 
- `wdt:P18` means 

The first step to finding images I want is to go backwards and inspect the properties of an image
found already (from the Commons: Featured pictures link above)

- An example of such a picture is [Scheme of a submarine eruption](https://commons.wikimedia.org/wiki/Commons:Featured_pictures/Non-photographic_media/Computer-generated#/media/File:Submarine_Eruption-numbers.svg)
  - This is a SVG but every SVG has a PNG (e.g. here it's
    [this 1080x1080px PNG](https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Submarine_Eruption-numbers.svg/1080px-Submarine_Eruption-numbers.svg.png))
  - Clicking "More details" gives the [details page](https://commons.wikimedia.org/wiki/File:Submarine_Eruption-numbers.svg)
- The property for a Wikimedia Commons featured picture is [`Q63348049`](https://www.wikidata.org/wiki/Q63348049)