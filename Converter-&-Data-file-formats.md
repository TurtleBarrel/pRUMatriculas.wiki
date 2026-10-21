# Intro
The use of pRUMatriculas requires a file which contains the information of all the course sections in a specific format. This file will be referred to as "the data file." However, the use of different file formats requires a change in only one script: `converter_basic.gd`

# The converter
`converter_basic.gd` is a global script, and is the only script which interacts with the contents of the data file. It handles loading the file, parsing its contents, and converting the data into the format used by the application. The converter script included in this repository works for the file format specified in the next section. If you want to make your own converter to use your own file format, there are a few requirements it must fulfill. This script can have any name, but it must be set as a global variable in the project settings with the name `converter`.

## Converter requirements
- **File filter**: A `String` variable with the name `file_filter_string`. This `String` will serve as the filter for the file dialogue when the user is selecting the file. By default, it is set to `'*.json'`. May be left as an empty `String` if no filter is desired.

- **Day letters**: An `Array` variable containing a `String` of the shorthand letters used for each day of the week. Starts on Sunday, ends on Saturday. These are used in the day filter buttons and should ideally match those used by your course sections. e.g., `['Su','M','T','W','R','F','S']`

- **Website button visibility**: A `bool` variable with the name `website_button_active` that determines whether the "Visit website" button in the courses list should be visible.

- **Website URL**: A `String` variable with the name `website_url` which holds the URL for the website used by the "Visit website" button in the courses list and in the "update detected" popup. Can be set as an empty `String` if `website_button_active` is set to `false` and the app is set to not check for updates.

- **Update detection link**: A `String` variable with the name `release_url` set to a latest-release GitHub REST API URL. The app will use this URL to check for new releases. Can be set as an empty `String` if you don't want the app to check for updates. If you want the app to detect updates based on the releases for this repository, the URL should be `https://api.github.com/repos/TurtleBarrel/pRUMatriculas/releases/latest`.
  - If you are checking for updates, the `website_url` variable should link to a website where you can find the updated application.

- **Create Dictionaries function**: a function called `create_dicts` which takes the file's path as a `String` parameter. Everything the script does will be inside this function. Any mention of "the function" in this page refers to this function.

- (Optional) **Invalid file detection**: It is highly recommended for the function to check the validity of the selected file. This will prevent the application from crashing when an invalid file is selected. If the file is invalid, call `files.invalid_file_loaded.emit()`. The rest of the actions the function must do should only happen if the file is found to be valid.

- The function must call the following other functions in order:
  - `gs.clear_courses()`
  - `files.save_data_file_path(file_path)`. The `file_path` argument given to this function must be the same file path `String` given to the `create_dicts` function.
  - `gs.data_title_set.emit(title)`. The `title` argument is a `String` of the name of the semester for which the data file holds the data. It may be an empty `String`.

- **Course dictionaries**: The function must create two dictionaries and give them as values to two variables in the global script `gs`. These are `gs.course_info_by_subject` and `gs.course_info_by_code`. Their formats are specified in the next section.

- **Finished loading signal**: Once the course dictionaries are set in `gs`, the function must call `gs.info_loaded.emit()`

### Course dictionaries
The global script `gs` contains two variables set by the converter script: `course_info_by_subject` and `course_info_by_code`. These variables are dictionaries that contain all the course information the application needs.

- `course_info_by_code`: This `Dictionary` is part of what's stored in the data file as JSON when formatted the way the default `converter_basic.gd` script accepts.
This example contains one course (MATH 101) with one section (046). More information on each value in the dictionaries is found in the [Data file formats](#data-file-formats) section of this page. The `'subject'` value and the course code keys must be all upper-case.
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
Everything the data files contain will be in one `Dictionary` with the following key/value pairs:
- Key: "title" / Value: A `String` with the file's semester (e.g. "Fall semester 2026-2027")
- Key: "data" / Value: A `Dictionary` with all of the course codes as keys (case-insensitive, will all be turned upper-case). The values are those courses' respective dictionaries. Details below.

## Course dictionaries
Course dictionaries hold all the course information required by the application. They have the following key/value pairs:
- Key: "subject" / Value: A `String` with the course's subject (e.g., for the course BIOL 101, the value would be "BIOL"). Case-insensitive, application will turn them all to uppercase.
- Key: "name" / Value: A `String` with the course's name (e.g., for MATH 101, "Pre-calculus I")
- Key: "sections" / Value: A `Dictionary` with all of the course's section codes as keys. The values are those sections' respective dictionaries. Details below.

## Section dictionaries
Section dictionaries hold all the section information required bt the application. As some sections may include time blocks with different details, many of the values are Arrays with a value for each time block. A "time block" here refers to a group of days where the class is given at the same hour. The arrays must all have the same number of values in them, one for each time block.
<br>For example, a course section given at 10:30-11:20am on Mondays and Wednesdays, and 1:00-2:15pm on Fridays, would have two time blocks. In this example, the section has 3 credits, a capacity for 30 students, and both time blocks have the same classroom (I-312) and professor (John Doe).
<br>Section dictionaries have the following key/value pairs:

- Key: "rooms" / Value: An `Array` containing a `String` for the classroom number of each time block in the section.
  - "rooms" `Array` for the given example: `["I-312","I-312"]`

- Key: "days" / Value: An `Array` containing a `String` for the days where each time block is taken. 
  - "days" `Array` for the given example: `['MW', 'F']`

- Key: "times" / Value: An `Array` containing a `String` for the start/end time of each time block.
  - "times" `Array` for the given example: `['10:30-11:20am','1:00-2:15pm']`

- Key: "creds" / Value: A `String` with the number of credits for the course.
  - "creds" `String` for the given example: `"3"`

- Key: "profs" / Value: An `Array` containing a `String` for the professor of each time block.
  - "profs" `Array` for the given example: `["John Doe", "John Doe"]`
  - If desired, when all time blocks have the same professor, one value in the `Array` may hold the professor's name, and the rest can be empty strings.

- Key: "cap" / Value: A `String` with the capacity of section (how many students can take it). May be set to an empty `String` if unknown.
  - "cap" `String` for the given example: `"30"`

- Key: "async" / Value: A `bool` indicating whether the section is asynchronous or not.
  - "async" `bool` for the given example: `false`

- Key: "times_num" / Value: An `Array` containing a `Dictionary` for each time block. The dictionaries has the following key/value pairs:
  - Key: "start" / Value: A `float` of the time block's start time.
  - Key: "end" / Value: A `float` of the time block's end time.
  - The `float` value for a time takes its 24 hour format and divides the minutes by 60.
  - "times_num" `Array` for the given example: `[{"start"10.5:,"end":11.3333},{"start":13.0,"end":14.25}]`

- Key: "days_num" / Value: An `Array` with another `Array` for the days of each time block. Sunday has a value of 0, Monday of 1, and so on.
  - "days_num" `Array` for the given example: `[[1,3],[5]]`

