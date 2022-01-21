# Background

To be able to use the ui elements nicely from within python (with code completion and all), the generated Qt .ui file has to be converted to a .py file. For this, we use the official [`pyqt5-tools`](https://pypi.org/project/pyqt5-tools/) library.

To convert the planvec.ui file to a planvec_ui.py file, use 
```
pyuic5 -x planvec.ui -o planvec_ui.py
```
Check the official guide / documentation for this [here](https://doc.bccnsoft.com/docs/PyQt5/designer.html).

# How to generate the actual code for planvec
1) Export the planvec.ui file from QtCreator
2) Copy the file to the REPO_ROOT/assets folder.
3) Run the command above to generate the planvec.py file.
4) Move planvec.py to REPO_ROOT/planvec/gui/ui_generated.
5) Adjust the failing import statement 'import res_rc' to 'from . import res_rc' 