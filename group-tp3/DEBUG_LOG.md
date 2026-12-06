## Ani Sahakyan


### From Session 5

#### 1. `git status` says “not a git repository”

- **What happened:** I tried `git status`, but Git said this folder wasn't a repository.
- **My guess:** I was one folder too high; `bughunt` is the actual repository.
- **How I checked:** I used `pwd` to see where I was.
- **The fix:** Should go into the repo with `cd bughunt`, then run `git status` again.
- **Did it work?** It should work once in `bughunt`.

#### 2. I couldn't display `tolma.txt`

- **What happened:** `cat tolma.txt` didn't show the recipe.
- **My guess:** I might not be in the folder with the file.
- **How I checked:** Check the folder with `pwd` and look for the file with `ls`.
- **The fix:** From the folder that has it, run `cat tolma.txt`.
- **Did it work?** I should see the recipe text.

#### 3. Git didn't include `lavash.txt` in the commit

- **What happened:** I made `lavash.txt`, but it wasn't ready to go into the commit yet.
- **My guess:** I forgot that Git needs new files to be staged first.
- **How I checked:** `git status` should show the file as untracked.
- **The fix:** Run `git add lavash.txt`, then `git commit -m "Add Lavash"`.
- **Did it work?** Check `git status` after committing to confirm.

#### 4. I couldn't switch to `dessert`

- **What happened:** The command used `desert`, but the branch name in the exercise is `dessert`.
- **My guess:** I missed an `s`, and the branch may not exist yet.
- **How I checked:** Check the branch names with `git branch`.
- **The fix:** If it hasn't been created, use `git switch -c dessert`.
- **Did it work?** I should end up on the `dessert` branch.

#### 5. Python says `NameError` for `totl`

- **What happened:** The average program stops because it doesn't know what `totl` is.
- **My guess:** The name is a typo; the variable above is called `total`.
- **How I checked:** Compare the variable names on the two lines.
- **The fix:** Change `totl` to `total` in the print line.
- **Did it work?** It should print an average of 15 for grades 15, 18, and 12. Run it to check.

#### 6. The price got repeated instead of added up

- **What happened:** The program printed the price text three times instead of giving a total.
- **My guess:** The price has quotes around it, so Python treats it as text.
- **How I checked:** Look at the quotes in `price = "500"` and at the output.
- **The fix:** Make the price a number, like `price = 500`, then multiply by 3.
- **Did it work?** The result should be `1500'

#### 7. Python can't find `recipe.txt`

- **What happened:** Python gives `FileNotFoundError` when it tries to open `recipe.txt`.
- **My guess:** The filename in the code doesn't match the one in the folder. The slide says the folder has `recipes.txt` and `read.py`.
- **How I checked:** Read the error, then check the actual filenames in the folder.
- **The fix:** Use the correct name, `recipes.txt`, and run the script from the folder that contains it.
- **Did it work?** It should read the file.

#### 8. Python gives `IndexError` for the day

- **What happened:** `days[3]` is outside the list, so Python raises `IndexError`.
- **My guess:** I forgot Python starts counting from 0.
- **How I checked:** The three positions are `Mon` at 0, `Tue` at 1, and `Wed` at 2.
- **The fix:** Use `days[2]` for `Wed`.
- **Did it work?** It should print `Wed`.

### From my own work

#### I wasn't sure which bugs to write about

- **When and where:** While working on this Session 5 homework at home.
- **What happened:** I read the homework instructions, but I wasn't sure what the eight bugs were.
- **My guess:** I thought maybe I had to come up with all the problems myself.
- **How I checked:** I looked back at the Session 5 slides and found the Git and Python bug-hunt exercises.
- **The fix:** I used the problems from those slides for the eight entries.
- **Did it work?** Yes, I could identify the four Git problems and four Python problems.

### Treasury Map questions (Session 5, slides 18–19)

1. **What does the program do?** It takes a recipe for four people, changes the amounts for six, and saves the new recipe in another file.
2. **Which file does it read?** `RECIPE_FILE` is set to `tolna.txt` in the screenshot.
3. **Which file does it create?** `OUTPUT_FILE` is set to `tolna_for_6.txt`.
4. **The original recipe is for how many people?** Four.
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10`. The recipe amounts will be multiplied by 2.5.
6. **What happens if `tolma.txt` is missing?** Python can't open the input file, so it raises `FileNotFoundError` and stops. One thing to double-check: the question says `tolma.txt`, but the code in the screenshot looks like `tolna.txt`.
