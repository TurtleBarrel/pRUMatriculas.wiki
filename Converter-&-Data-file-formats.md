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

- **Finished loading signal**: Once the course dictionaries are set in `gs`, the function must call `gs.info_loaded.emit()`

### Course dictionaries
The global script `gs` contains two variables set by the converter script: `course_info_by_subject` and `course_info_by_code`. These variables are dictionaries that contain all the course information the application needs.

- `course_info_by_code`: This `Dictionary` is part of what's stored in the data file as JSON when formatted the way the default `converter_basic.gd` script accepts.
This example contains one course (MATH 101) with one section (MATH). More information on each value in the dictionaries is found in the **Data file formats** section of this page. The `'subject'` value must be all upper-case.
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



- `course_info_by_subject`: This `Dictionary` has each subject (all upper-case) as a key, and the value of each subject key is another `Dictionary`: a subset of `course_info_by_code` containing only that subject's courses.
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
# Data file formats
The file accepted by the default `converter_basic.gd` script is a JSON file containing a series of nested dictionaries. 

## First-level dictionary
The first level is a `Dictionary` with the following key/value pairs:
- Key: "title" / Value: A `String` with the file's semester (e.g. "Fall semester 2026-2027")
- Key: "data" / Value: A `Dictionary` with all of the course codes as keys. The values are those courses' respective dictionaries. Details below.

## Course dictionaries
Course dictionaries hold all the course information required by the application. They have the following key/value pairs:
- Key: "subject" / Value: A `String` with the course's subject (e.g., for the course BIOL 101, the value would be "BIOL"). Case-insensitive for function, but best kept uniform as they are displayed
- Key: "name" / Value: A `String` with the course's name (e.g., for MATH 101, "Pre-calculus I")
- Key: "sections" / Value: A `Dictionary` with all of the course's section codes as keys. The values are those sections' respective dictionaries. Details below.

## Section dictionaries
Section dictionaries hold all the section information required bt the application. As some sections may include time blocks with different details, many of the values are Arrays with a value for each time block. A "time block" here refers to a group of days where the class is given at the same hour. For example, a course section given at 10:30-11:20am on Mondays and Wednesdays, and 1:00-2:15pm on Fridays, would have two time blocks.
They have the following key/value pairs:
- Key: "rooms" / Value: An `Array` containing a `String` for the classroom number of each time block in the section.
- Key: "days" / Value: An `Array` containing a `String` for the days where each time block is taken. For the example given, ['MW', 'F'].
- Key: "times" / Value: An `Array` containing a `String` for the start/end time of each time block. For the example given, ['10:30-11:20am','1:00-2:15pm'].
- Key: "creds" / Value: A `String` with the number of credits for the course.
- Key: "prof" / Value: An `Array` containing a `String` for the professor of each time block.
- Key: "cap" / Value: A `String` with the capacity of section (how many students can take it). May be set to an empty `String` if unknown.
- Key: "async" / Value:
- Key: "times_num" / Value:
- Key: "days_num" / Value:

