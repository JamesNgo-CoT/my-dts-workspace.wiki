__my-dts-workspace__ is a starter workspace used for new projects/workspaces.

## Creating a New Workspace

### Requirements

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en/)

### Step 1: Clone Git Repo

```
git clone https://github.com/JamesNgo-CoT/my-dts-workspace.git WORKSPACE_NAME
```

Change WORKSPACE_NAME with your new workspace name.

### Step 2: Prepare NPM

Edit package.json. Remove everything that is not under the "devDependencies" and "dependencies" attributes.

Complete with the following commands:

```
npm init
npm install
```

### Step 3: Prepare Git

```
rmdir .git /s
git init
git add .
git commit -m "First Commit"
git remote add origin GIT_REPO_URL
git push -u origin master
```

Change GIT_REPO_URL with your Git repo url.


### Step 4: Done

Start working.

## Gulp Tasks

### Default

Builds src folder to dist folder.

```
gulp
```

### Serve

Builds the project, creates a web server and watches src files for changes to rebuild.

```
gulp serve
```

### Good Morning

Good way to start the day. Performs Git Pull and updates NPM packages.

```
gulp goodmorning
```

### Good Night

Good way to end the day. Performs Git Push.

```
gulp goodnight
```
