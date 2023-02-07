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

A Unix command that stands for "change mode." It is used to change the permissions on a file or directory, determining who can read, write, and execute the files. 

chmod 644 example.txt

![image](https://user-images.githubusercontent.com/64169117/217020661-81b6e352-dd8c-421c-97c9-d4513b3fc2ed.png)

# cp
A Unix command that stands for "copy." It is used to copy files or directories from one location to another.

# grep
A Unix command that stands for "global regular expression print." It is used to search for a specified pattern in a file or multiple files. The pattern can be specified as a regular expression, which allows for sophisticated pattern matching.

## Flags and Parameters

### keyword file
The "keyword" argument is the pattern that "grep" should search for, and the "file" argument specifies the file or files that "grep" should search in.

grep example sample.txt

![image](https://user-images.githubusercontent.com/64169117/217022349-fb1b3285-4a84-441a-997c-a6d6e019ad8c.png)

### -l

The -l (lowercase "L") flag is an option for the "grep" command. When used, it changes the output format so that only the names of files that contain the specified pattern are displayed, instead of the actual matching lines.

grep -l example sample.txt

![image](https://user-images.githubusercontent.com/64169117/217022850-b91fe95e-65d0-4cf7-90c6-5788f0dfadb6.png)

# head
A Unix command that is used to display the first few lines of a file. By default, "head" displays the first 10 lines of the specified file.

head sample.txt

![image](https://user-images.githubusercontent.com/64169117/217023420-543ec70e-e864-4662-9277-cd7bea21031f.png)

## Flags and Parameters

### -n

Used to specify a different number of lines to display followed by the number of lines you want to display.

head -n 5 sample.txt

![image](https://user-images.githubusercontent.com/64169117/217024743-de4eb848-7ea2-4651-bbf6-25351c5ce6ad.png)

# help 

A command that is used to display information about other commands. The exact behavior of the "help" command can vary depending on the operating system and shell being used, but in general, it provides information about how to use a particular command, including a description of the command's purpose, options, and arguments. 

## Flags and Parameters

### command

help command

![image](https://user-images.githubusercontent.com/64169117/217026599-ffb48bed-1ca6-4fa4-b57c-ca246ac38eaa.png)

# history

A command used in Unix-like operating systems to display a list of previously executed commands in the current shell session. The "history" command will show a list of the commands that have been entered in the terminal, along with a numbered list of those commands, allowing you to easily repeat a previously executed command by typing an exclamation point followed by the number of the command in the list.

history

![image](https://user-images.githubusercontent.com/64169117/217027102-55e56ffb-3eda-4358-adbc-236df9201484.png)

# less

A Unix command used to view the contents of a file in a paginated format. The "less" command allows you to view the contents of a file one screenful at a time, making it easier to navigate through long files than with commands like "cat" or "more".

less sample.txt

![image](https://user-images.githubusercontent.com/64169117/217027872-20f0f79f-dcaf-4619-ab9d-db5243b1d481.png)

## Flags and Parameters

### file
Specifies the file that is to be viewed. The "file" argument is a positional argument, meaning that it is required for the "less" command to function, and it specifies the target file that is to be displayed using the "less" command.

# ls
A command used in Unix-like operating systems to list the contents of a directory. The "ls" command lists the files and subdirectories within a specified directory, along with information about each file, such as its size, permissions, and modification date.

## Flags and Parameters

### -a
Used to display hidden files 

### -l
Used to output text in a long format.

### -h
Causes the size of each file to be displayed in "human-readable" format.

# mkdir
Is used to create a new directory in a Unix-like operating system. The mkdir command takes the name of the new directory as an argument and creates a new directory with that name in the current working directory.

# pwd
Stands for "print working directory". The "pwd" command is used to display the absolute path of the current working directory in a Unix-like operating system.

pwd
![image](https://user-images.githubusercontent.com/64169117/217030486-177b5c15-889a-4072-8b0f-8b972876148c.png)

and the output would be:

/home/user

![image](https://user-images.githubusercontent.com/64169117/217030628-46efb542-13a0-407f-8e89-f360c70ef11c.png)

# rm
Is used to remove (delete) files and directories in a Unix-like operating system. The rm command takes the names of one or more files or directories as arguments and deletes them from the file system.

rm file.txt

![image](https://user-images.githubusercontent.com/64169117/217031443-cd03d023-9920-42ef-8951-463ea9ecf995.png)

## Flags and Parameters

### file

Specifies the name of the file or directory that you want to delete. 

### -r

The "recursive" option causes the rm command to remove directories and their contents recursively. 

### fil*e

An example of shell globbing, which allows you to specify multiple file names that match a pattern. The `*` character is used as a wildcard, which matches zero or more characters. 

rm file*.txt

![image](https://user-images.githubusercontent.com/64169117/217032744-1eda769d-bc6a-4bea-b64a-963471fdf5ef.png)

### *file

rm *file

![image](https://user-images.githubusercontent.com/64169117/217032852-2f5782b8-9f7c-4c98-97a3-d17c76e4668d.png)

### file*

rm file*

![image](https://user-images.githubusercontent.com/64169117/217033154-81ec944c-ee34-4310-b013-4c49066273f9.png)

# split

Used to split a large file into smaller files. The original file is divided into multiple smaller files based on the specified size or number of lines. The split files are given unique names, typically with a suffix indicating the part number.

## Flags and Parameters

### file

Specifies the name of the file to be split

### -b
Specifies the size of each split file in bytes. It is used to divide the input file into multiple smaller files of a specified size. 

split -b 1000000 -n 10 large_file.txt

![image](https://user-images.githubusercontent.com/64169117/217043183-9644407d-c7ca-4c2f-ac48-f69deab1c64e.png)

### -l

Specifies the number of lines in each split file. It is used to divide the input file into multiple smaller files based on the number of lines. 

split -l 10 large_file.txt

![image](https://user-images.githubusercontent.com/64169117/217043564-04c494de-5dde-4d86-a9df-d4c4dd9a0626.png)

# sort

Used to sort and merge text files. It sorts lines of text in a specified file or standard input and writes the result to standard output. 

sort file1.txt file2.txt > sorted_file.txt

![image](https://user-images.githubusercontent.com/64169117/217326426-1956360a-1490-4d39-a457-dc0e5c1cf0a4.png)

# tail

Used to display the last few lines of a text file or standard input. 

## Flags and Parameters

### -n 

Specific and display the number of lines of code. 

tail -n 20 file.txt

![image](https://user-images.githubusercontent.com/64169117/217326964-3c32b456-20c0-462f-a04a-256855d7943e.png)

# touch
 
Used to create new empty files or to update the timestamps of existing files. 

## Flags and Parameters

### -m

Used to set the modification time of a file. When this flag is used, the modification time of the specified file is set to the specified time, and the access time is not changed. 

touch -m file.txt

![image](https://user-images.githubusercontent.com/64169117/217328241-aed146e6-fe28-4df0-a1a1-4900d07cf720.png)

touch -m "2022-12-31 23:59:59" file.txt

![image](https://user-images.githubusercontent.com/64169117/217328292-66021502-16c1-4555-96f8-937c12bd5985.png)

### -a

Used to change only the access time of the file and not the modification time. When this flag is used, the access time of the specified file is set to the current time, and the modification time is not changed. 

touch -a file.txt

![image](https://user-images.githubusercontent.com/64169117/217328781-75f2acb7-68f0-4198-b176-d4d9e619d0c5.png)

# ! (Bang)

The ! symbol is used in the shell to perform history expansion, which allows you to use commands from your command history. When you type `!` followed by a string or number, the shell searches your command history for the most recent command that begins with that specified string or has the specified number. 

# who

Used to display information about users who are currently logged in to the system. The information displayed includes the user's username, the terminal name or device associated with the user, the date and time the user logged in, and the hostname or IP address of the machine the user is logged in from. 

