Each pages.zip file contains a directory of text files which contains one directory per publication, named after the publication ID (which is listed in [the publications.csv metadata file](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV)). Each directory contains:

* **pages.csv** this is a csv file of metadata for all the pages in a single publication
 * Read a [description of the content of the page CSV file](https://github.com/jisc-content/ukmhl-lab-data/wiki/Page-metadata-CSV)
* A text file per page, named after the page ID (which is listed in [the page CSV file](https://github.com/jisc-content/ukmhl-lab-data/wiki/Page-metadata-CSV))
Once unzipped you will have a directory like:
```
|-- pages
    |-- ukmhl-b20385468
        |-- pages.csv
        |-- ukmhl-b20385468-1.txt
        |-- ukmhl-b20385468-10.txt
        |-- ukmhl-b20385468-....
    |-- ukmhl-b20386059
        |-- pages.csv
        |-- ukmhl-b20386059-100.txt
        |-- ukmhl-b20386059-101.txt
        |-- ukmhl-b20386059-....
```
The content of the pages.zip file should be useful if you want to work with texts at a page level.