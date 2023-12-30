# Compiling the Snake Game

To compile the Snake Game using PyInstaller, follow these steps. This guide assumes you are using a command-line interface.

## Step 1: Install PyInstaller
If you haven't installed PyInstaller, you can do so using the following command:

```
pip install pyinstaller
```

## Step 2: Navigate to the Project Directory
Open a command prompt or terminal and navigate to the directory containing your Snake Game project.

## Step 3: Run PyInstaller
Use the following command to run PyInstaller and compile your Snake Game:

```
pyinstaller --add-data "utils/*;utils/" --add-data "resources/*;resources/" --add-data "entities/*;entities/" --add-data "resources/images/*;resources/images/" --add-data "resources/data/*;resources/data/" --add-data "resources/sound/*;resources/sound/" main.py
```
This command includes the necessary data files and resources required for the game to run. Adjust the paths accordingly if your project structure differs.

## Step 4: Locate the Executable
After running PyInstaller, a dist directory will be created in your project folder. Inside this directory, you'll find the compiled executable file. You can distribute this executable to others without requiring Python or any dependencies.

## Notes:
- Ensure that your sound and image files are correctly placed in their respective folders within the resources directory.
- This command assumes that your project structure aligns with the specified directory paths. Adjust the paths if needed based on your project's structure.

With these steps, you should have a compiled executable of your Snake Game ready to run on compatible systems.

