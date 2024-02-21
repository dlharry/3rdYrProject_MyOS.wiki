https://developer.arm.com/documentation/den0024/a/  
`.global`  
the global label  
`.section`  
put the following code in a section namely...

`mrs Xt, <system register>`    
copies a system register into a general purpose register

`b 1b`  
backward reference to the nearest label named 1 

`and x1, x1, #3`  
isolate the lower bits(which usually indicate the core id)

`cbz Rt, label`  
compare and branch if zero, branch forward or back up to 1MB

`wfe`  
wait for event