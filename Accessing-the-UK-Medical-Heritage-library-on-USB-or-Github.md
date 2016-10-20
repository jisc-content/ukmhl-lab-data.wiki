In order to give easy access to selected metadata and full text for the UK Medical Heritage library some subsets of the collection have been extracted from the Historical Texts platform and made available directly on a USB stick. The same data is also available for download from this Github site.

N.B. Due to the large file sizes you cannot use the Github option to 'download this repository as a zip file'. Additionally you will need to use git with [Git-LFS installed](https://git-lfs.github.com) to use git successfully with this repository due to the size of the zip files that store the data.
The files on the USB/this site are as follows:

* **publications.csv.zip** - this is a zipped csv file of metadata for all the publications in the UK Medical Heritage library
 * Read a [description of the content of the publications CSV file](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV)
* Three subsets of data specially created for this event each in its own directory:
 * **Anatomy** (656 publications)
 * **Surgery** (417 publications)
 * **Cooking** (473 publications)

The three subject-based data sets have been created simply by finding all texts which have been allocated the subject words 'Anatomy', 'Surgery' or 'Cooking' by the libraries which hold the original printed items. Each of the directories contain:

* **publications.csv.zip** - a zipped csv file of metadata for the publications in the particular subset
 * Read a [description of the content of the publications CSV file](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publications-metadata-CSV)
* **texts.zip** - a zip file containing text files (one per publication) containing the full text of the publication
 * Read a [description of the content of texts.zip](https://github.com/jisc-content/ukmhl-lab-data/wiki/Description-of-texts.zip)
* **pages.zip** - a zip file containing text files (one per page) containing the full text of each page
 * Read a [description of the content of pages.zip](https://github.com/jisc-content/ukmhl-lab-data/wiki/Description-of-pages.zip)

If you unzip each of the files in one of the subject-based directories you will have a directory structure as illustrated below. The files/directories marked with '*' are initially zipped:
```
|-- cooking
    |-- publications.csv *
    |-- texts *
        |-- ukmhl-b20385468.txt
        |-- ukmhl-b20386059.txt
        |-- ukmhl-....
    |-- pages *
        |-- ukmhl-b20385468
            |-- pages.csv
            |-- ukmhl-b20385468-1.txt
            |-- ukmhl-b20385468-10.txt
            |-- ukmhl-...
        |-- ukmhl-b20386059
            |-- pages.csv
            |-- ukmhl-b20386059-100.txt
            |-- ukmhl-b20386059-101.txt
            |-- ukmhl-...
```