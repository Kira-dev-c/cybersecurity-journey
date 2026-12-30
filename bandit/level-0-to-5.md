Today I started playing OverTheWire Bandit and completed my first 5 levels. I learned some basic Linux commands and how to use SSH. 
Level 0 → 1
I connected to the Bandit server using SSH.
ssh bandit0@bandit.labs.overthewire.org -p 2220
After logging in, I found a file called readme and read it.
ls
cat readme
What I learned: How to connect to a remote server and read a file.
Level 1 → 2
In this level, the file name was -. I learned that I could read it by adding ./ before the filename.
cat ./-
Level 2 → 3
This time, the filename contained spaces. I used double quotes to read it.
cat "spaces in this filename"
What I learned: Use quotes when a filename contains spaces.
Level 3 → 4
The password was inside a hidden file in the inhere directory.
cd inhere
ls -la
cat .hidden
I learned that hidden files in Linux usually start with a dot.
Level 4 → 5
There were multiple files in the directory, but only one contained readable text. I used the file command to check their types.
cd inhere
file ./*
cat ./-file07
What I learned: The file command helps me identify different file types.
Commands I learned today
- ssh — Connect to a remote server
- ls — List files
- ls -la — Show all files, including hidden ones
- cd — Change directory
- cat — Read files
- file — Check file types
My Progress
- [x] Level 0
- [x] Level 1
- [x] Level 2
- [x] Level 3
- [x] Level 4
Current level Level 5

Final thoughts

Today was a good start. I learned a few new Linux commands and got some hands-on practice using the terminal. I'll continue with the next levels tomorrow.

Challenge: [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
