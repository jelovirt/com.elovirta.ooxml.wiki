# Word prompt on opening a file

When you open a generated document in Word, it will open a prompt:

> This document contains fields which may refer to other files. Do you want to update the fields in this document?

**LT;DR**: Select _Yes_.

The OOXML file format that Word consumes is not a rendered file format like PDF. Thus, when you open the file, Word will render the file contents into pages and only after that process page numbers are available in e.g. TOC or cross-references. The prompt Word opens during open askes whether it's ok to update page number references after rendering the document. If you select _No_, all page number references will be "0"; if you select _Yes_, page number fields are updated to reflect the correct page numbers.