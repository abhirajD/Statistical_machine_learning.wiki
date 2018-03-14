In command prompt of Matlab execute:

1. On Command Prompt:
>     profile on -history
2. Execute demo* command to execute the code ( as suggested by quiz instructions )
3. Execute below code in command prompt to get function call hierarchy

>     p = profile('info')
>     numEvents = size(p.FunctionHistory,2);
>
>     for n = 1:numEvents
>
>       name = p.FunctionTable(p.FunctionHistory(2,n)).FunctionName;
>     
>       if p.FunctionHistory(1,n) == 0
>         disp(['Entered ' name]);
>       else
>         disp(['Exited ' name]);
>      end
>     end

I got these details from below link:
https://www.mathworks.com/help/matlab/ref/profile.html

#### UPDATE:
- Here are [profile_logs](https://github.com/abhirajD/Statistical_machine_learning/blob/master/Research/profile_log.txt).
- Here are filtered [profile_logs](https://github.com/abhirajD/Statistical_machine_learning/blob/master/Research/filtered_profile_logs.txt). I just convolved the functions in [function tree](https://github.com/abhirajD/Statistical_machine_learning/blob/master/Research/function_tree.txt) and [profile_logs](https://github.com/abhirajD/Statistical_machine_learning/blob/master/Research/profile_log.txt). This version of logs has surface level information of how functions are called. We don't yet have any information on what args are passed and returned. 

