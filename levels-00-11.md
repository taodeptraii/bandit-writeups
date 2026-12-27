# Bandit: Level 0 → 11

## Level 0 → 1
- Goal: Connect to the Bandit machine via SSH and find the password for the next level in a file in the home directory
- Commands used: `ssh`, `ls`, `cat`
- Approach: Use `ssh` to log in to the machine, `ls` to see what files are in the directory, then `cat` to read the file
- What I learned: How to connect to a remote machine with `ssh` and read a file in the home directory

## Level 1 → 2
- Goal: Read the password in a file named `-`
- Commands used: `ls`, `cat`
- Approach: Use `ls` to see the file; since the filename is just `-`, use `cat ./-` to specify the file path explicitly
- What I learned: Filenames starting with `-` can be misinterpreted by the shell as command options (or standard input), so prefixing with `./` makes it clear that it is a file path

## Level 2 → 3
- Goal: Read the password in a file whose name contains spaces
- Commands used: `ls`, `cat`
- Approach: Put the entire filename in `""` quotes when using `cat`
- What I learned: Spaces cause the shell to split the name into multiple parts, so it must be wrapped in `""` or escaped with `\` before each space

## Level 3 → 4
- Goal: Find the password in a hidden file inside the `inhere` directory
- Commands used: `ls -a`, `cd`, `cat`
- Approach: `cd inhere`, then `ls -a` to reveal the hidden file `...Hiding-From-You`, then `cat` to read it
- What I learned: Files starting with `.` are hidden files; plain `ls` does not show them, so `-a` must be added

## Level 4 → 5
- Goal: Find the password in the only human-readable file in the `inhere` directory
- Commands used: `ls`, `cd`, `file`, `cat`
- Approach: Enter the `inhere` directory, run `file ./*` to check each file's type, then `cat` the one identified as text (ASCII text)
- What I learned: Use `file` to tell whether a file is text or binary data without having to open it

## Level 5 → 6
- Goal: Find the password in a file in the `inhere` directory meeting 3 conditions: human-readable, 1033 bytes in size, not executable
- Commands used: `find`, `cat`
- Approach: Use `find . -type f -size 1033c ! -executable` to filter for the exact file, then `cat` to read it
- What I learned: `find` can filter files by type (`-type`), size (`-size`), and execute permission (`-executable`)

## Level 6 → 7
- Goal: Find the password somewhere on the server, in a file matching specific owner, group, and size conditions
- Commands used: `find`, `cat`
- Approach: Use `find /` to search the entire machine by user (`-user`), group (`-group`), and size (`-size`), add `2>/dev/null` to hide permission denied errors, then `cat` the file found
- What I learned: `find` can scan the entire system with multiple conditions, and `2>/dev/null` hides error lines so the output is easier to read

## Level 7 → 8
- Goal: Find the password in `data.txt`, located right next to the word `millionth`
- Commands used: `grep`
- Approach: Use `grep millionth data.txt` to print the line containing that word; the password is next to it
- What I learned: `grep` filters out lines containing a keyword in very large files, much faster than reading by eye

## Level 8 → 9
- Goal: Find the password in `data.txt`, which is the only line that occurs once
- Commands used: `sort`, `uniq`
- Approach: `sort data.txt | uniq -u`; `sort` places identical lines next to each other, and `|` pipes the output to `uniq -u` to print only the line appearing exactly once
- What I learned: `uniq` only compares adjacent lines so you must `sort` first, and `|` chains multiple commands into one line

## Level 9 → 10
- Goal: Find the password in a binary file, among a few human-readable strings preceded by several `=` characters
- Commands used: `strings`, `grep`
- Approach: `strings data.txt | grep "=="` to extract text strings from the binary file and filter lines containing `=`
- What I learned: `strings` extracts readable strings from a binary file

## Level 10 → 11
- Goal: Read the password in a file encoded in base64
- Commands used: `base64 -d`
- Approach: `base64 -d data.txt` to decode the content
- What I learned: Base64 is only an encoding format for transmitting data, not secure encryption—anyone can decode it without a key
