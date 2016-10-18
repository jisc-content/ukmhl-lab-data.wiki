The publications metadata is made available as a comma-separated value (CSV) file with UTF-8 as the character encoding. You should be able to open this file with a text editor, a spreadsheet package, or data analysis and cleaning packages such OpenRefine. 

The metadata is extracted from library catalogue records describing the items.

Some cells can contain multiple values (e.g. the 'topic' column can contain multiple subject words for a single publication). In these cases the values in the cell are separated from each other by the pipe character **|**

In some multi-value cells the list of values can have a 'type' associated with it (e.g. the 'identifiers' column can contain multiple identifiers, and each identifier has a 'type'). In these cases the type is inserted in square brackets before the value. 

The columns and a definition of their contents are listed below:

| Column Header  | Multi-value? | Typed? | Definition |
| ------------- | ------------- | ------------- | ------------- |
| id | No | No | Unique identifier for the item on the Jisc Historical Texts platform  |
| url  | No | No | URL which links to the view of the item in the Jisc Historical Texts platform web interface  |
| record  | No | No | URL which links to the full metadata for the item on the Jisc Historical Texts platform (in JSON - [further documentation on the full metadata record available](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publication-metadata-JSON)) |
| summary title  | No | No | A single simple title for the item  |
| titles  | Yes | Yes | Where there are multiple titles, this field provides a list of the titles with the type (e.g. Uniform title. See https://www.loc.gov/marc/bibliographic/bd20x24x.html for more information about how titles maybe broken into types)   |
| identifiers  | Yes | Yes | A list of identifiers for the item  (often assigned by the owning library) |
| collection  | Yes | No | Library collection which has the print copy of the item |
| authors  | Yes | No | List of authors usually formatted as "surname, name"  |
| publication dates  | Yes | No | Date(s) (year only) of publication for the item  |
| publication places  | Yes | No | Place(s) of publication for the item  |
| publisher  | Yes | No | Publisher(s) of the item |
| volume  | Yes | No | Volume number if the volume is part of a multi-volume work  |
| series dates  | Yes | Yes | Where the item is part of a series, the start and end dates (year only) of the series. Where the series is published in a single year the start and end dates will be the same  |
| topics  | Yes | No | Subject terms allocated to the item  |
| notes  | Yes | Yes | Notes associated with the item  |
| dimensions  | Yes | No | Height of the printed item and/or information about the printing format (e.g. 'octavo','8vo') |
| extents  | Yes | No | Description of the number of pages in the printed item and comments about other aspects of the printed item such as number of volumes, type and number of illustrations etc. |
| page count  | No | No | Number of pages in the digitised item  |
| image count  | No | No | Number of page images in the digitised item (sometimes one page image can consist of multiple pages)  |
| page numbers  | No | No | Whether there are page numbers in the digitised item (true/false) |
| illustrated  | No | No | Whether the item contains illustrations (true/false)  |
| toc  | No | No | URL for a file containing table of contents for the item, as a JSON encoded list |
| thumb  | No | No | URL for a thumbnail representing the item on the Jisc Historical Texts platform |
| pdf  | No | No | URL for a PDF of the full text of the item on the Jisc Historical Texts platform  |
| epub  | No | No | URL for an ePub (ebook) version of the full text of the item on the Jisc Historical Texts platform  |
| text  | No | No | URL for a plain text version of the full text of the item on the Jisc Historical Texts platform  |
| illustrations  | Yes | No | List of URLs of illustrations/images that have been automatically extracted from the digitised item. This may not be the full set of illustrations in the item and may contain images that are not illustrations - this is down to the reliability of the OCR (Optical Character Recognition) software used to recognise both text and images in the digitised items |