#### Common syntax
Note: elements inside parenthesis `()` are optional
* `{string}` E.g. `Learn German vocab`
* `{string} by {date} {time}` E.g. `Prepare meeting agenda by 2pm May 10`, `Complete report by May 10` ({date} and {time} can swap position)
* `{string} (on) {date} from {time} to {time}` E.g. `Meeting with boss on Tuesday from 2pm to 4pm`, `Meeting with boss from 4pm to 6pm`
* `delete {id}` E.g. `delete d1`
* `mark {id} (as done)` E.g. `mark d1`
* `unmark {id}` E.g. `unmark d1`
* `search {filter}, {filter} ...` E.g. `search contain meeting, after next monday`
* `undo`
* `redo`

#### Adding a task/event
Note: elements inside parenthesis `()` are optional
* `{string}` will add a floating task. E.g. `Learn German vocab`
* `{string} by {date} {time}` will add a task with deadline on the date and time specified. {date} can be omitted if the date is today. {time} can be omitted to mean the end of the day. E.g. `Prepare meeting agenda by 2pm May 10` ({date} and {time} can swap position)
* `{string} (on) {date} from {time} to {time}` will create a new event on the same date, with the specified timing. If {date} is omitted, it will be interpreted as today. E.g. `Meeting with boss on Tuesday from 2pm to 4pm`
* `{string} from {date} {time} to {date} {time}` will create a new event on potentially different date. E.g. `Overnight camp from 1pm 7 April to 11am 8 April`
* `{string} (at/on) {time} {date}` will create a new event on the specified date, at the specified timing with a default duration of 1 hour. E.g. `Meeting at 10am tomorrow`

#### Delete a task/event
* `delete {id}` will delete the task/event. E.g. `delete d1`

#### Mark a task/event as completed
* `mark {id} (as done)` will mark the task/event as completed. E.g. `mark d1`

#### Mark a task/event as not completed
* `unmark {id}` will mark the task/event as not yet completed. E.g. `unmark d1`

#### Search
* `search {filter}, {filter} ...` will search for tasks/events that satisfy all the filters. E.g. `search contain meeting, after next monday`
* `hide search`: hide the search results

{filter} can be one of the following:
* `before {date}`
* `after {date}`
* `on {date}`
* `at {time}`: searching for task/event at the specified time +-30 minutes
* `before {time}`
* `after {time}`
* `before {date} {time}`
* `after {date} {time}`
* `(contain(s)) {words}`: search for certain keywords

#### Change the details of a task/event
* `rename {id} to {string}` changes the name of a task/event. `rename` can be replaced by `change` or `change name`
* `reschedule {id} to {date} {time}` changes the deadline of a task, or the starting time of an event. {date} can be omitted if only {time} needs to be changed. Similarly, {time} can be omitted if only {date} needs to be changed. `reschedule` can also be replaced by `change start`
* `extend {id} to {date} {time}` changes the ending time of an event. {date} can be omitted if only time needs to be changed. Similarly, {time} can be omitted if only date needs to be changed. `extend` can also be replaced by `change end`
* `shift {id} to {date} {time}` changes the starting time of an event to the specified time and also change the ending time such that the duration of the event stays the same. {date} can be omitted if only time needs to be changed. Similarly, {time} can be omitted if only date needs to be changed.
* `change {id} to from {date} {time} to {date} {time} changes both the starting and ending time of an event. {date} can be omitted if only time needs to be changed. Similarly, {time} can be omitted if only date needs to be changed. `change` can be replaced by `reschedule`, `extend` or `shift`

#### {date}
can be either one of the following:
* `today`
* `tomorrow`
* `{day}/{month}/{year}` e.g. `31/12/2016` (can also use `-` instead of `/`)
* `{day}/{month}` e.g. `31/12`. Year will be interpreted as the current year (can also use `-` instead of `/`)
* `{day} {month}, {year}` e.g. `10 Jan, 2015` (comma is optional, the order of `{day}` and `{month}` can be interchanged
* `{day} {month}` e.g. `Jan, 10` (comma is optional, the order of `{day}` and `{month}` can be interchanged, the year will be interpreted as the current year
* `(this) {day of the week}` e.g. `this tuesday` means the 1st tuesday after today
* `next {day of the week}` e.g. `next tuesday` means the tuesday of next week

Notes:
* `{day of the week}` can be either full word e.g. `Monday` or just the first 3 letters e.g. `Mon`
* {month} can also be the full English word or the first 3 letters of the month e.g. `Dec`, `april`
* {day} can have ordinal ending e.g. `1st`, `4th`
* Ambiguous date and time expression like `10 Jan 11` will be treated as a date, i.e. 10th january of the year 11. To specify 11 o'clock of 10 January, or 10 o'clock of 11 January, use more explicit time expression e.g. `10 a.m. Jan 11` or `10 Jan 11.00`

#### {time}
can be of the forms:
* `{hour}` (24 hour format). Minute will be interpreted as zero
* `{hour}.{minute}` or `{hour}:{minute}` (24 hour format) e.g. `10.20`, `23:35`
* `{hour} am/p.m.` e.g. ` 11 a.m.`, `12pm`
* `{hour}.{minute} am/p.m.` or `{hour}:{minute} am/p.m.` e.g. `10.30 pm`

#### Alias-related commands
* `alias add {aliasable keyword} {word}` will make {word} an alias for the {aliasable keyword}
* `alias delete {word}` will delete {word} from the alias table
* `alias list` or `alias show` will display the alias table which contains all aliases and what keywords they are aliases of