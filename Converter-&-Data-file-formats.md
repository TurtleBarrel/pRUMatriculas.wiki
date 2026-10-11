# Intro
The use of pRUMatriculas requires a file which contains all the information of all the course sections in a specific format. This file will be referred to as "the data file." However, the use of different file formats requires a change in only one script: `converter_basic.gd`

# The converter
`converter_basic.gd` is a global script, and is the only script which interacts with the contents of the data file. It handles loading the file, parsing its contents, and converting the data into the format used by the application. There are a few things the converter has to do, and a few it can optionally do.

## Converter requirements
- File filter variable: A `String` variable with the name `file_filter_string`. This `String` will serve as the filter for the file dialogue when the user is selecting the file. By default, it is set to `'*.json'`. May be left as an empty `String` if no filter is desired.
- Invalid file detection: The application must read the file, and determine if it is in the desired format. If the file's format is invalid, the script must emit a signal via the function `files.invalid_file_loaded.emit()`.
- Valid files:
  - The script must emit the following functions in order:
`gs.clear_courses()`, `files.save_data_file_path("file_path")`, `gs.data_title_set.emit(Title:String)`. This title may be left as an empty `String`
  - 

gs.course_info_by_subject = 
gs.course_info_by_code = 
gs.info_loaded.emit()