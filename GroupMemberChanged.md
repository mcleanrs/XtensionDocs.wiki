[Added in 9.1](http://machomeautomation.com/doku.php/beta?s[]=groupmemberchanged)

> --groupMemberChanged

> -- G R O U P   M E M B E R   C H A N G E D
> -- This handler will be called whenever any unit in the groups value changes
> --
> on groupMemberChanged(theUnit, theValue)
> 	write log theUnit & " changed and the value is " & theValue
> 	if theValue > 0 then
> 		if (status of "Television Plug (power)") is true then
> 			tell xUnit "Flood" to longAlert()
> 			execute script "StopFloodAlert" in 2
> 			dim "Safety Zone (lock)" to 0
> 		end if
> 		
> 		dim "Safety Zone (lock)" to 2
> 	end if
> end groupMemberChanged


[Prowl tutorial](http://machomeautomation.com/doku.php/tutorials/prowl?s[]=groupmemberchanged)