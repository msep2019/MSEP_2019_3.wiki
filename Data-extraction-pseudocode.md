This is the pseudocode based on the log file structure. The algorithm is travelling to each line to extract the information.

```
while EOF
    if line contains "ContentMessage: Message"
        get operation.name;
        get operation.previousOperation;

        nextline;
        if line contains "-- Vulnerabilities --"
            nextline;
            while line start with "Vulnerability"
	            get operation.previousOperation.vulnerability;

	            next line;
	        endwhile;
        endif;
    endif;

    if line contains "Security Breached on"
    	get operation.vulnerability;
    	get operation.vulnerability.preCondition;
    	get operation.previousOperation.vulnerability.postCondition;
    endif;
        
    next line;
endwhile;
```