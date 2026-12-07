## Gayane Mkrtchyan

### 1. Git Station 1: `cd ..` and `git status`
- What happened: I ran `cd ..` and then `git status`, expecting to see the repository status, but got `fatal: not a git repository (or any of the parent directories): .git`.
- My guess: I moved one folder up and left the git repository folder.
- How I checked: I ran `pwd` to see my current directory and noticed I was outside `bughunt`.
- Fix: I ran `cd bughunt` to go back inside the repository folder, and `git status` worked again.

### 2. Git Station 1: `cat tolmaa.txt`
- What happened: I wanted to display the tolma recipe using `cat tolmaa.txt`, but got `No such file or directory`.
- My guess: The filename was misspelled with an extra `a`.
- How I checked: I ran `ls` in the folder and saw the file is named `tolma.txt`.
- Fix: I ran `cat tolma.txt` with the correct spelling, and it printed the recipe.

### 3. Git Station 1: `git commit -m "Add lavash"` without staging
- What happened: After creating `lavash.txt`, I ran `git commit -m "Add lavash"`, expecting a new commit, but Git said `Untracked files: lavash.txt / nothing added to commit`.
- My guess: I forgot to stage the new file with `git add` before committing.
- How I checked: I ran `git status` and confirmed `lavash.txt` was listed under untracked files.
- Fix: I ran `git add lavash.txt` and then `git commit -m "Add lavash"`, which created the commit successfully.

### 4. Git Station 1: `git switch desert`
- What happened: I ran `git switch desert` to switch to the dessert branch, but got `fatal: invalid reference: desert`.
- My guess: The branch name is spelled `dessert` (with double `s`), and it might not exist yet.
- How I checked: I ran `git branch` to list existing branches and confirmed there was no `desert` branch.
- Fix: I ran `git switch -c dessert` to create and switch to the properly spelled `dessert` branch.

### 5. Python Station 2 (A): `NameError: name 'totl' is not defined`
- What happened: Running the script to print the average grade crashed with `NameError: name 'totl' is not defined` on line 3.
- My guess: There is a typo in the variable name (`totl` instead of `total`).
- How I checked: I read line 2 where the variable was defined as `total = sum(grades)` and compared it with line 3.
- Fix: I changed `totl` to `total` on line 3, and the script printed the correct average.

### 6. Python Station 2 (B): `price = "500"` multiplied by `3`
- What happened: The program printed `Total: 500500500` instead of the expected `Total: 1500`.
- My guess: `price` is defined as a string (`"500"`), so multiplying by `3` repeats the string three times instead of doing math.
- How I checked: I checked line 1 and saw quotation marks around `"500"`.
- Fix: I changed line 1 to an integer `price = 500`, and the output became `Total: 1500`.

### 7. Python Station 2 (C): `FileNotFoundError` for `recipe.txt`
- What happened: Running the script gave `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'` on line 1.
- My guess: The file name in the code does not match the actual file in the directory.
- How I checked: I checked the folder contents and saw the file is actually named `recipes.txt` (plural).
- Fix: I updated line 1 to `with open("recipes.txt") as f:`, and the file opened without errors.

### 8. Python Station 2 (D): `IndexError: list index out of range`
- What happened: Calling `print(days[3])` on `days = ["Mon", "Tue", "Wed"]` raised `IndexError: list index out of range` on line 2.
- My guess: Python uses 0-based indexing, so a list of 3 items only has indices `0`, `1`, and `2`.
- How I checked: I counted the elements in `days` (3 elements total, last index is `2`).
- Fix: I changed `days[3]` to `days[2]` to print `"Wed"`, and it worked.

### 9. Real Problem From My Experience: GitHub repository 404 error
- What happened: When trying to open the course repository link in the browser, GitHub showed a `404 This is not the web page you are looking for` error.
- My guess: Either the URL had extra Markdown characters pasted into the address bar, or the private repository requires collaborator access.
- How I checked: I inspected the browser address bar, cleaned the URL to `https://github.com/iamdianaaaa/devenir-etudiant`, and searched for the repository on GitHub.
- Fix: I used the clean URL and requested collaborator access with my username `gayanemkrtchyan2008` so I could clone and submit my PR.

---

### Treasury Map Answers

1. **What does the program do?**
   It reads a recipe from a file, scales all ingredient quantities according to the target number of people (`PEOPLE / 4`), and saves the updated recipe to a new file.
2. **Which file does it read?**
   `tolma.txt` (`RECIPE_FILE = "tolma.txt"`).
3. **Which file does it create?**
   `tolma_for_6.txt` (`OUTPUT_FILE = "tolma_for_6.txt"`).
4. **The original recipe is for how many people?**
   4 people (indicated by the comment `# the original recipe is for 4 people` and dividing `PEOPLE / 4`).
5. **What would you change to cook for 10 people?**
   Change `PEOPLE = 6` to `PEOPLE = 10` (and optionally update `OUTPUT_FILE` to `"tolma_for_10.txt"`).
6. **What happens if `tolma.txt` is missing?**
   Python stops and raises a `FileNotFoundError` because `open(path)` tries to read a non-existent file without error handling.