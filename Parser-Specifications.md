#### Understandable syntax
* ```{name}``` will add a floating task
* ```{name} by {date}``` will add a task with deadline on the date specified, at 23.59
* ```{name} by {time}``` will add a task with deadline on today, at the time specified
* ```{name} by {date} {time}``` or ```{task name} by {time} {date}``` will add a task with deadline on the date and time specified
* ```{name} (on) {date} from {time} to {time}``` will create a new event on the same date, with the specified timing. Note that the word ```on``` is optional, hence it's put inside a bracket.
* ```{name} from {date} {time} to {date} {time}``` will create a new event on potentially different date. Note that instead of writing ```{date}``` before ```{time}```, the other order is also allowed.
* ```delete {num}``` - ```{num}``` is the number of the task as displayed to the user
* ```mark {num} (as done)``` - ```{num}``` is the number of the task as displayed to the user
* `search {filter} {filter} ...`:  can use as many filters as the user wanted
* `clear`: clear the search results
* `help`: show help
* `undo`: undo the previous command
* `redo`: redo the undoed command
* `rename {num} to {name}`
* `reschedule {num} to {date}`
* `reschedule {num} to {time}`
* `reschedule {num} to {date} {time}`
* `extend {num} to {date}`
* `extend {num} to {time}`
* `extend {num} to {date} {time}`

Note that all words are case insensitive, e.g. you can type ```BY``` or ```bY``` instead of ```by```

#### {name}
is a string of characters

#### {date}
can be either one of the following:
* ```today```
* ```tomorrow```
* ```{day of the week}```, either full word e.g. ```Monday``` or just the first 3 letters e.g. ```Mon```
* ```{day}/{month}/{year}``` e.g. ```31/12/2016``` (can also use ```-``` instead of ```/```)
* ```{day}/{month}``` e.g. ```31/12```. Year will be interpreted as the current year (can also use ```-``` instead of ```/```)
* ```{day} {month}, {year}``` e.g. ```10 Jan, 2015``` (comma is optional, the order of ```{day}``` and ```{month}``` can be interchanged
* ```{day} {month}``` e.g. ```Jan, 10``` (comma is optional, the order of ```{day}``` and ```{month}``` can be interchanged, the year will be interpreted as the current year
* ```this {day of the week}``` (understood by the parser but unresolved due to ambiguity)
* ```next {day of the week}``` (understood by the parser but unresolved due to ambiguity)

Notes:
* {month} can also be the full English word or the first 3 letters of the month e.g. ```Dec```, ```april```
* {day} can have ordinal ending e.g. `1st`, `4th`
* Ambiguous date and time expression like ```10 Jan 11``` will be treated as a date, i.e. 10th january of the year 11. To specify 11 o'clock of 10 January, or 10 o'clock of 11 January, use more explicit time expression e.g. ```10 a.m. Jan 11``` or ```10 Jan 11.00```

#### {time}
can be of the forms:
* ```{hour}``` (24 hour format). Minute will be interpreted as zero
* ```{hour}.{minute}``` or ```{hour}:{minute}``` (24 hour format) e.g. ```10.20```, ```23:35```
* ```{hour} am/p.m.``` e.g. ``` 11 a.m.```, ```12pm```
* ```{hour}.{minute} am/p.m.``` or ```{hour}:{minute} am/p.m.``` e.g. ```10.30 pm```

#### {filter}
* `task(s)`: search for tasks only (not implemented)
* `event(s)`: search for events only (not implemented)
* `before {date}`: note that for event this will include events starting before the specified date but ending after it
* `after {date}`: note that for event this will include events starting before the specified date but ending after it
* `on {date}`: note that for event this will include events starting before the specified date and ending after it
* `before {time}`
* `after {time}`
* `before {datetime}`
* `after {datetime}`
* `(contain(s)) {words}`: search for certain keywords