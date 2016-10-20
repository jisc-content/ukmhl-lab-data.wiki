The page metadata is made available as a comma-separated value (CSV) file with UTF-8 as the character encoding. You should be able to open this file with a text editor, a spreadsheet package, or data analysis and cleaning packages such OpenRefine.

The page level metadata does not describe the content of the page, but provides information about the page (e.g. page number) and links to more information and digitised content.

The columns and a definition of their contents are listed below:

| Column Header | Definition |
| ------------- | ------------- |
| id | Unique identifier for the page on the Jisc Historical Texts platform |
| record | URL which links to the full page information for the item on the Jisc Historical Texts platform (in JSON - [further documentation on the page record available](https://github.com/jisc-content/ukmhl-lab-data/wiki/Page-metadata-JSON))  |
| sequence | Position of the page in the overall publication. To find the  |
| page number | Page number of the page in the publication (n.b. not all pages are numbered, so this cannot be used to put the pages in sequence - use the 'sequence' column to order the pages |
| group | ID of Publication to which page belongs |
| thumb | URL for a thumbnail image of the digitised page | 
| zoom | URL for the digitised page in JPEG2000 format |
| illustrations | List of URLs of illustrations/images that have been automatically extracted from the page. This may not be the full set of illustrations in the item and may contain images that are not illustrations - this is down to the reliability of the OCR (Optical Character Recognition) software used to recognise both text and images in the digitised items |

The 'illustrations' column can contain multiple values in a single row (when multiple illustrations/images have been extracted from a single page). In these cases the values in the cell are separated from each other by the pipe character |