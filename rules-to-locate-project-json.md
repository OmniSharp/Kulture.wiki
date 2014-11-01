The ```project.json``` file is key when calling the ```kpm``` and ```k``` commands. This file is used for the following things.

1. Showing the commands available after invoking ```Run K Commands```
1. The working directory when executing a K command

Knowing how Kulture locates the ```project.json``` file for these is important to ensure you get the right behavior. Kulture will look for project.json in the following order.

1. If a project is opened in Sublime Text look in the folder where the ```.sublime-project``` is stored
1. Look in the directory of the file that is currently being edited
1. Look in the parent directory of the previously checked directory until reaching the root, then error