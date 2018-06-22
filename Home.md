# Status of connection with Thymio for different devices

| Type   	| Brand   	| Model    	| Android 	| Kernel           	| Dongle 	| Cable 	|
|--------	|---------	|----------	|---------	|------------------	|--------	|-------	|
| Tablet 	| Samsung 	| SM-T530  	| 5.0.2   	| 3.4.0-10239154   	| YES    	| NO   [3] 	|
| Phone  	| Samsung 	| SM-A510F 	| 7.0     	| 3.10.61-12236002 	| YES    	| YES   	|
| Tablet       	| Samsung       | SM-T713     	| 7.0        	| 3.10.84-12212928      | YES       	| ?     	|
| Tablet       	| Samsung      	| GT-5110      	| 4.2.2        	| 3.0.31-2507339        | YES       	| NO   [2] 	|
| Tablet       	| Samsung    	| SM-T800      	| 6.0.1        	| 3.4.39-8965996       	| NO       	| NO 
| Tablet       	| Samsung    	| SM-T800      	| 6.0.1        	| 3.4.39-8965996       	| NO       	| YES  [4]  
| Tablet       	| Samsung    	| SM-T580      	| 7.0        	| 3.18.14-12479655   	| NO     [1]   	| YES      
| Tablet        | Samsung       | SM-T580       | 6.0.1         | 3.18.14-87610555      | NO     [1]    | YES           |
| Tablet       	| Samsung    	| SM-T560      	| 4.4.4     	| 3.10.17-1157403   	| YES      	| YES      	|
| Tablet       	| Lenovo  	| TB-X103F     	| 6.0.1    	| 3.10.49  	        | YES      	| YES      	|
| Phone  	| Samsung S7	| SM-G935F	| 7.0     	| 3.18.14-12365438 	| NO     [1]	| YES   	|
| Phone  	| HTC  	 	| HTC One_M8  	| 6.0  	 	| 3.4.0-perf-g708019f  	| NO [1]  	| YES  	 	|
| Phone  	| LG  	 	| Nexus 5  	| 6.0.1	 	| 3.4.0-gcf10b7e  	| NO [5]  	| NO [5] 	|
| Phone  	| Samsung A5 2017| SM-A520F (USB-C)| 7.0     	| 3.18.14-1237612 	| NO     [1]	| YES   	|

[1] with this device the dongle is recognized, the robot began to transfert the description, but than it seems that the dongle reset

[2] the tablet see Thymio as an High Power USB and cut the power that make the robot unconnected

[3] No special warning but it is like [2]

[4] Kernel & Android-Version seems to be the same as the one above. But here, the Cable-Option works (Dongle doesn't)

[5] Popups a message to get access to USB device every second, approving change todefault setting does not help. Finally it stops responding.