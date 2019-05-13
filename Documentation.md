# PLOScraper
Class object for scraping learning outcomes from the Butte College academic program listings.

## Enumerations
### Degree Types
Valid codes for degree types:
* `str(AA)`: AA Degree.
* `str(AS)`: AS Degree.
* `str(AA-T)`: AA-T Degree.
* `str(AS-T)`: AS-T Degree.
* `str(CERT)`: Certificate.
* `str(CA)`: Certificate of Achievement.
* `str(Noncredit Certificate)`: Noncredit Certificate.

## Subobjects
### Course object
Structure used to map course codes to their associated names.
Contains the following properties:
* `str(cour_code)`: The class code of course.
* `str(cour_name)`: The human-friendly name of the class.

### PLO Object
Structure used for submitting PLO data to the database.
Contains the following properties:
* `str(pid)`: The program id for the PLO object.
* `str(super_program)`: The super program associated with this PLO object.
* `str(program)`: The program name of the PLO object proper.
* `[str(plos)]`: A list of the actual program learning outcomes.
* `str(department)`: The department name associated with this PLO object.
* `str(description)`: The description for the program associated with this PLO object.
* `str(chair)`: The name of the chair for the department associated with this PLO object.
* `str(deg_type)`: The degree code associated with this PLO object.
* `[dict(courses)]`: A list of course objects.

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