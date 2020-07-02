### Ext\Pdf\Fillin

`ATTACHMENT_ID = Ext\Pdf\Fillin(ENTITY_TYPE, ENTITY_ID, DOCUMENT_ID|FILE_ID, FILENAME, [KEY1, VALUE1, ...])`

Fetches the document with id DOCUMENT_ID, or, if no document with that id exists, handles it like an uploaded file to EspoCRM with given FILE_ID. This must be a prepared PDF Form with fields that can be filled in with the given KEY/VALUE pairs. A new attachment is created and this attachment is related to ENTITY_TYPE with ENTITY_ID. 

The id of the attachment (ATTACHMENT_ID) is returned, or null, if something went wrong.

Note! This function is dependent on PdfTk being installed on your system. See also [mikehaertl\pdftk\Pdf](https://github.com/mikehaertl/php-pdftk).

Example:
