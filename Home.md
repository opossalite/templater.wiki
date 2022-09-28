## Configuration
Next to templater.py, you need a templates directory and a config.txt. The templates directory can be laid out in any way that you wish, and by default the entire tree in this directory will be copied to a new directory called output. You will specify variable values in config.txt, and Templater will automatically fill these into the provided template. You can also specify conditionals and exclude files in the config.

### Template
The template directory is very simple. You can specify where to place a variable by using this notation:

    $t{VARIABLE_NAME}
    
If the variable is defined in the config, then that placeholder will be replaced with the variable's value when the output directory is generated.

### Config
The config file is a little more intricate. First you can define comments by starting a line with '#'. Comments must be defined at the start of the line. You can define a variable in this fashion:

    VARIABLE_NAME {value}
    
Anything between the two curly braces will become part of the variable's value, including newlines and other whitespace. Thus, a variable definition can cover multiple lines in your config.

Here's a neat trick for "copying" the value of one variable to another. In reality this is simply pasting the text into the file, which Templater will then fill in with the first variable's value.

    VARIABLE_NAME {value}
    VARIABLE_NAME1 {$t{VARIABLE_NAME}}

Conditionals and if statements also exist. Here's an example:

    if (COLOR {blue} or (COLOR {green}))
    [CODE-BLOCK]
    else
    [CODE-BLOCK]
    end
    
Parentheses are not required in a conditional statement. Parentheses take first priority, then 'not', 'and', and finally 'or'. In this case, if the variable COLOR is equal to the value 'blue', or if COLOR is equal to 'green', then we'll run the first block. Otherwise, we will run the second code block. An else statement is not necessary, but an end statement is.

Next, we have the exclude keyword. This can be used to exclude a file or directory from being copied into the output folder, which is useful in cases where you want to copy a different file depending on a variable value.
    
    exclude "example.txt"
    exclude "examplefolder/example_config.ini"
    
There is also the ability to exclude from a check. This can be used to reduce the amount of messages if you'd prefer to skip checking a file or directory.

    exclude_check "example.txt"
    exclude_check "examplefolder"

Coming soon is the ability to simply copy a file without opening it to replace variables. This can be very useful for files where you don't have any variables to replace, or for non-text-based files like images, which cause Templater to crash.

    exclude_variables "example.png"
    exclude_variables "examplefolder"

### Checking
Templater has the ability to compare/check the output against a given directory on your computer. Depending on the use case, this may be very useful. A great example is dot files in Linux configs. I use the check feature in Templater to ensure the dot files on my computer match up with the output of Templater. Simply add either of these parameters when running Templater:

    --check [target_directory]
    -c [target_directory]

## Usage
To use this program, simply run this command if you have it installed to your system:

    templater [OPTIONS]

or this command if you copied the templater.py file to your directory:

    python templater.py [OPTIONS]

For information about what you could place in [OPTIONS], use the -h flag when running Templater.
    
Make sure a config file and a template directory are present. Any output directory that exists will be deleted and replaced.

## Common Errors

    The config file does not exist!
    The template folder does not exist!

You are missing a config.txt or a template/ folder in the directory the command was run or in the directory you specified with the -d flag. Make sure to provide both of these.

