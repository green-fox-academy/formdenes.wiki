# This is where all Command Line Input things go
***
## CLI - Table of Content
* [Basics](#basics)
* [Environment variables](#environment-variables)
* [Commands](#frequently-used-commands)
* [Git](#git)
* [Bash scripting](#bash-scripting)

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
***
## Git
| Name | Description |  |  |
| --- | --- | --- | --- |
| init | Create repo. |
| clone | 
| add | adding files to staging area | . | Adding all files | 
| status | check status of working tree |
| commit | committing changes from staging area | -m | "commit message" |
| push | push to remote repo | origin <branch> |
| pull | pull from remote repo |
| clone | copy repo to current folder |
| checkout | crate a new branch "feature_x" | -b feature_x |
|  | | master | switch back to master | 
| branch | delete the branch "feature_x" | -d feautre_x |
| merge | merging current branch with <branch> | <branch> |
| diff | preview changes | <source branch> <target branch> |
| fetch | pull without merge | 
***
## Bash scripting
### Variables
* `greeting="Hello"`
* accessing: `$greeting`
### Conditional
```
if [$index -lt 5]
then
 echo $index  
else  
 echo 5  
fi
```
#### Operators
* Equal: =
* Not equal: = 
* Less than or equal: -le
* Less than: lt
* Greater than or equal: -ge
* Greater than: -gt
* Is null: -z
* Equal: ==
* Not equal: !=
### Loops
```
for word in $paragraph
do
 echo $word
done
```
```
while [$index -lt 5 ]
do
 echo $index
 index=$((index + 1))
done
```
```
until [$index -eg 5]
do
 echo $index
 index=$((index + 1))
done
```
### Inputs
* read number
* `$1, $2, ...`
* `files=/some/directory/*`
### Aliases
* `alias saycolors='./saycolors.sh'`
* `alias saycolors='./saycolors.sh"green"'`