```
new operationList;
while EOF
    if line contains "-- Vulnerabilities --"
        while line start with "Vulnerability"
            get operation name form line;
            
            if operation is in operationList
                get objOperation in operationList;
            else
                new objOperation and add to operationList;
            endif;

            get postCondition form line;
            add postCondition to objOperation.postConditionsList;            

            next line;
        endwhile;

        if line contains with "-- Vulnerabilities --"
            continue while;
        else
            if line starts with "INFO  src.sec.Vulnerability"
                while line !contains "SECURITY ISSUE"
                    if line contains "Security Breached on"
                        get affected operation name

                        if affected operation is in operationList
                            get objAffectedOperation in operationList;
                        else
                            new objAffectedOperation and add to operationList;
                        endif;

                        get preCondition from the line
                        add preCondition to objAffectedOperation.preConditionsList;
                    endif;
                endwhile;
            endif;
        endif;
        
    endif;
    next line;
endwhile;
```