In these levels, I learned how to find files, search for specific words, remove duplicate lines, and decode encoded data using Linux commands.
Level 6 → 7
In this level, I had to find a file somewhere on the server. The file had a specific owner, group, and size.

I used the find command to locate it.
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
Then I used cat to read the file.

What I learned: The find command can search for files based on their owner, group, and size. The 2>/dev/null part hides error messages.
Level 7 → 8
In this level, I had a large file called data.txt. The password was next to the word millionth.

I used grep to search for that word.
grep "millionth" data.txt
What I learned: grep is useful for finding specific words in large files.
Level 8 → 9
In this level, most lines in data.txt were repeated. Only one line was unique.

I sorted the file and used uniq -u to find that line.
sort data.txt | uniq -u
What I learned: sort arranges lines in order, and uniq -u shows lines that occur only once in the sorted input. The | operator passes the output of one command to another.
Level 9 → 10
In this level, the password was hidden among readable strings in a file. It was preceded by several = characters.

I used the strings command to extract readable text.
strings data.txt | grep "="
What I learned: strings can extract readable text from binary files.
Level 10 → 11
In this level, the data was encoded using Base64.

I decoded it with the following command.
base64 -d data.txt
What I learned: Base64 is an encoding format. The -d option decodes the data.
Commands I Learned
- find — Search for files and directories.
- grep — Search for specific text.
- sort — Sort lines in a file.
- uniq -u — Show lines that occur only once in sorted input.
- strings — Extract readable text from binary files.
- base64 -d — Decode Base64 data.
- | — Pass output between commands.
Final Thoughts
These levels helped me understand how powerful Linux commands can be when used together. I also got some practice searching through files and decoding data. I'll keep practicing and move on to the next levels.
