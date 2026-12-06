## [Elina Pirumyan]

### From Session 5

1. Running `git status` after `cd` fails with "not a git repository"
   - What happened: I expected to see the status of my `bughunt` repository, but after running `cd` I got `fatal: not a git repository (or any of the parent directories): .git`.
   - My guess: Running `cd` moved me back to the home folder outside the `bughunt` repository.
   - How I checked: I ran `pwd` and saw I was in the home folder instead of `bughunt`.
   - The fix: I ran `cd bughunt` to return to the repository folder.
   - Did it work? Yes, `git status` worked again.

2. Running `cat tolmaa.txt` fails with "No such file or directory"
   - What happened: I expected to see the tolma recipe in the terminal, but got `cat: tolmaa.txt: No such file or directory`.
   - My guess: There is a typo in the filename (`tolmaa.txt` instead of `tolma.txt`).
   - How I checked: I ran `ls` to list the files in the folder and saw `tolma.txt`.
   - The fix: I ran `cat tolma.txt` with the exact filename.
   - Did it work? Yes, the tolma recipe printed on screen.

3. Running `git commit -m "Add lavash"` does not include `lavash.txt`
   - What happened: I expected `lavash.txt` to be committed after creating it and running `git commit -m "Add lavash"`, but it was not included in the commit.
   - My guess: I forgot to stage `lavash.txt` with `git add` before committing.
   - How I checked: I ran `git status` and saw `lavash.txt` listed under untracked files.
   - The fix: I ran `git add lavash.txt` and then `git commit -m "Add lavash"`.
   - Did it work? Yes, `lavash.txt` was committed and `git status` became clean.

4. Running `git switch desert` fails because the branch does not exist
   - What happened: I expected to switch to a branch for dessert, so I ran `git switch desert`, and Git gave an error that no matching branch exists.
   - My guess: The branch has not been created yet, or its name is spelled `dessert` with two `s` letters.
   - How I checked: I ran `git branch -a` and checked the task instructions for the exact branch name (`dessert`).
   - The fix: I ran `git switch -c dessert` to create and switch to the `dessert` branch.
   - Did it work? Yes, I am now on the `dessert` branch.

5. Python `NameError` on line 3 (`totl` is not defined)
   - What happened: I expected Python to print the average of `grades`, but line 3 failed with `NameError: name 'totl' is not defined. Did you mean: 'total'?`.
   - My guess: The variable was named `total` on line 2, but I misspelled it as `totl` on line 3.
   - How I checked: I checked lines 2 and 3 of the script and saw the variable definition was `total`.
   - The fix: I changed `totl` to `total` on line 3.
   - Did it work? Yes, the average calculated and printed without errors.

6. String repetition instead of arithmetic multiplication (`"500" * 3`)
   - What happened: I expected `Total: 1500` when multiplying `price` by `3`, but it printed `Total: 500500500` with no error.
   - My guess: `price` is stored as a string (`"500"`), so `* 3` repeats the text three times instead of doing math.
   - How I checked: I checked the assignment `price = "500"` and saw quotes around the number.
   - The fix: I converted `price` to an integer (`price = int("500")`) before multiplying by `3`.
   - Did it work? Yes, it printed `Total: 1500`.

7. Python `FileNotFoundError` for `recipe.txt` on line 1
   - What happened: I expected Python to open and read the recipe file, but line 1 raised `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
   - My guess: The file in the folder is named `recipes.txt` (plural), not `recipe.txt`.
   - How I checked: I checked the files in the directory and saw `recipes.txt` and `read.py`.
   - The fix: I updated the filename in `open(...)` from `"recipe.txt"` to `"recipes.txt"`.
   - Did it work? Yes, the file opened and printed its contents.

8. Python `IndexError` on `days[3]` (list index out of range)
   - What happened: I expected `days[3]` to print the fourth item, but Python raised `IndexError: list index out of range`.
   - My guess: The list `days` has 3 elements (`"Mon"`, `"Tue"`, `"Wed"`), and Python indexing starts at `0`, so valid indexes are `0`, `1`, and `2`.
   - How I checked: I counted the items in `days` and checked the index `3`.
   - The fix: I changed the index to a valid one within range (for example `days[2]` for `"Wed"`).
   - Did it work? Yes, it printed the element without `IndexError`.

### From my own work

9. Pushing a local branch when upstream tracking is not set
   - When and where: Pushing my branch from the terminal on my laptop.
   - What happened: I expected `git push` to upload my new branch to GitHub, but Git rejected it because the current branch has no upstream branch.
   - My guess: Git does not know yet which remote branch on `origin` should track my new local branch.
   - How I checked: I read the Git error message and checked the current branch name with `git status`.
   - The fix: I ran `git push -u origin <elina-tp3>`.
   - Did it work? Yes, the branch was pushed to GitHub and linked to `origin`.

### Treasury Map Answers

1. What does the program do? It reads a recipe with ingredient amounts, scales the amounts for a target number of people, and writes the scaled result to an output file.
2. Which file does it read? It reads `tolma.txt` (`RECIPE_FILE = "tolma.txt"`).
3. Which file does it create? It creates `tolma_for_6.txt` (`OUTPUT_FILE = "tolma_for_6.txt"`).
4. The original recipe is for how many people? 4 people (as noted in the comment `# the original recipe is for 4 people` and `PEOPLE / 4`).
5. What would you change to cook for 10 people? Change `PEOPLE = 6` to `PEOPLE = 10` (and optionally update `OUTPUT_FILE` to `"tolma_for_10.txt"`).
6. What happens if `tolma.txt` is missing? `open(path)` raises a `FileNotFoundError` because the file does not exist in the folder.