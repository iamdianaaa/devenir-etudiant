# [Maria Aghajanyan TP 1]

#### 1. [Git Status Outside the Repository**]

-   **What happened:** After running cd .., I used git status and received an error saying that the current directory was not a Git repository.
-   **My guess:** I thought I had moved outside my project folder.
-   **How I checked:** I checked my current directory and noticed that I was no longer inside the folder containing the .git directory.
-   **The fix:** I used cd bughunt to return to my project folder and then ran git status again.
-   **Did it work?** Yes. Git recognized the repository and displayed its status.

#### 2. [2. Incorrect File Name in cat Command]

-   **What happened:** I ran cat tolmaa.txt, but Git Bash displayed an error saying that the file could not be found.
-   **My guess:** I thought I had typed the file name incorrectly.
-   **How I checked:** I checked the files in the current directory and noticed that the correct name was tolma.txt.
-   **The fix:**I ran cat tolma.txt instead.
-   **Did it work?**Yes. The file content was displayed successfully.

### 3. [Forgot to Stage the New File Before Committing]

-   **What happened:** I created lavash.txt using echo, then tried to commit it without adding it to Git.
-   **My guess:** I thought Git would automatically include the new file in the commit.
-   **How I checked:**I ran git status and saw that lavash.txt was untracked.
-   **The fix:**I ran git add lavash.txt and then git commit -m "Add Lavash" again.
-   **Did it work?**Yes. The file was successfully committed.

### 4. [Switching to a Non-Existing Branch]

-   **What happened:** I ran git switch desert, but Git displayed an error because the branch desert did not exist.
-   **My guess:** I thought the branch had already been created.
-   **How I checked:** I ran git branch to see the existing branches.
-   **The fix:** I created and switched to the new branch using git switch -c desert.
-   **Did it work?** Yes. Git successfully created the desert branch and switched to it.

#### 5. [Python Average Calculation]

-   **What happened:** Python displayed a NameError because totl was not defined.
-   **My guess:**I thought I had made a spelling mistake in the variable name.
-   **How I checked:** I compared the variable names and noticed that I wrote totl instead of total.
-   **The fix:** I changed totl to total in the print() statement.
-   **Did it work?**Yes. The output was Average: 15.0.

#### 6. [String Repetition Instead of Multiplication]
 
-   **What happened:** Python displayed Total: 500500500 instead of 1500.
-   **My guess:** I thought the problem was that price was stored as a string rather than a number.
-   **How I checked:** I checked the variable type and noticed that price was a string.
-   **The fix:** I converted the price into an integer using price = int(price).
-   **Did it work?** Yes. The output became Total: 1500.

#### 7. [File Not Found Error]

-   **What happened:** Python displayed a FileNotFoundError because it could not find recipe.txt.
-   **My guess:** I thought the file did not exist in the current working directory.
-   **How I checked:** I checked the files in the project folder and confirmed that recipe.txt was missing.
-   **The fix:** I created recipe.txt and added the recipe content.
-   **Did it work?**Yes. Python successfully opened the file and displayed its content.

#### 8. [List Index Out of Range]

-   **What happened:** Python displayed an IndexError because the list did not contain an element at index 3.
-   **My guess:** I thought I had selected an index that did not exist.
-   **How I checked:** I checked the list and noticed that it contained only three elements, with indexes 0, 1, and 2.
-   **The fix:** changed days[3] to days[2].
-   **Did it work?** Yes. Python successfully displayed Wed.


### From my own work

####  [Git Push Rejected Due to Wrong Branch]

-   **When and where:** While working on my university project and trying to push my branch to GitHub.
-   **What happened:** Git displayed an error because I was trying to push the wrong branch.
-   **My guess:** I thought I had selected the wrong branch name.
-   **How I checked:**I used git branch to check my current branch.
-   **The fix:** I switched to the correct branch and tried pushing again.
-   **Did it work?** Yes. My branch was successfully pushed to GitHub.



### Python 
PEOPLE = 6
RECIPE_FILE = "tolma.txt"
OUTPUT_FILE = "tolma_for_6.txt"


def read_recipe(path):
  recipe = {}
  for line in open(path):
    name, amount = line.strip().split(",")
    recipe[name] = float(amount)
  return recipe


def scale(recipe, factor):
  return {name: amount * factor for name, amount in recipe.items()}


recipe = read_recipe(RECIPE_FILE)  # the original recipe is for 4 people
bigger = scale(recipe, PEOPLE / 4)
open(OUTPUT_FILE, "w").write(str(bigger))
print("Saved to", OUTPUT_FILE)
```[cite: 1]



-   What does the program do?   It scales the ingredient amounts in a recipe up or down for a target number of people by multiplying each amount by a scaling factor, then saves the scaled dictionary to an output file.

-Which file does it read?    It reads tolma.txt

- Which file does it create?  it creates  tolma_for_6.txt  and prints Saved to tolma_for_6.txt.

- The original recipe is for how many people?  It is for 4 people

- What would you change to cook for 10 people?  What would you change to cook for 10 people?

- What happens if tolma.txt is missing?  he program crashes with a FileNotFoundError because open(path) opens the file in read mode ("r") with no exception handling.