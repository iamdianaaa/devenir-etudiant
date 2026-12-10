## Iveta Ohanyan
### From Session 5

#### 1. `git status` says "not a git repository"
- **What happened:** I ran `cd ..` and then `git status`, and it gave `fatal: not a git repository`.
- **My guess:** I left the `bughunt` folder by mistake.
- **How I checked:** I ran `pwd`.
- **The fix:** I went back into `bughunt` with `cd bughunt` and ran `git status` again.
- **Did it work?** Yes, it worked.

#### 2. cat tolmaa.txt
- **What happened:** `cat tolmaa.txt` said no such file or directory.
- **My guess:** Extra `a` in the file name.
- **How I checked:** Looked at the file name from before (`tolma.txt`).
- **The fix:** Ran `cat tolma.txt`.
- **Did it work?** Yes, I saw the recipe text.

#### 3. `lavash.txt` was not included in the commit
- **What happened:** I created `lavash.txt` and ran `git commit -m "Add lavash"`, but the file wasn't committed.
- **My guess:** I forgot to stage the new file with `git add` first.
- **How I checked:** I checked `git status` and saw `lavash.txt` was untracked.
- **The fix:** I ran `git add lavash.txt` and then `git commit -m "Add lavash"`.
- **Did it work?** Yes, Git committed `lavash.txt`.

#### 4. `git switch desert` didn't work
- **What happened:** I tried to switch to the `desert` branch, and Git gave an error.
- **My guess:** There is a typo (`desert` instead of `dessert`), and the `dessert` branch wasn't created yet.
- **How I checked:** I looked at the prompt (`master`) and checked the branch name in the instructions.
- **The fix:** I created and switched to the branch with `git switch -c dessert`.
- **Did it work?** Yes, the terminal switched to `(dessert)`.

#### 5. Python gives `NameError` for `totl`
- **What happened:** The average program stopped on line 3 with `NameError: name 'totl' is not defined`.
- **My guess:** `totl` is a typo — the variable defined above is called `total`.
- **How I checked:** Compare the variable names on the two lines.
- **The fix:** I changed `totl` to `total` on line 3.
- **Did it work?** Yes, it calculated and printed the average.

#### 6. The price printed `500500500` instead of `1500`
- **What happened:** The code ran without errors, but printed `Total: 500500500` instead of `1500`.
- **My guess:** `price = "500"` has quotes around it, so Python treats it as text and repeats it three times.
- **How I checked:** I looked at line 1 and saw `"500"` in quotes.
- **The fix:** I removed the quotes (`price = 500`) so Python multiplies it as a number.
- **Did it work?** Yes, it printed `Total: 1500`.

#### 7. Python can't find `recipe.txt`
- **What happened:** Line 1 gave `FileNotFoundError` when trying to open `recipe.txt`.
- **My guess:** The file in the folder has a slightly different name.
- **How I checked:** I checked the folder contents on the slide and saw `recipes.txt` (with an `s`).
- **The fix:** I changed `"recipe.txt"` to `"recipes.txt"` in `open()`.
- **Did it work?** Yes, it should read the file.

#### 8. Python gives `IndexError` for `days[3]`
- **What happened:** `days[3]` gave `IndexError` because there is no item `3`.
- **My guess:** Python starts counting from `0`, so 3 items are `0`, `1`, and `2`.
- **How I checked:** I counted the items in `days` and saw it stops at `2`.
- **The fix:** Change `days[3]` to `days[2]`.
- **Did it work?** Yes, it got the item with no error.

### From my own work

#### 9. Running Git commands outside the project folder
- **What happened:** I ran `git commit` and `git switch` in Git Bash and got `fatal: not a git repository`.
- **My guess:** I was still in `~` instead of inside my `bughunt` folder.
- **How I checked:** I looked at the path in Git Bash and saw `~` instead of `~/bughunt`.
- **The fix:** I ran `cd bughunt` to go back into the folder, then ran the commands again.
- **Did it work?** Yes, after that everything worked normal again.

  ### Treasury Map answers

1. **What does the program do?** It changes the recipe amounts for more or fewer people and saves it to a file.
2. **Which file does it read?** `tolma.txt`.
3. **Which file does it create?** `tolma_for_6.txt`.
4. **The original recipe is for how many people?** Four people.
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` 
6. **What happens if tolma.txt is missing?** Python gives `FileNotFoundError` because the file isn't there.
