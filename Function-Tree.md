# Function Tree

Got the following Function tree using a simple string matching script.

```sh
    |updatesoftwarepath.m
        -function updatesoftwarepath;
    SMLalgorithms/
        smlutilities/
            |savefile.m
                -function savefile(filename,thetext,mode)
            |recodedata.m
                -function [newspreadsheet,recodeddata,recodeddatalabels,datatransforms] = recodedata(datafilename,codingplan)
            |logisticsigmoid.m
                -function prob = logisticsigmoid(netinput)
            |readtextfile.m
                -function textdata = readtextfile(filename)
            |userinputdataset.m
                -function thedata = userinputdataset(menutitle,datafileprompt);
            |resizedisplay.m
                -function constants = resizedisplay(displaychoice,constants);
            |userinputconstants.m
                -function constants = userinputconstants(dialogboxname,constants,vartypes,varprompts);
            |copyrightinfo.m
                -function copyrightinfo();
            |mylog.m
                -function y = mylog(x)
            |softplusfunk.m
                -function y = softplusfunk(x)
            |splitdata.m
                -function [traindatasheet,testdatasheet] = splitdata(datafilename,percenttrain)
        sazwtoolbox/
            |sazwdisplayprogress.m
                -function fighandle = sazwdisplayprogress(fighandle, figuretitle, systemstate, constants, performancehistory)
            |sazwdefaultconstants.m
                -function constants = sazwdefaultconstants;
            |checkwolfe.m
                -function stepsizestatus = checkwolfe(xt,dt,stepsize,constants,thedata)
            |sazwdescent.m
                -function [xt,performancehistory] = sazwdescent(thedata,parameters,performancehistory,constants);
            |computesazwoutputstats.m
                -function sazout = computesazwoutputstats(xt,constants,thedata)
            |autosearchdirection.m
                -function [dt,innercycleid] = autosearchdirection(innercycleid,xt,dtlast,gt,gtlast,hesst,stepsizelast,constants);
            |updatesazwconstants.m
                -function constants = updatesazwconstants;
            |autostepsize.m
                -function [stepsize,Vbest,iteration] = autostepsize(xt,dt,constants,thedata);
            |displaysazwresults.m
                -function displaysazwresults(sazwout);
    LinearMachine/
        |gradobjfunction.m
            -function [gradientvector,gmx] = gradobjfunction(xvector,constants,thedata)
        |hessobjfunction.m
            -function hessmx = hessobjfunction(xvector,constants,thedata)
        |demolinear.m
            -function demolinear
        |objfunction.m
            -function [objfunctionval,predicterrormx,predictedresponses] = objfunction(xvector,constants,thedata)
```

Couple of things I've noted through this exercise:
* Filenames are indeed function names. The directory structure inherently doesn't give much information about the flow of the code.
* Some useful information we got through this exercise is the function, `return elements` and `input args`. We might need this information in the future but as is isn't very helpful now.
* Next step should be to discuss an approach which will help us extract information about the flow of the code.
* One idea is to run the code in `debug` mode and write down a list of all the functions we come accross and their order.

<Ritesh: Debug / trace output is the right way in my understanding as well. Similar way is Profiling code, where it just output all function call hierarchy and time taken by each. I know how to do these in Python, not sure about Matlab. Let me check.
I created a [page](https://github.com/abhirajD/Statistical_machine_learning/wiki/Profiling-Matlab) with instructions to profile matlab.
> 

### Code used to generate this tree

```py
# Paste this code in the MATLAB directory.
# In this case, the week7-software
import os

def get_functions(root,filename):
	with open(os.path.join(root,filename)) as f:
		function_lines = []

		for line in f.readlines():
			#print(line)
			if line.startswith('function'):

				function_lines.append(line.strip())

		return function_lines

def list_files(startpath):
    for root, dirs, files in os.walk(startpath):
        level = root.replace(startpath, '').count(os.sep)
        indent = ' ' * 4 * (level)
        print('{}||{}/'.format(indent, os.path.basename(root)))

        subindent = ' ' * 4 * (level + 1)
        funindent = ' ' * 4 * (level + 2)
        for f in files:
            if f.endswith('.m'):
            	print('{}|{}'.format(subindent, f))
            	for function in get_functions(root, f):
                	print('{}-{}'.format(funindent, function))
            
list_files('.')
```
EDIT: Python is so awesome :P