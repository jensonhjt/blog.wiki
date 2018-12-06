https://unix.stackexchange.com/questions/195113/how-to-remove-the-esc-characters-from-notepad

What should be removed is not simply the ASCII escape character, but the entire escape sequence, which terminates the the "m".

In Notepad++, you can substitute regular expressions. Using an answer by @progm as a starting point, this expression will search for escape sequences for colors:

\x1b\[[0-9;]*m
Tick off Search Mode = Regular expression, and click Find Next.

Further reading:

Notepad++, How to remove all non ascii characters with regex?

https://stackoverflow.com/questions/20889996/notepad-how-to-remove-all-non-ascii-characters-with-regex
