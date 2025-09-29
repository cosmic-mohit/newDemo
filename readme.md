# Steps to Create a Git Repository Using Git Bash

1. **Open Git Bash**  
    Launch Git Bash on your system.

2. **Navigate to Your Project Directory**  
    ```bash
    cd /c/developer/new_demo
    ```

3. **Initialize a New Git Repository**  
    ```bash
    git init
    ```

4. **Add Files to the Repository**  
    ```bash
    git add .
    ```

5. **Commit the Files**  
    ```bash
    git commit -m "Initial commit"
    ```

6. **(Optional) Create a New Repository on GitHub/GitLab/Other**  
    - Go to your Git hosting service and create a new repository.

    gh repo create formdemo --public --source=. --remote=origin --push


7. **(Optional) Add Remote Origin**  
    ```bash
    git remote add origin https://github.com/your-username/your-repo.git
    ```

8. **(Optional) Push to Remote Repository**  
    ```bash
    git push -u origin master
    ```