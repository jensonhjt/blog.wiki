https://unix.stackexchange.com/questions/195113/how-to-remove-the-esc-characters-from-notepad

What should be removed is not simply the ASCII escape character, but the entire escape sequence, which terminates the the "m".

In Notepad++, you can substitute regular expressions. Using an answer by @progm as a starting point, this expression will search for escape sequences for colors:

\x1b\[[0-9;]*m
Tick off Search Mode = Regular expression, and click Find Next.

Further reading:

Notepad++, How to remove all non ascii characters with regex?

https://stackoverflow.com/questions/20889996/notepad-how-to-remove-all-non-ascii-characters-with-regex


notepad正则删除关键词所在行

比如要去掉所有含有嘻哈的行的操作

Ctrl+F 查找：

^.*嘻哈.*$

替换为：（空）

如果不留空行：
查找：

^.*嘻哈.*\r?\n

替换为：（空）
注意：
Notepad++的[全部替换]受[方向]约束，所以如果想“向下”全部替换，要把光标放到文首