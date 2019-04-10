The first condition 'WeakAuthentication' is true by default.

Line content `ContentMessage: Message` provides message exchange between 2 agents to launch the next operation.

```
00:56:02.825 [BMS] INFO  src.generated.behaviours.automaticControlHVAC - Extends: [class jade.core.behaviours.CyclicBehaviour, class jade.core.behaviours.SimpleBehaviour, class jade.core.behaviours.Behaviour, class java.lang.Object] -- Implements: [interface jade.util.leap.Serializable, interface java.io.Serializable] -- ContentMessage: Message -- manageEnergyMessage
```
Receiver Operation: `automaticControlHVAC`  
Sender Operation: `manageEnergy` extracted from `manageEnergyMessage`  
Exchange message: `manageEnergyMessage`  

**Message content** 

    -- Vulnerabilities --
    Vulnerability manageEnergy-Vul-WeakAuthentication (isTrigged: true)
    
 
  * Start with `-- Vulnerabilities --`

  * Next lines start with `Vulnerability` provides the Operation name and Vulnerability type 
 
    ```
    Vulnerability manageEnergy-Vul-WeakAuthentication (isTrigged: true)
    ```

     **Agent behaviour/operation:** `manageEnergy`  
     **Vulnerability type:** `WeakAuthentication`  

***

Next sections will describe the vulnerability and its relationship with other behaviours/operations.
  These sections 
  * start with `INFO  src.sec.Vulnerability` 
  * end with `SECURITY ISSUE`   

  ```log
    00:56:02.825 [BMS] INFO  src.sec.Vulnerability - 
    ------------
    automaticControlHVAC : Security Breached on automaticControlHVAC-Vul-DirectoryTraversal -- the pre-condition 'automaticControlHVAC-Post-AccessPasswordInformation' has been triggered. The following post conditions which resulted in this breach are:
	manageEnergy-Post-AccessPasswordInformation

    00:56:02.826 [BMS] INFO  src.generated.behaviours.automaticControlHVAC - Security breached due to the 'manageEnergy-Vul-WeakAuthentication' postConditions.
    00:56:02.826 [BMS] INFO  src.generated.behaviours.automaticControlHVAC - Extends: [class 
    jade.core.behaviours.CyclicBehaviour, class jade.core.behaviours.SimpleBehaviour, class 
    jade.core.behaviours.Behaviour, class java.lang.Object] -- Implements: [interface jade.util.leap.Serializable, interface java.io.Serializable] -- 
    ^^^^^^^^^^^^
    SECURITY ISSUE
  ```
  * **Name of agents:** `BMS`

  The line contains `Security Breached on` is important. Because it provides  
  * **Trigger Vulnerability**: `DirectoryTraversal`
  * **Pre-condition**: `AccessPasswordInformation`
  * **Post-condition of previous operation**: `AccessPasswordInformation` of `automaticControlHVAC`

NOTE:  
Need to identify the agent of sender behaviour.  
Implements: [interface jade.util.leap.Serializable, interface java.io.Serializable] -- Receive Message from: ( agent-identifier :name SmartGrid@10.0.2.15:1099/JADE  :addresses (sequence http://dev-PC:51414/acc ))
00:56:02.825 [BMS] INFO  src.generated.behaviours.automaticControlHVAC - Extends: [class jade.core.behaviours.CyclicBehaviour, class jade.core.behaviours.SimpleBehaviour, class jade.core.behaviours.Behaviour, class java.lang.Object] --