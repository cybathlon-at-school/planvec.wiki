Note: This works for a **pyenv** / **pipenv** setup as we use it.  

1) **Pre-requisites**  
- Install the pyenv python version used by the pipenv virtual environment using --enable-shared ([look here](https://github.com/pyenv/pyenv/wiki#how-to-build-cpython-with---enable-shared))
  ```
  env PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 3.8.6
  ```
- Make sure to use `sys._MEIPASS`-based resource loading when using One File option in auto-to-py-exe ([look here](https://nitratine.net/blog/post/issues-when-using-auto-py-to-exe/))

2) **Convert script & code-base to executable** 
- Run the auto-py-to-exe in the activated environment
  ```
  auto-py-to-exe
  ```
  with settings
  ```
  Script Location: main.py
  One File
  Additional Files -> Add Folder -> Double click assets folder
  ```
  Note that the assets folder needs to contain 'planvec-theme.xml' and 'custom.css'. It can also hold a planvec.ui file, however this one is 
converted to a .py file before anyway, so this is only for backup and not used by the application.

  The final command running auto-py-to-exe should be something along
  ```
  pyinstaller --noconfirm --onefile --windowed --add-data "/home/juniors/code/planvec/assets:assets/"  "/home/juniors/code/planvec/main.py"
  ```

3) **Run the application**
  From the repository root, simply run on linux
   ```
   ./output/main
   ```
