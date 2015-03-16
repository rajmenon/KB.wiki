use i' or i" with a movement command to select or delete words within signle quotes or double quotes.
e.g. yi' or di"

:set clipboard unnamed , to copy to windows clipboard
\+ reg and last yank.   
> e.g.   
> :200               _go to line 200_  
> :y3f=              _yank all from current cursor position to third occurance of = in the line_  
> :400               _go to line 400 _ 
> P                 _ paste above (line 399)_  
> j                  _go to next line (line 400) _ 
> :yy                _select entire line _ 
> :dd                _delete the line _ 
> :201               _go to line 201_  
> :+p                _paste line (line 400 pasted)_    



`. previous edit location