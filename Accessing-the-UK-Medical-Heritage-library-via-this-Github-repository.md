In order to give easy access to selected metadata and full text for the UK Medical Heritage library, data has been extracted from the Historical Texts platform and made available directly on this github site. You can download all the data by clicking the following link: https://github.com/jisc-content/ukmhl-lab-data/archive/master.zip

Alternatively if you are used to using Github, you can download the data by cloning the git hub repository.

The data on this site consists of:

* A CSV file containing metadata for all items in the collection
 * The structure of the CSV file is documented at https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV
* Full text of selected items from the collection grouped into three subject-based subsets: 
 * Anatomy subset (???? texts)
 * Surgery subset (???? texts)
 * Cooking subset (??? texts)

The three subject-based data sets have been created simply by finding all texts which have been allocated the subject words 'Anatomy', 'Surgery' or 'Cooking' by the libraries which hold the original printed items. For each item the text from the item is provided in two ways:

* A single file containing the full text of the whole item
* A directory which contains one text file per page of the text

The data in this repository is overall structured as follows:
```
|<root dir>
|-- <metadata for all works>.csv
|-- <subject subset dir>
    |-- publications.csv [bibliographic metadata for items in the subset]
    |-- <publications>
        |-- <directory per work>
            |-- pages.csv [list of pages in the publication including associated metadata]
            |-- <work fulltext>.txt
            |-- <Page Directory>
                |-- <full text file per page>.txt
```