# Creating constraint blocks - Part 1

Fig1. The final PAR diagram we are going to do with this tutorial 

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/par1.png)

This microlearning consists of creating SysML constraint blocks with SysML 1.6 on Papyrus. You can find a number of SysML parametric diagram (PAR) tutorial videos on [[https://www.youtube.com/results?search_query=SysML+Parametric]] but PAR tutorials with the latest version of the Papyrus and SysML profile may not be updated. You can find more complete content on this site by the time you follow the videos on Youtube.


We start with some of the reference figures that are a good starting point for PAR modeling practice. It demonstrates the application of units and quantity kinds. Our practice workflow will begin with a few blocks of a Vehicle System and the analysis of Vehicle Dynamics, where we can find more details in the SysML specification. A good set of references attached. 

Fig2. The model reference that will be modeled with this tutorial  [1][2][3]

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/ref1.png)

PAR makes it possible for the modeler to model mathematical relationships among the blocks being designed, such as performance requirements. This become a common quantity analysis with SysML, where you can specify the language used to specify your mathematical constraints (as expressed with uml:Constraint, uml:OpaqueExpression) and reuse it with your statistical computing .

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/blocks.png)

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/valueTypes.png)


# Help  

If you are a Papyrus novice and don't have Papyrus software on your computer. The simplest way to get a copy of Eclipse with Papyrus, is to download the latest Released RCP from https://www.eclipse.org/papyrus/download.html. Note that you will need a Java Runtime 

In order to install SysML 1.6 (v1.0.0) profile that is not included with a clean installation of Papyrus, follow this step

- Menu Help -> Install New Software 
- Paste this URL https://download.eclipse.org/modeling/mdt/papyrus/components/sysml16/2019-06/1.0.0_papyrus-sysml16-master_19/ into the textbox and click Add button 


# Microlearning Tasks

## Creating a new constraint block

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/createANewConstraintBlock.gif)

## Creating a new value type, unit and quantity kind

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/createANewValueTypes_Unit_QuantityKind.gif)

# Recap 

Good job! You've created the model elements from the context menu. The main elements in defining engineering constraints are constraint block, constraint spec, parameter, value type, unit and quantity type; in the next step, you will complete the value types for your parameters. PAR offers a semi-formal representation that is capable of statistical computing and expressiveness for your mathematical analysis. The parameters you have modeled will need to be associated with a block property.
 

| Type             | Instance name  |
| ---------------- | -------------- |
| ConstraintBlock  | Law of motion  |
| Constraint       | f = m * a      |
| Parameter        | f              |
| Parameter        | m              |
| Parameter        | a              |
| ValueType        | N              |
| Unit             | Newton         |
| QuantityKind     | Force          |


![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/taskdone1.png)

# Exercise 

The model user will need to know the detail of the parameter `a` (Acceleration) and `m` (Mass). So you will have to complete the value type for the rest parameters. 

The models that need to be created.  Try! 

| Type             | Instance name          |
| ---------------- | ---------------------- |
| ValueType        | Kg                     |
| Unit             | Kilogram               |
| QuantityKind     | Mass                   |
| ValueType        | m/sec^2                |
| Unit             | MeterPerSecondSquared  |
| QuantityKind     | Acceleration           |

**The new models resulting from the exercise**

![](https://github.com/SysMLUsersInThailand/Microlearning/blob/master/Images/cb1/taskdone1_exercise_check.png)

# Next 

[[Creating constraint blocks part 2]]


# References

Pictures used in this tutorial may have been created by a party that participated in the creation of the SysML specification. Drop the list of my references here.

- [1] Hamilton, M. and W. Hackler. “A Formal Universal Systems Semantics for SysML.” (2007), https://www.semanticscholar.org/paper/A-Formal-Universal-Systems-Semantics-for-SysML-Hamilton-Hackler/8a4651fa21553f3e9978f506288f91724cf90ce0
- [2] Stumbling Block #3: Why do I need both bdds and ibds?, RICK STEINER'S BLOGA QUEST FOR SYSTEMS ENGINEERING EXCELLENCE http://blog.ricksteiner.net/?p=57
- [3] System Analysis using SysML Parametrics: Model-Based Systems Engineering Center 2008-2011 Copyright © Georgia Tech. All Rights Reserved. MBSE 1 SysML Parametrics: Current Tools and Best Practices, Chris Paredis, https://openmodelica.org/images/docs/modprod2011-tutorial/modprod2011-tutorial4-Chris-Paredis-SysML-Parametrics.pdf
