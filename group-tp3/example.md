# Debugging Log

## Avet Mnatsakanyan

### 1. Git: `git status` says "not a git repository"

- **What happened:** I expected `git status` to show the changes in my repository, but Git displayed: `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I was in the parent folder instead of inside the `bughunt` repository. The command `cd ..` had moved me one folder up.
- **How I checked:** I ran `pwd` to see my current location and `ls -a` to inspect the folders. I also used `git rev-parse --show-toplevel`; outside the repository, Git could not find a repository root.
- **The fix, and did it work?** I ran `cd bughunt` to return to the repository and then `git status` again. It worked and displayed the repository status.

### 2. Terminal: `cat tolmaa.txt` cannot find the file

- **What happened:** I wanted to display the Tolma recipe, but the terminal reported that `tolmaa.txt` did not exist.
- **My guess:** I had typed the filename incorrectly. The file was named `tolma.txt`, with one fewer `a`.
- **How I checked:** I ran `ls` to list the files in the folder and checked the exact filename.
- **The fix, and did it work?** I ran `cat tolma.txt`. The recipe was displayed correctly.

### 3. Git: Git cannot commit `lavash.txt`

- **What happened:** I created `lavash.txt` and tried to commit it, but Git did not include the new file in the commit because it had not been staged.
- **My guess:** I had forgotten to add the file to the staging area.
- **How I checked:** I ran `git status`. It showed `lavash.txt` as an untracked file.
- **The fix, and did it work?** I ran `git add lavash.txt`, then `git status` to confirm that it was staged, and finally `git commit -m "Add lavash"`. The commit was created successfully.

### 4. Git: `git switch desert` cannot find the branch

- **What happened:** I tried to switch to a branch named `desert`, but Git could not find that branch.
- **My guess:** The branch name in the command was misspelled. The required name was `dessert`.
- **How I checked:** I ran `git branch` to list the existing local branches and checked the spelling of the required branch name.
- **The fix, and did it work?** If the branch already exists, I can run `git switch dessert`. If it does not exist, I can create it and switch to it with `git switch -c dessert`. Git then switches to the correct branch.

### 5. Python: `NameError: name 'totl' is not defined`

- **What happened:** The program tried to calculate the average grade, but Python displayed a `NameError`.
- **My guess:** The variable name was typed incorrectly in the `print` statement.
- **How I checked:** I read the traceback from the bottom. It identified line 3 and the undefined name `totl`. I compared it with the variable defined on line 2: `total`.
- **The fix, and did it work?** I changed `totl` to `total`:
  ```python
  print("Average:", total / len(grades))
  ```
  The program can now calculate and print the average.

### 6. Python: The program prints `500500500` instead of `1500`

- **What happened:** The program printed `500500500`, although I expected the total to be `1500`.
- **My guess:** The value of `price` was stored as a string, so multiplying it by 3 repeated the text instead of performing numerical multiplication.
- **How I checked:** I checked the assignment `price = "500"` and used `type(price)` to confirm that the value was a string.
- **The fix, and did it work?** I converted the price to an integer before multiplying:
  ```python
  price = "500"
  total = int(price) * 3
  print("Total:", total)
  ```
  The program now prints `Total: 1500`.

### 7. Python: `FileNotFoundError` when opening `recipe.txt`

- **What happened:** Python displayed a `FileNotFoundError` when the program tried to open `recipe.txt`.
- **My guess:** The filename in the code did not match the actual filename in the folder.
- **How I checked:** I checked the folder contents. The files were named `recipes.txt` and `read.py`, not `recipe.txt`.
- **The fix, and did it work?** I changed the filename in the code to `recipes.txt`:
  ```python
  with open("recipes.txt") as f:
      print(f.read())
  ```
  The program can now open and read the file, provided it is run from the folder containing it.

### 8. Python: `IndexError: list index out of range`

- **What happened:** The program displayed an `IndexError` when it tried to print `days[3]`.
- **My guess:** The list has only three elements, and Python starts counting indexes from 0.
- **How I checked:** I counted the valid indexes: `days[0]`, `days[1]`, and `days[2]`. There is no element at index 3.
- **The fix, and did it work?** I changed `days[3]` to `days[2]`. The program now prints `Wed`.

### 9. A real problem from my project work: Checking a change against the previous version

- **What happened:** I needed to check whether a file had changed and understand what was different from its previous version.
- **My guess:** The Git history and difference commands would show which lines had been added, removed, or modified.
- **How I checked:** I used these Git commands:
  ```bash
  git status
  git log --oneline
  git diff
  git diff HEAD~1 -- path/to/the-file
  ```
  `git status` showed the working-tree changes. `git log --oneline` listed recent commits. `git diff` showed unstaged changes, and `git diff HEAD~1 -- path/to/the-file` compared the file in the current commit with its version in the previous commit. I could also open the file's **History** on GitHub and use the commit comparison to inspect the changes online.
- **The fix, and did it work?** I used the diff output and GitHub's commit history to identify the exact changes, then checked the relevant lines in the current file. This made the comparison more precise than simply opening the file and looking at it.

---

## Treasure Map: Answers

### 1. What does the program do?

The program reads a recipe, calculates new ingredient quantities for a different number of people, and saves the scaled recipe in a new output file.

### 2. Which file does it read?

It reads `tolma.txt`, as specified by `RECIPE_FILE`.

### 3. Which file does it create?

It creates `tolma_for_6.txt`, as specified by `OUTPUT_FILE`.

### 4. The original recipe is for how many people?

The original recipe is for **4 people**. This is stated in the comment beside the call to `read_recipe`.

### 5. What would you change to cook for 10 people?

I would change:
```python
PEOPLE = 6
```
to:
```python
PEOPLE = 10
```
The program would then use the scaling factor `10 / 4 = 2.5` and save the result in the output file. To make the filename match the new number of people, I would also change `OUTPUT_FILE` to `"tolma_for_10.txt"`.

### 6. What happens if `tolma.txt` is missing?

Python raises a `FileNotFoundError` when `read_recipe` tries to open `tolma.txt`. The program stops unless the missing file is provided or the code handles the error.
