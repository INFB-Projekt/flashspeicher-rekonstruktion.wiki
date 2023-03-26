## Assign yourself a task you want to work on

1. Open up our [Issue Board](https://github.com/orgs/INFB-Projekt/projects/2) and choose a task in the `Open column`

![image](https://user-images.githubusercontent.com/92452678/227731377-13d73ea6-ca92-482f-8e82-686c458e7301.png)

2. Click on the Issue to double check if the task is actually assigned to your subteam then assign yourself as a Developer in the Assignees line

![image](https://user-images.githubusercontent.com/92452678/227731659-59613604-b181-4e53-9cb0-422b47115095.png)

3. Move the task from the `Open Colum` to the `In Progress Column` by simply drag and drop

![image](https://user-images.githubusercontent.com/92452678/227731975-3d3a342a-956a-43f5-b5a1-5c51bdabbfaa.png)

## Clone the repository and create a developer branch

1. Clone the repository
````
git clone https://github.com/INFB-Projekt/flashspeicher-rekonstruktion.git
````

2. Create a developer branch
````
git checkout -b branchName
````
make sure to follow following **branch nameing convention**:

**PATTERN:**
`i` `number of the issue` `Underscore` `name of the issue in KEBABCASE` 

**EXAMPLE:** 
i84_the-name-of-the-issue

## Making commits
````
git commit -m ""
```` 
make sure to follow following **commit message convention**:

**PATTERN:**
"Your Description of the Change (#number of the issue)"

**EXAMPLE:**
 "Add unit test (#84)"

**ADDITIONAL NOTES:**
* Commit Messages have to be in active form ✅ Add XY :x: XY was added
* Commit Messages have to be in present tense :white_check_mark: Add XY :x: Added XY

## Double check your changes with the issue' acceptance criteria and set them as complete
![image](https://user-images.githubusercontent.com/92452678/227762468-8a178fac-2fd5-4454-a7c3-fde7ef4ece3e.png)

## Open up a Pull Request
1. Push your changes to the developer branch
2. Open up a Pull Request and specify it by setting the title to the issuses name:

![image](https://user-images.githubusercontent.com/92452678/227762724-eb446fbd-126f-4427-945d-f04641f14146.png)

## Move the issue to the Review Column and wait for feedback
![image](https://user-images.githubusercontent.com/92452678/227763429-50595674-7db5-4110-ae61-619cc4a7f1aa.png)

A reviewer will take a look into the changes and returns it back to the `Open Column` in our issue board to either:
* finally merge 
* or to set up the review comments
