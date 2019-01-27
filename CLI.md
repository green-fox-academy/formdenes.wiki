# This is where all Command Line Input things go
***
## CLI - Table of Content
* [Basics](##basics)
* [Environment variables](##environment-variables)
* [Commands](##frequently-used-commands)

***
## Basics
|  | Full Name | Description |
| --- | --- | --- |
| stdin | Standard Input | Information inputted into the terminal through input device. |
| stdout | Standard Output | Information outputted after a process is run. |
| stderr | Standard error | An error massage outputted by a failed process. |
***
## Environment variables
| Name | Description |
| --- | --- |
| USER | "Denes Formanek" |
| $USER | Returning var. value |
| export | Makes it persistent | 
| $PS1 | Command promt. var. |
| $HOME | The path to the Home dir. |
***
## Frequently used commands
| Name | Description |  |  |
| --- | --- | --- | --- |
| pwd | Print Working Directory |
| cd | Change directory | ../ | Go up|
| | | ~ | Home Dir. |
| ls | List files and dir-s | -a | List all files |
| | | -l | Long format |
| | | -t | Order by last modified |
| mkdir | Make dir. | 
| cp | Copy file(s) to dir. | dir1/dir2/{file1,file2} dir3/ | copy multiple files |
| rm | Remove | -r | Recursive |
| mv | Move file(s) to dir. | file1 ./filenew | Rename |
| touch | Create file to dir. |
| nano | Open file with text editor |
| * | Wildcard | 
| >,< | Redirect | | It will overwrite |
| >> | Redirect | | It will append |
| \| | Pipe | | Takes stdout on left and pipes it as a stdin to the command on the right |
| cat | Outputs the contents of a file |
| echo | stdin to the console |
| wc | Word Count | | Outputs the number of lines, words, and char-s |
| sort | Sorts stdin alphabetically to stdout. |
| uniq | Unique | | Filters out duplicate lines. |
| grep | Global Regular Expression Print | | Searches for matching patterns. Case sensitive. |
| | | -i | Case insensitive |
| | | -r | Recursive |
| | | -l | Files with matches |
| sed | Stream Editor | 's/search/replacement/g' | s-substitution g-global |