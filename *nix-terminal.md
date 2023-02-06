| Command   | Flags/Params  |  Author | Description/Notes                                                                               |                 
| -------   | ------------- | ------- | ----------------------------------------------------------------------------------------------- |
| [cat]     |    file       |   ASM   | Concatenate and display the contents of files.                                                  |
|           | file1 file2 N |   ASM   |                                                                                                 |
|           |     -n        |   ASM   |                                                                                                 |
| [cd]      |   directory   |   ASM   | Change the current working directory.                                                           |
|           |  <no input>   |   ASM   |                                                                                                 |
|           |      ~        |   ASM   |                                                                                                 |
|           |      ..       |   ASM   |                                                                                                 |
| [chmod]   |   file/dir    |   ASM   | Change the permissions of a file or directory.                                                  |
| [cp]      | file 1 file 2 |   ASM   | Copy file or directories.                                                                       |
| [grep]    | keyword file  |   ASM   | Used to search for a specific pattern of text in a file or in the output of another command.    | 
|           |      -l       |   ASM   |                                                                                                 |
| [head]    |     file      |   ASM   | Displays the first few lines of a file.                                                         |
|           |      -n       |   ASM   |                                                                                                 |
| [history] |               |   ASM   | Used to display a list of commands that have been entered in the current shell session.         |
| [less]    |     file      |   ASM   | Used to view the contents of a file in a paged manner.                                          |
| [ls]      |               |   ASM   | Lists the files and directories in the current working directory.                               |
|           |      -a       |   ASM   |                                                                                                 |
|           |      -l       |   ASM   |                                                                                                 |
|           |      -h       |   ASM   |                                                                                                 |
| [mkdir]   |   directory   |   ASM   | Create and new directory.                                                                       |
| [mv]      | file 1 file 2 |   ASM   | Move or rename files or directories.                                                            |
| [pwd]     |               |   ASM   | Display the path of the current working directory.                                              |
| [rm]      |     file      |   ASM   | Remove files or directories.                                                                    |
|           |      -r       |   ASM   |                                                                                                 |
|           |     fil*e     |   ASM   |                                                                                                 |
|           |     *file     |   ASM   |                                                                                                 |
|           |     file*     |   ASM   |                                                                                                 |
| [split]   |     file      |   ASM   | Splits larger files into smaller files.                                                         |
|           |      -b       |   ASM   |                                                                                                 |
|           |      -l       |   ASM   |                                                                                                 |
| [sort]    |     file      |   ASM   | Used to sort the contents of a file or the output of a command in a specified order.            |
| [tail]    |     file      |   ASM   | Used to display the end or the specified number of lines of a file or the output of a command.  |
|           |      -n       |   ASM   |                                                                                                 |
| [touch]   |     file      |   ASM   | Create and empty file.                                                                          |
|           |      -m       |   ASM   |                                                                                                 |
|           |      -a       |   ASM   |                                                                                                 |
| [!]       |               |   ASM   | Used as a history expansion operator to run a previously executed command.                      |
| [who]     |               |   ASM   | Displays information about the users currently logged into the system.                          | 
|  |  |  |  |

# Cat
The 'cat' command in Linux is used to concatenate and display the contents of one or more files in the terminal. It can also be used to create new files or to append the contents of one file to another. The command can be used in the following way:

$ cat file1.txt
This is the contents of file1.txt

![image](https://user-images.githubusercontent.com/64169117/216869682-34061b26-a3ba-4d8c-bcd5-aa8bcb30a2af.png)

## Flags and Parameters
### -n
The -n flag when used with the cat command adds line numbers to the output. For example:

$ cat -n file.txt
     1  This is the first line of the file.
     2  This is the second line of the file.
     3  This is the third line of the file.

![image](https://user-images.githubusercontent.com/64169117/216870179-d1682854-fc2b-4f6a-8f1d-098674a68de3.png)

In this example, -n is used to number each line of the contents of file.txt, starting from 1.

### multiple files

If multiple files are specified, cat will display the contents of each file one after the other:

$ cat file1.txt file2.txt
This is the contents of file1.txt
This is the contents of file2.txt

![image](https://user-images.githubusercontent.com/64169117/216869773-a7f89cdf-d6dc-4b22-a111-e0f35fd485de.png)

# cd
The `cd` (change directory) command is used to change the current working directory in a Linux terminal. The current working directory is the directory where you are currently located in the file system, and all relative file paths are resolved based on it.

## Flags and Parameters
### directory

The directory or - (dash) symbol in conjunction with the cd command is a shorthand for the previous working directory. When you use cd -, it changes the current working directory back to the directory you were in before your last cd command.

### <no input>

`<no input>` in conjunction with the `cd` command changes the current working directory to the home directory of the current user.

For example:

$ cd
$ pwd
/home/user

![image](https://user-images.githubusercontent.com/64169117/216871917-5bd4305c-402d-4252-aab4-7221e3630ea6.png)

### ~

The ~ (tilde) symbol is a shorthand for the home directory of the current user. When used with the cd command, it changes the current working directory to the home directory. For example:

$ cd ~

![image](https://user-images.githubusercontent.com/64169117/216870818-c780b858-113b-408b-936a-fd643552e524.png)

### ..

The `..` (double dot) in conjunction with the `cd` command changes the current working directory to the parent directory.

For example, if you are in the directory `/home/user/docs`, you can use the `cd ..` command to change to the parent directory `/home/user`:

$ cd /home/user/docs
$ pwd
/home/user/docs
$ cd ..
$ pwd
/home/user

![image](https://user-images.githubusercontent.com/64169117/216872253-e01c7595-c73d-434e-b017-0a2efdb41f95.png)

# chmod
## Flags and Parameters

# cp
## Flags and Parameters

# grep
## Flags and Parameters
### keyword file
### -l

# head
## Flags and Parameters
### file
### -n

# help 
## Flags and Parameters
### command

# history

# less
## Flags and Parameters
### file

# ls
## Flags and Parameters
### -a
### -l
### -h

# mkdir
## Flags and Parameters
### file 1 file 2

# pwd

# rm
## Flags and Parameters
### file
### -r
### fil*e
### *file
### file*

# split
## Flags and Parameters
### file
### -b
### -l

# sort
## Flags and Parameters
### file

# tail
## Flags and Parameters
### file
### -n 
# touch 
## Flags and Parameters
### file
### -m
### -a

# !

# who

