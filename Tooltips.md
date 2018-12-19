# Tooltips

When you hold your cursor over the input or output of a node in Dynamo or Grasshopper, a tooltip is displayed by default, providing a brief description of the tool. To ensure all code is transparent and well documented, please add tooltips to each node. To do this: 

1. Make sure that the following libraries are loaded:   
`using BH.oM.Reflection.Attributes;`   
`using System.ComponentModel;`   

2. For each function/node, add a **Description**, **Input** and **Output** with a brief description for each one:    
`[Description("gets Building from TasTBD Building")]`    
`[Input("TBD.Building", "tbd.Building")]`    
`[Output("BHoM Building")]`   

Here is an example:
![Image](https://raw.githubusercontent.com/BHoM/documentation/master/wiki/images/Tas_Toolkit/Node_Description.png?token=AY52hql2fhBRhvN7h3yGqeJYd-1TN-d0ks5cICOXwA%3D%3D)
