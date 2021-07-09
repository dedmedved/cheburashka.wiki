![Cheburashka Explained](https://www.google.com/imgres?imgurl=https%3A%2F%2Fupload.wikimedia.org%2Fwikipedia%2Fen%2Fthumb%2F1%2F1c%2FCheburashka_A.V._Alfeevskiy_%2528illustration%2529_1965.jpg%2F220px-Cheburashka_A.V._Alfeevskiy_%2528illustration%2529_1965.jpg&imgrefurl=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FCheburashka&tbnid=M9d8vDDZKYxXPM&vet=12ahUKEwivqY-V9dXxAhUPgRoKHWAdCn0QMygregUIARCVAw..i&docid=EjyEu-PzOORMkM&w=220&h=162&q=cheburashka&ved=2ahUKEwivqY-V9dXxAhUPgRoKHWAdCn0QMygregUIARCVAw)# Welcome to the cheburashka wiki!

### SSDT Static code analysis rules.

* DM0001 - AvoidUninitialisedVariables                  		
* DM0002 - AvoidUnusedVariables                         		
* DM0003 - AvoidWriteOnlyVariables                      		
* DM0004 - AvoidUnusedTableVariable                     		
* DM0005 - AvoidUnusedParameter                         		

***

* DM0011 - EnforcePrimaryKey                            		
* DM0012 - EnforceClusteredIndex                        		
* DM0013 - EnforceClusteredIndexIsPrimaryOrForeignKey    		
* DM0014 - EnforceForeignKeyIsIndexed                    		
* DM0016 - EnforceIndexKeyColumnSeparation               		
* DM0017 - CheckUniqueIndexHasNoNullColumns              		
* DM0018 - CheckUniqueConstraintHasNoNullColumns         		
* DM0019 - CheckUniqueKeysAreNotDuplicated               		
* DM0020 - CheckClusteredKeyColumnsNotIncludedInIndex    		
* DM0022 - EnforceNamedConstraint                        		

***

* DM0023 - AvoidBareReturn                              		
* DM0024 - AvoidDirectUseOfRowcount                     		
* DM0025 - AvoidGoto                                    		
* DM0026 - EnforceCaptureSPReturnStatus                 		
* DM0027 - EnforceReturn                                		
* DM0028 - EnforceTryCatch                              		

***

* DM0029 - AvoidOnePartNames                            		

***

* DM0030 - AvoidNullLiteral                                    
* DM0031 - DisallowAllCodeManipulationOfProjectDefinedObjects  
* DM0032 - DisallowUseOfSp_ReName                              
* DM0033 - EnforceForeignKey                                   
* DM0034 - EnforceForeignKeyIsUniquelyIndexed                  
* DM0035 - CheckMultipleForeignKeysBetweenTheSameTable         
* DM0036 - CheckMultipleForeignKeysFromOneTable                
* DM0037 - CheckOrphanedBeginEndBlocks                         
* DM0038 - CheckUnnecessaryBrackets                            
* DM0039 - EnforceVariableLengthDataSpecification              
* DM0040 - CheckDefaultsAreOnNotNullColumns                    
* DM0041 - AvoidErrorNumber                                    
* DM0042 - AvoidUnusedLabels                                   
* DM0043 - AvoidNonANSIJoins                                   

***

* DM0045 - CheckOpenTransactionCountCode                       

***

* DM0047 - EnforceTableAlias                                   
* DM0048 - PreferThrowToRaiserror                              
* DM0049 - PreferConstantInitialisation                        
* DM0050 - AvoidRaiseErrorOutsideTryCatch                      
* DM0051 - EnforceExplicitInsertColumnList                     

***

