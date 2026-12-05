## Artem Dzhavadyan

### From Session 5

#### 1. Git: Not a git repository
- What happened: After `cd ..`, `git status` reported that the current folder was not a Git repository.
- My guess: I was outside the `bughunt` folder.
- How I checked: Run `pwd` and `ls -a` to check the current folder.
- The fix: Run `cd bughunt` and then `git status`.
- Did it work? Expected result: Git displays the repository status.

#### 2. Terminal: Incorrect filename
- What happened: `cat tolmaa.txt` could not find the file.
- My guess: There was a typo in the filename.
- How I checked: Run `ls` to check the actual filename.
- The fix: Run `cat tolma.txt`.
- Did it work? Expected result: The tolma recipe is displayed.

#### 3. Git: File not staged
- What happened: After creating `lavash.txt`, `git commit -m "Add lavash"` did not include the new file.
- My guess: The file was not staged.
- How I checked: Run `git status` to see whether the file is untracked.
- The fix: Run `git add lavash.txt`, then `git commit -m "Add lavash"`.
- Did it work? Expected result: `git log --oneline` shows the new commit.

#### 4. Git: Incorrect branch name
- What happened: `git switch desert` failed because the branch did not exist.
- My guess: The branch name was misspelled, or the correct branch had not been created.
- How I checked: Run `git branch` to list local branches.
- The fix: Run `git switch -c dessert` if the branch does not exist; otherwise run `git switch dessert`.
- Did it work? Expected result: `git branch --show-current` prints `dessert`.

#### 5. Python: NameError
- What happened: Line 3 used `totl`, which was not defined.
- My guess: The variable name was misspelled.
- How I checked: Compare the variable defined on line 2 with the one used on line 3.
- The fix: Change the line to `print("Average:", total / len(grades))`.
- Did it work? Expected result: `Average: 15.0`.

#### 6. Python: Incorrect data type
- What happened: The program printed `Total: 500500500` instead of `Total: 1500`.
- My guess: The price was a string, not an integer.
- How I checked: Use `type(price)` to check the variable's type.
- The fix: Change `price = "500"` to `price = 500`.
- Did it work? Expected result: `Total: 1500`.

#### 7. Python: FileNotFoundError
- What happened: Line 1 tried to open `recipe.txt`, but the file was not found.
- My guess: The filename was incorrect.
- How I checked: Run `ls` to compare the filename with the files in the folder.
- The fix: Change the line to `with open("recipes.txt") as f:`.
- Did it work? Expected result: The contents of `recipes.txt` are printed.

#### 8. Python: IndexError
- What happened: `print(days[3])` caused an IndexError on line 2.
- My guess: Index 3 was outside the list because Python starts counting at 0.
- How I checked: Check `len(days)` and the valid indexes (0, 1, 2).
- The fix: Use `print(days[2])` to display the last day.
- Did it work? Expected result: `Wed`.

### From my own work

#### Python dependency installation failed
- When and where: While working on my ISP Diagnostic Center project on Windows.
- What happened: Installing dependencies failed because pip could not build a wheel for `pydantic-core` under Python 3.14.7.
- My guess: The dependency version might not support my Python version, or the required build tools might be missing.
- How I checked: The installation error identified `pydantic-core` as the package that failed to build.
- The fix: Proposed solution: create a new virtual environment using Python 3.12 and install the project dependencies again, checking their compatibility first.
- Did it work? Not yet confirmed. I need to verify the installation and run the application.

### Treasure Map

1. **What does the program do?** It reads a recipe and scales the ingredient quantities for a different number of people, then saves the result to a file.
2. **Which file does it read?** `tolma.txt`.
3. **Which file does it create?** `tolma_for_6.txt`.
4. **The original recipe is for how many people?** Four people.
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` and rename the output file to `tolma_for_10.txt`. The scaling factor becomes 2.5.
6. **What happens if tolma.txt is missing?** Python raises a `FileNotFoundError` in `read_recipe`, and the program stops before writing the output file.