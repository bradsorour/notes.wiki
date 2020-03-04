[https://github.com/juanfrans/notes/wiki/Basic-Commands-(Terminal)](https://github.com/juanfrans/notes/wiki/Basic-Commands-(Terminal))

### Navigating in the Terminal
* `ctrl+A` - moves to start of line.
* `ctrl+E` - moves to end of line.
* `ctrl+B` - moves back one character.
* `ctrl+F` - moves forward one character.
* `ctrl+U` - deletes from cursor to start of line.
* `ctrl+K` - deletes from cursor to end of line.
* `ctrl+W` - deletes from cursor to beginning of current word.

***

### Run a .sh (shell) script
Give execute permission to your script:

`$ chmod +x /path/to/yourscript.sh` 

or

`$ sudo chmod 755 /path/to/yourscript.sh`

And to run your script:

`$ /path/to/yourscript.sh`

Since . refers to the current directory: if yourscript.sh is in the current directory, you can simplify this to:

`$ ./yourscript.sh`