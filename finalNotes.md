# Final Exam Study Notes

## Questions

### a. How to clone a GitHub Repository:
   - `git clone https://github.com/username/repository-name.git`
### b. How to use git commands ?
* git init                   # Initialize a repository
* git add filename           # Stage changes
* git commit -m "message"    # Commit changes
* git push                   # Push to remote repository
* git pull                   # Pull from remote repository
* git status                 # Check repository status
### c. How to write a Markdown file with images and formatting
Basic formatting: 
# Heading 1
## Heading 2

**Bold text**
*Italic text*

1. Ordered list item
2. Another item

- Unordered list
- Another item

`inline code`

## Code block:

[Link text](https://example.com)

## Adding Images:

![Alt text](image.jpg)
![Logo](https://example.com/logo.png)

### d. How to convert a Markdown file to PDF
- If you use vs code you can right click to the file and export it to pdf file or Using Pandoc (most common method): `pandoc file.md -o file.pdf`

1. How to compress (zip) a directory/folder in Debian
### Create zip file
zip -r archive.zip directory/

2. Absolute paths vs Relative paths:
- Absolute Paths start from root (/)
    - touch /home/user/documents/file.txt
    - ls /etc/apt/sources.list   
- Relative paths start from current directory:
    - touch documents/file.txt
    - ls ../config/

3. How to work with manual pages (man command)
- man command_name          # View manual for a command
- man -k keyword           # Search for commands related to keyword
4. How to parse (search) in manual pages
- Within a man page:
  - /pattern - Search forward for pattern

  - ?pattern - Search backward for pattern

  - n - Go to next match

  - N - Go to previous match
5. How to redirect output
- (>) -Redirect output, overwriting file
- (>>) -Redirect output, appending to file
- | -pipe output to another command

6. How to append output to a file:
* `echo "new text"` >> file.txt
* `ls -la` >> directory_listing.txt

7. How and when to use pipes
* Use pipes to chain commands, passing output of one as input to another: 
  * ls -la | grep ".txt"          # List files and filter for .txt
  * cat file.txt | wc -l          # Count lines in file
8. Using echo and redirection to create files
* `echo "Hello World"` > newfile.txt
* `echo -e` `"Line 1`\n`Line 2`\n`Line 3"` > multiline.txt

9. How to use wildcards
* `cp` *.txt destination/         # Copy all .txt files
* `mv` file*.jpg images/         # Move files starting with "file" and ending .jpg
* `rm` *.tmp                     # Remove all .tmp files

10. How to use brace expansion
* `mkdir -p` project/{src,doc,tests,bin}   # create multiple directories
* `touch` file{1..5}.txt  # Create multiple files
* mkdir -p images/{jpg,png,gif}_{small,medium,large}  #Comples expansion

11. How to create a simple "hello world" shell script
* `#!/bin/bash`
`#` hello.sh
`echo "Hello World!"`

12. How to use variables in shell script: 
* #!/bin/bash
NAME=`"John"`
`echo "Hello,` $NAME"

#Command substitution
`DATE=$(date)`
`echo "Today is` $DATE"


# COMMAND REFERENCES

1. ## awk
Definition: Pattern scanning and processing language
Syntax: `awk 'pattern {action}' file`


* awk '{print $1}' file.txt  (Print first column)
![awkExample](awkExample.png)


* awk '/error/ {print $0}' log.txt (Print lines matching pattern)


* awk -F':' '{print $1, $3}' /etc/passwd (Print specific columns with separator)  


2. ## cat
Definition: Concatenate and display files
Syntax: cat [options] [file...]

* Display file content
`cat file.txt`

* Display multiple files
`cat file1.txt file2.txt`
![catExample](catExample.png)

* Create file from keyboard input
`cat > newfile.txt`

* Append to file
`cat file1.txt >> file2.txt`

3. ## cp
Definition: Copy files and directories
Syntax: cp [options] source destination

* Copy file
`cp file.txt backup/`

* Copy directory recursively
`cp -r directory/ backup/`

* Copy with verbose output
`cp -v source.txt destination.txt`

3. ## grep
Definition: Search for patterns in files
Syntax: grep [options] pattern [file...]
* Basic search
`grep "error" log.txt`

* Case-insensitive search
`grep -i "ERROR" log.txt`

* Recursive search
`grep -r "function" src/`

* Count matches
`grep -c "pattern" file.txt`

4. ## head
Definition: Output first part of files
Syntax: head [options] [file...]
* Show first 10 lines (default)
`head file.txt`

* Show first 5 lines
`head -n 5 file.txt`

* Show first 20 characters
`head -c 20 file.txt`

5. ## ls
Definition: List directory contents
Syntax: ls [options] [file...]

* List with details
`ls -la`

* List human readable sizes
`ls -lh`

* List sorted by size
`ls -lS`

* List directories only
`ls -d */`

6. ## man
Definition: Display manual pages
Syntax: man [section] command

* View manual for ls
`man ls`

* Search for keyword
`man -k "copy"`

* View specific section
`man 5 passwd`

6. ## mkdir
Definition: Create directories
Syntax: mkdir [options] directory...

* Create single directory
`mkdir newdir`

* Create multiple directories
`mkdir dir1 dir2 dir3`

* Create nested directories
`mkdir -p parent/child/grandchild`

7. ## mv
Definition: Move/rename files and directories
Syntax: mv [options] source destination

* Rename file
`mv oldname.txt newname.txt`

* Move file to directory
`mv file.txt destination/`

* Move multiple files
`mv file1.txt file2.txt directory/`

8. ## tac 
Definition: Concatenate and print
files in reverse
Syntax: tac [file...]

* Reverse file content
`tac file.txt`

* Reverse multiple files
`tac file1.txt file2.txt`

9. ## tail
Definition: Output last part of files
Syntax: tail [options] [file...]
* Show last 10 lines (default)
`tail file.txt`

* Show last 5 lines
`tail -n 5 file.txt`

* Follow file changes (log monitoring)
`tail -f log.txt`

10. ## touch
Definition: Change file timestamps or create empty files
Syntax: touch [options] file...
* Create empty file
`touch newfile.txt`

* Create multiple files
`touch file1.txt file2.txt file3.txt`

* Update timestamp
`touch existing.txt`

11. ## tr 
Definition: Translate or delete characters
Syntax: tr [options] set1 set2

* Convert lowercase to uppercase
`echo "hello" | tr 'a-z' 'A-Z'`

* Delete specific characters
`echo "text with spaces" | tr -d ' '`

* Replace characters
`echo "abc" | tr 'a-c' 'x-z'`

12. ## tree
Definition: Display directory tree structure
Syntax: tree [options] [directory]

* Show directory tree
`tree`

* Show with hidden files
`tree -a`

* Show only directories
`tree -d`

* Show with full path
`tree -f`