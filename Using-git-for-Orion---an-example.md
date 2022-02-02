
### Git setup

1. Clone
    ```
    git clone https://github.com/airavata-courses/orion.git
    ```
2. Change dir
    ```
    cd orion
    ```
3. Make directory for ui
    ```
    mkdir ui-service
    ```
4. Copy project files to `ui-service` directory
5. Try running it from this directory
6. Add `README.md` at `./orion/ui-service/README.md` with instructions to setup, build, and run the project
7. Make sure you have only the necessary files being pushed. Just double check that you don't have target, or build files in.
8. Check which branch you're on
    ```
    git branch
    ```
9. Checkout develop branch
    ```
    git checkout develop
    ```
10. Make branch off of develop
    ```
    git branch ui-service
    ```
11. Add necessary files and commit to this branch
    ```
    git add .
    git commit -m "Adds UI with login #1"
    ```
12. Try push to remote, and that'll throw an error.
    You'll have to go to Developer settings, and generate a token. Use that as password and push again. 
    
Congratulations! 🎉