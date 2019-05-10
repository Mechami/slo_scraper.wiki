# PLOScraper
Class object for scraping learning outcomes from the Butte College academic program listings.

## Subobjects:
To be filled in later.

## Functions:
### getAllPLOs()
* Constructs and returns a list of PLO data.

### getPage(url)
* `str(url)`: URL of web page to scrape.
* Returns un-parsed content of specified webpage.

### getPLOList()
* Returns a list of all programs currently stored in the dictionary.

### getPLOs(pid)
* `str(pid)`: The identifier number of the program.
* Returns a list of PLO data objects.

### getProgramNames()
* Returns a list of program names.
* **Depends on:** parsePrograms()

### getPrograms()
* Returns a list of program ids in string format.

### parseProgramPage(pid, page)
* `str(pid)`: The program id.
* `str(page)`: Bytestring representing the HTML page.
* Parses the PLOs from an individual program page.
* Returns nothing.

### parsePrograms()
* Parses the program ids, names, types, and departments from the academic program listings.
* Returns the dictionary of PLO objects.

### processProgramRow(row)
* `bs4.element.Tag(row)`: A row from the table on the academic program page.
* Creates a key for new program ids in the PLO dictionary and fills it with initial PLO data.
* Returns nothing.