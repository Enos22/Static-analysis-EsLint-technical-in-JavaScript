The process of setting up ESLint in a JavaScript project. 
This setup will help identify and fix issues early, ensure consistent style, and maintain code quality. 
The initialization, running ESLint, interpreting its output, fixing errors, and customizing ESLint configurations.

procedure of setup:
1. run : `npm init -y `which creates a package.json
2. Install ESLint by running: npm install eslint --save-dev
3. In the project directory, initialize ESLint: npx eslint --init
4.then allow:
#selecting the indicated response for each:
-How would you like to use ESLint? Select To check syntax and find problems
-What type of modules does your project use? Select JavaScript modules (import/export)
-Which framework does your project use? Select None of these
- Does your project use TypeScript? Select No
- Where does your code run? Select Node
- The config that you've selected requires the following dependencies: eslint@9.x, globals, @eslint/js ? Would you like to install them now? Select Yes
- Which package manager do you want to use? Select npm

The above(4) process creates a 'eslint.config.mjs' file which contains the default ESLint configurations. 
