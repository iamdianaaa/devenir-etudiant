## Lilit Muradyan

### From Session 5

#### 1. git status says "not a git repository"

-   What happened: I expected to see the status of my repository. Instead I got fatal: not a git repository (or any of the parent directories): .git
-   My guess: I am in the wrong folder, because I had just run cd ..
-   How I checked: I ran pwd. It showed the folder above bughunt, which has no .git.
-   The fix: cd bughunt
-   Did it work? Yes. git status works again.

#### 2. cat cannot find the tolma file

-   What happened: I ran cat tolmaa.txt to show the recipe. I got "No such file or directory".
-   My guess: I made a typo in the file name.
-   How I checked: I ran ls. The file is called tolma.txt, with one "a".
-   The fix: cat tolma.txt
-   Did it work? Yes. It shows "Tolma: grape leaves, rice, meat".

#### 3. git commit says there is nothing to commit

-   What happened: I created lavash.txt and ran git commit -m "Add lavash". Git did not make a commit. It said there was nothing added to commit.
-   My guess: I forgot git add, so the new file was not staged.
-   How I checked: I ran git status. lavash.txt was listed as untracked.
-   The fix: git add lavash.txt, then git commit -m "Add lavash"
-   Did it work? Yes. git log shows the "Add lavash" commit.

#### 4. git switch desert fails

-   What happened: I tried to get onto a branch called dessert, but I typed desert. Git said: fatal: invalid reference: desert
-   My guess: There are two problems. I misspelled the name, and the branch may not exist yet.
-   How I checked: I ran git branch. There was only the main branch, with no dessert branch.
-   The fix: git switch -c dessert. The -c creates the branch and switches to it.
-   Did it work? Yes. git status says "On branch dessert".

#### 5. Python NameError: 'totl' is not defined

-   What happened: I expected "Average: 15.0". Instead Python stopped with NameError on line 3.
-   My guess: I misspelled the variable name.
-   How I checked: I read the last line of the error. Python said "Did you mean: 'total'?" Line 2 defines total, not totl.
-   The fix: Change totl to total on line 3.
-   Did it work? Yes. It prints the average.

#### 6. Total prints 500500500 instead of 1500

-   What happened: There was no error, but the output was Total: 500500500. I expected 1500.
-   My guess: price = "500" is text (a string), not a number. Text * 3 repeats the text.
-   How I checked: I looked at the quotes around 500 in the code. I could also check with print(type(price)).
-   The fix: Write price = 500, or total = int(price) * 3.
-   Did it work? Yes. It prints Total: 1500.

#### 7. FileNotFoundError: recipe.txt

-   What happened: Python said "No such file or directory: 'recipe.txt'" on line 1.
-   My guess: The file name in the code is wrong.
-   How I checked: The folder contains recipes.txt and read.py. The file is called recipes, with an "s".
-   The fix: open("recipes.txt")
-   Did it work? Yes. The file opens and prints.

#### 8. IndexError: list index out of range

-   What happened: print(days[3]) crashed with IndexError on line 2.
-   My guess: The list only has 3 items, and Python counts from 0.
-   How I checked: The list has "Mon", "Tue", "Wed", at positions 0, 1 and 2. Position 3 does not exist. Python's hint said the same.
-   The fix: Use days[2] for "Wed", or days[-1] for the last item.
-   Did it work? Yes. It prints Wed.

----------

### Treasure map answers

1.  What does the program do? It scales a recipe for more or fewer people.
2.  Which file does it read? tolma.txt (RECIPE_FILE).
3.  Which file does it create? tolma_for_6.txt (OUTPUT_FILE).
4.  The original recipe is for how many people? 4. The comment says so, and the code divides PEOPLE by 4.
5.  What would you change to cook for 10 people? Change PEOPLE = 6 to PEOPLE = 10. I would also rename OUTPUT_FILE to tolma_for_10.txt so the name is correct.
6.  What happens if tolma.txt is missing? The program crashes with FileNotFoundError in read_recipe, and no output file is created.


### From my own work

#### A merged branch seemed to disappear

-   When and where: Yesterday, at home, working on the group project. I created a pull request and my friend approved and merged it.
-   What happened: Later we could not find my branch anywhere. We thought something went wrong and that the branch was deleted instead of merged.
-   My guess: The branch was deleted, not merged, so my work could be lost.
-   How I checked: We looked at the commit history and at the closed pull requests. My commits were in the main branch and the pull request was marked as merged. So the merge did work.
-   The fix: No fix was needed for the code. Only the branch name was gone. The work was safe in main, and the branch can be restored from the closed pull request if we ever need it. Maybe I teammate clicked "Delete branch" after merging.
-   Did it work? Yes. Nothing was lost. Next time, I will check the commit history and the closed pull requests before deciding that something went wrong.