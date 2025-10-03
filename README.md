## ANSI Escape Sequence
__Text|Foreground__: ESC[38;5;{index}m  
__Fill|Background__: ESC[48;5;{index}m  

## Lua
```lua
function textColor(index)
	return '\27[38;5;' .. index .. 'm'
end

function fillColor(index)
	return '\27[48;5;' .. index .. 'm'
end

io.write(fillColor(4) .. textColor(12) .. 'bright blue text on blue background')
```

## 256 Color Index Chart
Windows Console  
<img width="234" height="832" alt="image" src="https://github.com/user-attachments/assets/582e21b2-b650-4f4b-b122-f280a1dcda96" />
