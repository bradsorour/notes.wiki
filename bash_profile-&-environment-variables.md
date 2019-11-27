## Displaying current environment variables
This is very easy. Just open the Terminal and run the command `printenv` as shown below.
However, for displaying the value of any specific environment variable run the echo `$[variable name]` on the terminal.

## Setting temporary environment variable using terminal
If the environment variable you wish to set is to be used once or twice, you would like to set a temporary variable for it, avoiding unwanted variables staying in the system. You can do this simply by opening the terminal and running `export` command followed by the variable name and its value.

## Setting permanent environment variable using terminal
Since Mac uses bash shell, so the environment variables can be added to the `.bash_profile` directory, for the current user. The path to this file can be found using the command:

`LDNTRNML010087:~ brad.sorour$ ~/.bash_profile`

This will open the .bash_profile file in the terminal.

`LDNTRNML010087:~ brad.sorour$ nano .bash_profile`

Alternatively,

`LDNTRNML010087:~ brad.sorour$ vim ~/.bash_profile`

This will open the .bash_profile file in the terminal. Note: If there is no file named .bash_profile, then this above nano command will create a new file named .bash_profile .

Now move to the end of the file, go to the next line. Now add the desired environment variables using export command as we did before.

## Refreshing environment variables in the terminal
If swapping out environment variables (i.e. Docmosis local vs remote) then stop the running process and run the following command to update the environment variables in the terminal (with the new changes made to your bash_profile):

`LDNTRNML010087:~ brad.sorour$ source ~/.bash_profile`

This will refresh the terminal setting.