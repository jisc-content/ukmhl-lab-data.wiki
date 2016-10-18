The information for each page is available in JSON. These records are stored in a search/indexing software package called 'Elasticsearch' and some fields in the full record relate to Elasticsearch rather than directly to the page. The page record contains the full text of the page in question.

The following is a sample record to demonstrate the information that you can retrieve for a page using the JSON format:

```
{
  "_index": "ukmhl",
  "_type": "page",
  "_id": "ukmhl-b20385468-62",
  "_version": 1,
  "found": true,
  "_source": {
    "admin": {
      "ciim_data_id": 12995567,
      "id": "b20385468-62",
      "processed": 1471265010000,
      "published": true,
      "source": "ukmhl",
      "status": "valid and published",
      "stream": "ht",
      "uid": "ukmhl-b20385468-62",
      "uuid": "6ec0e8f1-dd06-3064-b48f-83d2acdf578d",
      "valid": true
    },
    "coordinates": "ukmhl/27/items/b20385468/b20385468_alto/coordinates/62.json",
    "group": "b20385468",
    "media": {
      "checksum": 1815561277,
      "thumb": "ukmhl/27/items/b20385468/b20385468_thumb/b20385468_0062.jpg",
      "zoom": "ukmhl/27/items/b20385468/b20385468_jp2/b20385468_0062.jp2"
    },
    "page_number": "58",
    "page_type": "page",
    "parent": [
      {
        "@link": {
          "role": [
            {
              "value": "is part of"
            }
          ],
          "type": "reference"
        },
        "admin": {
          "available": true,
          "id": "b20385468",
          "status": "valid and published",
          "uid": "ukmhl-b20385468",
          "uuid": "bc4c7923-fd9b-3c4b-9fcb-a60921f5d7e9"
        }
      }
    ],
    "sequence": "62",
    "text": {
      "file": "ukmhl/27/items/b20385468/b20385468_alto/pages.json",
      "type": "ocr",
      "value": "58 variety with white flowers and light green stalks, and another with variegated leaves used for ornamental purposes. Sweet or Knotted Marjoram. O. Marjorana, is much more erect and more bush like, has smaller, narrower leaves, whiter flowers, green bracts, and larger seeds. It begins to flower in the end of June or early July, and obtains its name of \" Knotted \" Marjoram from the flowers being collected into round, close heads like knots. Wild Marjoram, O. Vulgare, a peiennial herb with creep- ing roots, send* up woody stems about a foot high, branched above, and frequently purple in colour : it grows freely in England, being particularly abundant in calcareous soils, as in the South Eastern counties. The leaven are broader, and the flower spikes looser and fuller than the cultivated varieties. In all the species the whole plant has a strong, peculiar, fragrant, balsamic odour, and a warm, bitterish aromatic taste, both of which properties are preserved when the herb is dry. Cultivation. All the Marjorams do best in a warm situation, and dry light soil. I'ol Marjoram when mice established may readily be propa .;,4!e<i l.v cutting* taken in early summer, inserted under a hand- glass, sud later planted out with a space ol one foot between the rows ami nearly ss much from plant to plant, as it likes plenty of room It may also be increased by division of roots in April, or by offsets, clipping pieces off the plants with roots to them and planting with trowel or dibber, taking care to water well. In May, they grow quickly after the operation. It is also very easy to grow from seed. Sow \"moderately thin, in dry, mild ITMtMMr in March, in ,w .irill- about ; m deep and *<»i '.» ins. apart, covered in evenly with the soil. Transplant afterwards, when a few inches tall, to about a foot apart each way. The seeds are very slow in germinating. From the very start, the plants must be kept free from weeds and the soil loose and open. The plants will last for years. Sweet or Knotted Marjoram, as already stated, is not really an annual, but is usually treated as such, as the plants will not stand the winter outside, so must be sown every year. Seeds may be sown for an early supply in March on a gentle hot-bed and again, in a warm position, in light soil, in the open ground during April. Plants do well if sown in April, though long in germinating. The"
    },
    "type": {
      "base": "page"
    }
  }
}
```