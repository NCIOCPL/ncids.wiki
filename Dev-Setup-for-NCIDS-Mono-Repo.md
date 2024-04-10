## Phase 1: Install the basic packages and tools

### Step 1: Install NVM

Follow instructions at https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating

### Step 2: Install Node (proper version currently lts/hydrogen)
1. ```cd <repo_root>```
2. ```nvm install```
3. ```nvm use```

### Step 3: Install PNPM

```npm install -g pnpm```

### Step 4: Install Lerna

```npm install -g lerna@~8.1.2```

### Step 5: Install gh

```brew install gh```

## Phase 2: Authenticating to the NCIDS npm registry

1. Create your personal access token
   Follow the steps outlined in GitHub’s documentation for [creating a personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).
   Ensure that, at a minimum, the required scopes are set to “repo,” “read:org,” and “workflow.”

2. Authenticate with GitHub
   Run the following command to authenticate with GitHub using the GitHub CLI:
   `gh auth login`

3. Log in to the @NCIOCPL Organizational Scope on npm
   Run the following command to log in to npm with the organizational scope and using the GitHub npm registry:
   `npm login --scope=@NCIOCPL --registry=https://npm.pkg.github.com`

**Note:** You must use the personal access token generated in step 1 as your password.

## Phase 3: Checkout and Build

### Checkout NCIDS from github

```git clone https://github.com/NCIOCPL/ncids.git```

- now go into the directory

```cd ncids/```

### Use current node version in repo

```nvm use```

### Install the node modules

```pnpm install```

Now you can start editing and doing work on NCIDS. 

- ***Note*** your first push to a repo might ask you to visit a SSO page for NCI/CBIIT - copy the url from the terminal window and paste into a browser.

## Phase 4: Admins

### Preparing for a release

1. Download [hub](https://github.com/mislav/hub/tree/master)
2. Follow the steps for [publishing](https://github.com/NCIOCPL/ncids/wiki/Developing-NCIDS#publishing)

If you experience a bad credentials warning trying to do a release, update your token at `~/.config/hub`