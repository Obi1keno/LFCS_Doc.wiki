# ####_VIM_####  
## ## vim modes \#\#  
* **`esc`** : command > each key is an editor command.  
* **`i`** : insert > enter text.
* **`":"`** : line > each key is an external command (including read and write file from disk).
* **`v`** : visual mode whil in esc : command mode. 
 
**`~/.vimrc`** : vim param file.  
## ## SHELL \#\#  
**`vi -r recover_file.txt** # open file in recovery mode after a system crash.  
## editor command :##
* **`%`** : moves from { [ ( to ) ] }.  
* **`0`** : begning of the line. (début)  
* **`$`** : end of the line. (fin)  
* **`*`** : find the next occurence of the word under the cursor.  
* **`$`** : find the previous occurence of the word under the cursor.  
* **`gg`** : begning of the file.  
* **`G`** : end of the file.  
* **`100G`** : go to line 100.  
* **`u`** : undo.  
* **`ctrl + r`** : redo.  
* **`dd`** : delete lines.  
* **`dd + p`** : cut and past.  

## ## Search \#\# 
* **`/test`** : search for test **(down)**.  
* **`?test`** : search for test **(up)**.  
* **`n`** : next search result.  
* **`N`** : previous search result.  

## ## visual mode \#\# 
* **`d`** : delete  
* **`d`** -> **`p`** : cut and past.  
* **`y`** -> **`p`** : copy and past.  

## ## external command. \#\#  
* **`:w file.txt`** : write to file.txt  
* **`:r file.txt`** : read from file.txt and insert into current cursor position.  
* **`:set ic`** : set ignore case for search (-> /test).  
* **`:set noic`** : set case sensitive search.  

## ## Others \#\# 
* **`o`** : create new line and go to insert mode.  
* **`O`** : create a new line above the current one.  
