# Welcome to the Wardeclarer wiki!

## Scripting
You need to follow these steps if you want to create your own script
### 1. Create your custom script class inherit from [`WDCScript`](https://github.com/cookgreen/Wardeclarer/blob/master/Wardeclarer/Script/WDCScript.cs)
For example, you have a project named `CustomScript`, you need to make this class inherit from `WDCScript` like this:  
```
class CustomScript : WDCScript
{
    ....
}
```
### 2. Implement the methods  
There are four methods you need to implement in your Custom Script class yourself:  
Method Name|Parameters|Description
----------------|--------------|---------------------
`BeforeRunScript`|  
`Init`|  
`MouseClicked`|  
`Update`|  
`SetRenderPanel`|  
### 3. Run  
Once you finish writing your codes, compile it into a dll and copy it into the Wardeclarer `Scripts` folder  
  
After that, double-click the wardeclarer.exe and your script will showup in the script selector if your script dll is correct  
  
## Contribution  
Post a pull request: https://github.com/cookgreen/Wardeclarer/pulls  
## See Also  
[Guide](Guide)