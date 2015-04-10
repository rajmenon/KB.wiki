use i' or i" with a movement command to select or delete words within signle quotes or double quotes.
e.g. yi' or di"
```
:set clipboard unnamed , to copy to windows clipboard
```
\+ reg and last yank.   
``` e.g.   
:200               _go to line 200_  
:y3f=              _yank all from current cursor position to third occurance of = in the line_  
:400               _go to line 400 _ 
P                 _ paste above (line 399)_  
j                  _go to next line (line 400) _ 
:yy                _select entire line _ 
:dd                _delete the line _ 
:201               _go to line 201_  
:+p                _paste line (line 400 pasted)_    
```
```
`. previous edit location
```
##Move command## (via [vim wiki](http://vim.wikia.com/wiki/Moving_lines_up_or_down))
You can move a line, or a block of lines, with the :m command. Examples:
```
:m 12	move current line to after line 12
:m 0	move current line to before first line
:m $	move current line to after last line
:m 'a	move current line to after line with mark a (see using marks)
:m 'a-1	move current line to before line with mark a
:m '}-1	move current line to the end of the current paragraph
For clarity, a space is shown after the :m commands above, but that space is not required.

To move a block of lines, use the same command but visually select the lines before entering the move command. You can also use arbitrary ranges with the move command. Examples:

:5,7m 21	move lines 5, 6 and 7 to after line 21
:5,7m 0	move lines 5, 6 and 7 to before first line
:5,7m $	move lines 5, 6 and 7 to after last line
:.,.+4m 21	move 5 lines starting at current line to after line 21
:,+4m14	same (. for current line is assumed)
```

**My vsvimrc** (in %userprofile%)

```
set tabstop=2 " tab size = 2
set shiftwidth=2 " soft space = 2
set smarttab
set expandtab " expand tabs
set history=50 " keep track of last commands
set smartcase

set clipboard+=unnamed  " Yanks go on clipboard instead.
set incsearch " incremental searching on
set hlsearch " highlight all matches
set smartcase
set number ruler " show line numbers
set backspace=indent,eol,start
```