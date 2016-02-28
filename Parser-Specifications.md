#### Understandable syntax
* ```{task name}``` will add a floating task
* ```{task name} by {date}``` will add a task with deadline on the date specified, at 23.59
* ```{task name} by {time}``` will add a task with deadline on today, at the time specified
* ```{task name} by {date} {time}``` or ```{task name} by {time} {date}``` will add a task with deadline on the date and time specified

Note that all words are case insensitive, e.g. you can type ```BY``` or ```bY``` instead of ```by```

#### {task name}
is a string of alphanumerical words separated by spaces. Support for other characters will come later.

#### {date}
can be either one of the following:
* ```today```
* ```tomorrow```
* ```{day of the week}```, either full word e.g. ```Monday``` or just the first 3 letters e.g. ```Mon```
* ```{day}/{month}/{year}``` e.g. ```31/12/2016```
* ```{day}/{month}``` e.g. ```31/12```. Year will be interpreted as the current year.
* ```this {day of the week}``` (understood by the parser but unresolved due to ambiguity)
* ```next {day of the week}``` (understood by the parser but unresolved due to ambiguity)

#### {time}
can be of the forms:
* ```{hour}``` (24 hour format). Minute will be interpreted as zero
* ```{hour}.{minute}``` or ```{hour}:{minute}``` (24 hour format) e.g. 10.20, 23:35
