## [Ani Bayadyan]

### From Session 5

#### 1. [git status says "not a git repository]

-  **What happened:**I ran cd .. and then git status, instead of my changes I got fatal: nat a git repository (or ny of the parent directories): .git
-  **My guess:**cd .. moved me up one folder out of the project folder that holds the .git dictionary, so I am in the wrong folder
-   **How I checked:**i ran pwd and saw that I was in the main folder not in the bughunt 
-**The fix:**I move back into bughunt using cd bughunt
- **Did it work?**yes i ran git status again and it shows the branch name


#### 2. [cat tolmaa.txt can't find the file]

-   **What happened** I tried to show the tolma recipe, but got No such file or directory.
-   **My guess:**I made a mistake in the filename (tolmaa instead of tolma).
-   **How I checked:**I ran ls and saw the file is called tolma.txt.
-   **The fix:**I ran cat tolma.txt
-   **Did it work?**Yes The recipe prints.

#### 3. [git commit says there is nothing to commit]

-   **What happened:**I created lavash.txt and ran git commit, but Git said nothing added to commit but untracked files present.
-   **My guess:**echo only created the file.I never told Git to include it in the commit.
-   **How I checked:**I ran git status. lavash.txt was listed under "Untracked files" not "Changes to be committed".
-   **The fix:**I ran git add lavash.txt then git commit -m "Add lavash"
-   **Did it work?**yes git log shows the "Add lavash" commit and git status says the working tree is clean.

#### 4. [git switch desert says the branch doesn't exist]

-   **What happened:**I tried to move to the dessert branch but got fatal: invalid reference: desert.
-   **My guess:**I misspelled the branch name. "Dessert" has a double s.
-   **How I checked:**I ran git branch to list the real branch names and saw dessert.
-   **The fix:**I ran git switch dessert
-   **Did it work?**yes git says Switched to branch 'dessert' and git branch shows * next to it.

#### 5. [NameError: name 'totl' is not defined]

-   **What happened:**The program crashed on line 3 with a NameError and the hint Did you mean: 'total'?.
-   **My guess:**I wrote incorrectly the variable name I defined total on line 2 but typed totl on line 3.
-   **How I checked:**I read the error and went to line 3 then I compared it with line 2, where the variable is spelled total.
-   **The fix:**i chsnge line 3 to print("Average:", total / len(grades))
-   **Did it work?**yes it prints Average: 15.0, since (15 + 18 + 12) / 3 = 15.

#### 6. [Wrong total with no error (500500500)]

-   **What happened:**The program printed Total: 500500500 instead of Total: 1500 with no error message.
-   **My guess:**price is a string ("500") because of the quotes. Multiplying a string by 3 repeats it instead of doing math.
-   **How I checked:**I added print(type(price)) and it showed <class 'str'>.
-   **The fix:**price = 500 if the value has to start as text.
-   **Did it work?**yes it prints Total: 1500.

#### 7. [FileNotFoundError: No such file or directory: 'recipe.txt']

-   **What happened:**The program crashed on line 1 with a FileNotFoundError. Python couldn't find recipe.txt.
-   **My guess:**I typed the wrong filename the folder contains recipes.txt (with an s), not recipe.txt.
-   **How I checked:**I read the note under the error which lists the folder contents: recipes.txt and read.py. There is no file called recipe.txt.
-   **The fix:**I change line 1 to with open("recipes.txt") as f:
-   **Did it work?**yes the contents of recipes.txt print and the error is gone.

#### 8. [IndexError: list index out of range]

-   **What happened:**The program crashed on line 2 with an IndexError.
-   **My guess:**I used the wrong index the list has 3 items but Python counts from 0 so the valid indexes are 0, 1 and 2. Index 3 doesn't exist.
-   **How I checked:**I counted the positions: "Mon" is 0, "Tue" is 1, "Wed" is 2. I also ran print(len(days)) and got 3, so the last valid index is 2.
-   **The fix:**I use print(days[2]) to get "Wed", the last item.
-   **Did it work?**yes it prints Wed with no error.


### From my own work

####  [Mermaid diagram shows "Syntax error in text]

-   **When and where:**Last week at home on my laptop while I was preparing our group's Mermaid presentation. I was writing the flowchart in the Mermaid Live Editor in my browser.
-   **What happened:** I pasted my flowchart code into Mermaid and, instead of a diagram, I got a "Syntax error in text" box and a parse error pointing at line 2.
-   **My guess:**Something in the text on that line broke Mermaid's syntax. I suspected the brackets in the label, because I wrote `A[Start (draft)] --> B[Review]` and the round brackets inside the square brackets looked suspicious.
-   **How I checked:**I read the error and went to line 2.Then I deleted the `(draft)` part and the diagram appeared. When I put it back, the error came back, so the round brackets were the cause.
-   **The fix:**I put the label in quotes: `A["Start (draft)"] --> B[Review]`
-   **Did it work?**yes the diagram renders with both boxes and the arrow and the label shows "Start (draft)".



1. What does the program do?
It is a recipe scaler. It reads a recipe from a text file where each line has an ingredient name and an amount. It multiplies every amount by PEOPLE / 4 to match the number of people saves the new recipe to another file and prints Saved to tolma_for_6.txt.

2. Which file does it read?
tolma.txt (set in RECIPE_FILE).

3. Which file does it create?
tolma_for_6.txt (set in OUTPUT_FILE).

4. The original recipe is for how many people?
4 people. The comment # the original recipe is for 4 people says so and the code divides by 4 (PEOPLE / 4).

5. What would you change to cook for 10 people?
Change PEOPLE = 6 to PEOPLE = 10. Then the program scales by 10 / 4 = 2.5. I would also change OUTPUT_FILE to "tolma_for_10.txt" so the file name matches. Otherwise the 10-person recipe would be saved in a file called tolma_for_6.txt, which is confusing.

6. What happens if tolma.txt is missing?
The program crashes at open(path) inside read_recipe with FileNotFoundError: [Errno 2] No such file or directory: 'tolma.txt'. Nothing is created and the "Saved to" message is never printed.