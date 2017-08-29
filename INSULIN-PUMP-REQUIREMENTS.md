FUNCTIONAL AND NON-FUNCTIONAL REQUIREMENTS
 
FUNCTIONAL REQUIREMENTS
1.     Collects blood sugar levels from blood sugar sensor
2.     Send data from blood sugar sensor to micro-pump
3.     Calculate how much insulin is required to maintain safe blood sugar level
a.     Based on the rate of change of blood sugar levels
b.     How many units of insulin required?
4.     If the reading falls in the UNSAFE ZONE
a.     No insulin will be required.
b.     Alert the user they need sugar
5.     If the reading falls in the SAFE ZONE
a.     Insulin will be delivered under the following conditions:
                                               i. 	Sugar Levels are increasing
                                             ii. 	Rate of Increase of Sugar Levels are increasing
6.     If the reading falls in the UNDESIREABLE ZONE
a.     Insulin will be delivered
b.     Only exception:
                                               i. 	Sugar Levels are decreasing
                                             ii. 	Rate of Decrease of Sugar Levels are increasing
7.     The system should be able to inject insulin based off calculation
8.     Alert/Sound user if there are any anomalies, and display a diagnostic/warning message
a.     System Errors
b.     Insulin Pump running low
c.     Blood sugar falling into the UNSAFE ZONE
9.     System must show blood sugar levels on graph, and insulin dosage log
 
NON-FUNCTIONAL REQUIREMENTS
1.     Maintain blood sugar to stay in the SAFE ZONE; otherwise unhealthy blood sugar levels can lead to long-term consequences:
a.     High-blood Sugar
                                               i. 	Eye Damage
                                             ii. 	Kidney Damage
b.     Low-blood Sugar
                                               i. 	Coma
                                             ii. 	Brain-malfunction
                                            iii. 	Death
 

