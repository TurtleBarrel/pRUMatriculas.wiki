# Intro
The use of pRUMatriculas requires a file which contains the information of all the course sections in a specific format. This file will be referred to as "the data file." However, the use of different file formats requires a change in only one script: `converter_basic.gd`

# The converter
`converter_basic.gd` is a global script, and is the only script which interacts with the contents of the data file. It handles loading the file, parsing its contents, and converting the data into the format used by the application. There are a few things the converter has to do, and a few it can optionally do.

## Converter requirements
- File filter variable: A `String` variable with the name `file_filter_string`. This `String` will serve as the filter for the file dialogue when the user is selecting the file. By default, it is set to `'*.json'`. May be left as an empty `String` if no filter is desired.
- Create Dictionaries function: a function called `create_dicts` which takes the file's path as a `String` parameter. Everything the script does will be inside this function.

- (Optional) Invalid file detection: It is highly recommended for the function to check the validity of the selected file. This will prevent the application from crashing when an invalid file is selected. If the file is invalid, call `files.invalid_file_loaded.emit()`. The rest of the actions the function must do should only happen if the file is found to be valid.

- The function must call the following functions in order:
  - `gs.clear_courses()`
  - `files.save_data_file_path(file_path)`. The `file_path` argument given to this function must be the same file path `String` given to the `create_dicts` function.
  - `gs.data_title_set.emit(title)`. The `title` argument is a `String` of the name of the semester for which the data file holds the data. It may be an empty `String`.
  - 

gs.course_info_by_subject = 
gs.course_info_by_code = 
gs.info_loaded.emit()