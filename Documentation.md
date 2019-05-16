# Enumerations
### Degree Types
Valid codes for degree types:
* `str(AA)`: AA Degree.
* `str(AS)`: AS Degree.
* `str(AA-T)`: AA-T Degree.
* `str(AS-T)`: AS-T Degree.
* `str(CERT)`: Certificate.
* `str(CA)`: Certificate of Achievement.
* `str(Noncredit Certificate)`: Noncredit Certificate.

# Common objects
### Course object `cour_object`
Structure used to map course codes to their associated names.
Contains the following properties:
* `str(cour_code)`: The class code of course.
* `str(cour_name)`: The human-friendly name of the class.

### PLO Object `plo_object`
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

### Program Object `prog_object`
Dictionary mapping program ids to PLO objects.
Contains the following properties:
* `str(key)`: Program id.
* `[plo_object(value)]`: List of PLO objects associated with this program id.

# PLOScraper
Class object for scraping learning outcomes from the Butte College academic program listings.

## Members
* `bool(cachePages)`: Status flag for page-caching.
* `dict(all_plo_dict)`: Internal dictionary of PLO Objects.
* `dict(pageCache)`: Internal dictionary of page caches.
* `str(programUrl)`: Internal URL string for the current program page being processed.
* `str(allProgramsUrl)`: Internal URL string for academic program listing.

## Functions
### \_\_init\_\_(fetchPrograms, cachePages, allProgramsUrl, programUrl)
* `bool(fetchPrograms) = True`: Populate `all_plo_dict` upon initialization.
* `bool(cachePages) = False`: Creates a json file storing HTML from each page. Mostly used for testing.
* `str(allProgramsUrl) = "http://www.butte.edu/academicprograms/"`: URL to BC Academic Program Listing.
* `str(programUrl) = "http://www.butte.edu/academicprograms/program_details.php?year=8&program_id="`: Query URL for BC Academic Programs details.

### \_\_del\_\_
Writes any cached pages to a json file.

### getAllPLOs()
Constructs list of PLO data.
* `return [plo_object]`: A list of PLO objects.

### getPage(url)
* `str(url)`: URL of web page to scrape.
* `return bytes()`: Unparsed content of specified webpage.

### getPLOList()
* `return [plo_object]`: A list of PLO objects.

### getPLOs(pid)
Retrieves a list of PLOs associated with a program id.
* `str(pid)`: The identifier number of the program.
* `return [plo_object]`: The PLOs associated with the specified program.

### getProgramNames()
Returns a list of program names.
* `return [str]`: List of program names.
###### Must call `parsePrograms()` beforehand.

### getPrograms()
Returns a list of program ids.
* `return [str]`: List of program ids.

### parseProgramPage(pid, page)
Parses the PLOs from an individual program page.
* `str(pid)`: The program id.
* `str(page)`: Bytestring representing the HTML page.

### parsePrograms()
Parses the program ids, names, types, and departments from the academic program listings.
* `return dict(prog_object)`: Dictionary of program id to PLO object mappings.

### processProgramRow(row)
Creates a key for new program ids in the PLO dictionary and fills it with initial PLO data.
* `bs4.element.Tag(row)`: A row from the table on the academic program page.

# PLODB
Class object for submitting data to a database.

## Members
* `pymysql.connections.Connection(connection)`: Connection handle to the database.
* `bool(close_on_del)`: Flag for connection closure on destruction.
* `pymysql.cursors.DictCursor(cursor)`: Cursor object associated with the connection.

## Functions
### \_\_init\_\_
Constructor for PLODB object. Establishes a connection to a specified database and prepares it for use.
* `pymysql.connections.Connection(connection) = None`: Connection to use when constructing a PLODB object. Connects to a test database if no connection specified.

### \_\_del\_\_
Destructor for PLODB object. Closes the database connection.

### insert(plo_data)
Inserts a program into the database along with its PLOs and other data.
* `plo_object(plo_data)`: The PLO object to insert into the database.