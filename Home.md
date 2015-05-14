Welcome to the PyNit wiki!

Python for Nitrogen!!
=====================

This Script is easy to use - it allows to manage wallpapers from ObMenu. So..

_what to do for preparation?_
---------------------
1. download PyNit
2. download [PIL - the Python Imaging Library](https://github.com/python-pillow/Pillow) (just for transition mode)
3. download [natsorted](https://pypi.python.org/pypi/natsort) ...but that is optional
4. change the paths in the main function of the script (paths for your wallpaper storage, nitrogen cfgs and your menu.xml
5. change the keyword in the main function and please have a **look in line 63 and read through the commented sections thoroughly**!!
6. _from here it is ready to run_ from terminal
7. just to be sure: PLS BACKUP YOUR CFGs AND MENU.XML
8. bind it in ObMenu?
	- you can implement all PyNit functions in ObMenu
	- be careful how you build that and respect the keyword!! 	again **read comments from line 63**
	- you can start/stop any PyNit action from ObMenu
9. Example
![image](https://raw.githubusercontent.com/frodo4fingers/PyNit/master/PyNit_closeup.png)

_what is possible?_
---------------------
+ w/o any option it will check for wallpapers on the wallpaper path and list them ready to use in your ObMenu
    ```python
PyNit.py
```

+ to alter your nitrogen configs and eventually change the wallpaper this is what is behind every wallpaper entry in ObMenu
    ```python
Pynit.py -a [picture]
```

+ to clear every wallpaper entry from your ObMenu. Make sure to use this option if you're about to delete or rename wallpapers!
    ```python
PyNit.py -C
```

+ to backup all nitrogen configs and menu.xml with a time stamp
    ```python
PyNit.py -B
```

+ to randomly change your wallpaper w/o much fuzzing around. set the intervall between with seconds and run second time to stop it
    ```python
PyNit.py -r -s [X]
```

+ slightly more fancy and costly is a Transistion between two wallpapers. to give PyNit the number of steps use t but note that the more steps you choose the longer it takes and the cpu usage will rise. s is again the time between two wallpapers. you need to specify z in script (easier) for your screen resolution if not all of your wallpapers are the same size. run second time to stop it and note if you stop the script right in the transition the two overlaying pictures will stay :)
    ```python
PyNit.py -T -t [X] -s [X] -z [(X,Y)]
```

what i fixed
----------------------
- writing to/ deleting from your xml-file is now bug free!!
- the backup function won't backup the backups
- alphanumerical sort the wallpapers for ObMenu
- four letter ending graphic files (tiff, jpeg)

what i want to do
----------------------
- spaces in filenames