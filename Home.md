
### What is it ?
Cheburashka is a partial re-implemention for SSDT of a set of static analysis rules I wrote for the previous version of Microsofts data project technologies.

### What's it's based on ?
Code I wrote 10 years, ported to SSDT by way of the official MS Sample project, and with tips and techniques lifted from Ed Elliott's Agile SQl pages.

### Who owns the copyright ?
Anything orginal to me, is mine, anything from the MS sample project is MS's, copyright notices not-withstanding.

### Who can use this code ?
Any-one.

### What are your qualifications for writing this code ?
None.  None at all.

### Should I use Cheburashka rather than SQL Prompt ?
Probably not, but at least it's free.


### SSDT Static code analysis rules.

* [DM0001](https://github.com/dedmed
ved/cheburashka/wiki/DM0001) - AvoidUninitialisedVariables      
* [DM0002](https://github.com/dedmedved/cheburashka/wiki/DM0002) - AvoidUnusedVariables                         		
* [DM0003](https://github.com/dedmedved/cheburashka/wiki/DM0003)- AvoidWriteOnlyVariables                      		
* [DM0004](https://github.com/dedmedved/cheburashka/wiki/DM0004)- AvoidUnusedTableVariable                     		
* [DM0005](https://github.com/dedmedved/cheburashka/wiki/DM0005)- AvoidUnusedParameter                         		

***

* [DM0011](https://github.com/dedmedved/cheburashka/wiki/DM0011)- EnforcePrimaryKey                            		
* [DM0012](https://github.com/dedmedved/cheburashka/wiki/DM0012)- EnforceClusteredIndex                        		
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

