In order to give easy access to selected metadata and full text for the UK Medical Heritage library, data has been extracted from the Historical Texts platform and made available directly on this github site. You can download all the data by clicking the following link: https://github.com/jisc-content/ukmhl-lab-data/archive/master.zip

Alternatively if you are used to using Github, you can download the data by cloning the git hub repository.

The data on this site consists of:

* A CSV file containing metadata for all items in the collection
 * The structure of the CSV file is documented at https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV
* Full text of selected items from the collection grouped into three subject-based subsets: 
 * Anatomy subset (656 texts)
 * Surgery subset (418 texts)
 * Cooking subset (474 texts)

The three subject-based data sets have been created simply by finding all texts which have been allocated the subject words 'Anatomy', 'Surgery' or 'Cooking' by the libraries which hold the original printed items. For each item the text from the item is provided in two ways:

* A single file containing the full text of the whole item
* A directory which contains one text file per page of the text

The data in this repository is overall structured as follows:
```
|<root directory>
|-- <metadata for all publications>.csv
|-- <subject subset directory>
    |-- publications.csv [bibliographic metadata for publications in the subset]
    |-- publications
        |-- <directory per publication named by publication ID>
            |-- pages.csv [list of pages in the publication including associated metadata]
            |-- <work fulltext named by publication ID>.txt
            |-- pages
                |-- <full text file per page named by page ID>.txt
```
In each subject subset directory there is a [csv file called 'publications.csv' listing all of the publications in the subset](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV), including an 'id' for each publication. The 'publications' directory within the subject subset contains a set of directories named using the publication id - one per publication.

In turn a directory named with a publication ID contains:

* A text file (named with the publication ID) containing the full text of the whole publication
* A [csv file called 'pages.csv' listing all the pages in the publication](https://github.com/jisc-content/ukmhl-lab-data/wiki/Page-metadata-CSV), including the page ID
* A directory called 'pages' which contains one text file per page in the publication. These files are named using the page ID and contain the text of each page in the publication