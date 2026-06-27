
# Basic Business
A dekstop tkinter app for sales management

executabe downloadable [here](https://freddocastoro.itch.io/cassapaniniexe)

This is the python source code of basic business software.
You can do whathever You want with that, modify and changing everything.
To run the app from Python, run the script main.py, while keeping all the others files .py in the same folder

## how to setup the python environment (modern way)

I suggest You to do the following steps:

1. install uv, if You not have it:
   ```cmd
   pip install uv
   ```
2. install python 3.8.5:
   ```cmd
   uv python install 3.8.5
   ```
3. create virtual environment:
   ```cmd
   uv venv --python 3.8.5
   ```
4. initialize virtual environment (create .toml file)
   ```cmd
   uv init --python 3.8.5
   ```
5. install the required packages:
   ```cmd
   uv add -r requirements.txt
   ```

## how to run the app

6. activate the environment. On windows:
   ```cmd
   .venv\Scripts\activate.bat
   ```
7. execute main.py
   ```cmd
   main.py
   ```


## how to set up the python environment (old)

In the past I used to do the following steps (but there are many other ways) from your cmd prompt terminal:
1 - using pyenv set the python version to 3.8.5:  pyenv local 3.8.5
2 - check if the version is the correct one:      python --version
3 - create the virtual environment:               python -m venv myprojectname
4 - activate the venv:                            myprojectname\Scripts\activate

If you're using windows and powershell in vscode (but for me is easier to use cmd prompt), step 4 should be like:
PS C:\Users\path> Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
PS C:\Users\path> myprojectname/Scripts/activate.ps1

5 - now you're in the correct environment, You can install the dependencies: 
pip install -r requirements.txt


## how to export an exe application

Once you have changed the code, to export an .exe file You need to 
1 - install the pyinstaller package
2 - open the cmd prompt, and set the current directory of this folder in your system with cd
3 - in the prompt give the command: 

3.a- If You don't want to set an icon:
pyinstaller main.py --onefile --windowed

3.b- If you want an icon for the executable (you need an image .ico in the same folder):
pyinstaller --onefile --windowed --icon=cuteburger.ico main.py

Then, if everything goes well, after some minutes (can be many) You should find the exe 
in the dist folder (a folder that will be generated automatically) 
:)

## small tip

Just for your knowledge, if you want to see all the packages and their versions 
you have used in your project, just type inside you terminal: pip freeze
