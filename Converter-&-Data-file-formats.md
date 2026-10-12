# Intro
The use of pRUMatriculas requires a file which contains the information of all the course sections in a specific format. This file will be referred to as "the data file." However, the use of different file formats requires a change in only one script: `converter_basic.gd`

# The converter
`converter_basic.gd` is a global script, and is the only script which interacts with the contents of the data file. It handles loading the file, parsing its contents, and converting the data into the format used by the application. The converter script included in this repository works for the file format specified in the next section. If you want to make your own converter to use your own file format, there are a few requirements it must fulfill.

## Converter requirements
- **File filter variable**: A `String` variable with the name `file_filter_string`. This `String` will serve as the filter for the file dialogue when the user is selecting the file. By default, it is set to `'*.json'`. May be left as an empty `String` if no filter is desired.

- **Create Dictionaries function**: a function called `create_dicts` which takes the file's path as a `String` parameter. Everything the script does will be inside this function.

- (Optional) **Invalid file detection**: It is highly recommended for the function to check the validity of the selected file. This will prevent the application from crashing when an invalid file is selected. If the file is invalid, call `files.invalid_file_loaded.emit()`. The rest of the actions the function must do should only happen if the file is found to be valid.

- The function must call the following functions in order:
  - `gs.clear_courses()`
  - `files.save_data_file_path(file_path)`. The `file_path` argument given to this function must be the same file path `String` given to the `create_dicts` function.
  - `gs.data_title_set.emit(title)`. The `title` argument is a `String` of the name of the semester for which the data file holds the data. It may be an empty `String`.

- **Course dictionaries**: The function must create two dictionaries and give them as values to two variables in the global script `gs`. These are `gs.course_info_by_subject` and `gs.course_info_by_code`. Their formats are specified in the next section.

- **Finished loading signal**: Once the course dictionaries are set in `gs`, call `gs.info_loaded.emit()`

### Course dictionaries
The global script `gs` contains two variables set by the converter script: `course_info_by_subject` and `course_info_by_code`. These variables are dictionaries that contain all the course information the application needs.

- `course_info_by_code`: This `Dictionary` is what the data file holds as JSON when formatted the way the default `converter_basic.gd` script accepts.
This example contains one course (MATH 101) with one section (MATH). More information on each value in the dictionaries is found in the **Data file formats** section of this page.
```gdscript
{
	'MATH 101': {
		'subject':'MATH', 
		'name':'Pre-calculus I', 
		'sections':{
			'046': {
				'rooms': ['I-312','M-109'],
				'days': ['MWF','T'],
				'times': ['10:30-11:20am','1:00-4:00pm'],
				'creds': '4',
				'prof': ['John Doe','Jane Doe'],
				'cap': '45',
				'async': false,
				'times_num': [{'start':10.5,'end':11.3333},{'start':13.0,'end':16.0}],
				'days_num':[[1,3,5],[4]]
			}
		}
	}
}

```



- `course_info_by_subject`: This `Dictionary` has each subject as a key, and the value of each subject key is another `Dictionary`: a subset of `course_info_by_code` containing only that subject's courses.
This example contains one subject (MATH) with one course (MATH 101) with one section (046). 
```gdscript
{
	'MATH': {
		'MATH 101': {
			'subject':'MATH', 
			'name':'Pre-calculus I', 
			'sections':{
				'046': {
					'rooms': ['I-312','M-109'],
					'days': ['MWF','T'],
					'times': ['10:30-11:20am','1:00-4:00pm'],
					'creds': '4',
					'prof': ['John Doe','Jane Doe'],
					'cap': '45',
					'async': false,
					'times_num': [{'start':10.5,'end':11.3333},{'start':13.0,'end':16.0}],
					'days_num':[[1,3,5],[4]]
				}
			}
		}
	}
}
```



```mermaid
---
config:
     layoutDirection: TB
---
erDiagram
course_info_by_subject {
Key Value "Description"
subject1 subject1_dict "Dictionary of all courses in subject1"
subject2 subject2_dict "Dictionary of all courses in subject2"
}

subject_dict {
code1 course1_dict "Dictionary of course 1's info"
code2 course2_dict "Dictionary of course 2's info"
}

course_dict {
subject subject_string "String of the course's subject (the key in course_info_by_subject)"
name course_name "The course's name"
sections sections_dict "Dictionary containing the information for all of the course's sections"
}
```

