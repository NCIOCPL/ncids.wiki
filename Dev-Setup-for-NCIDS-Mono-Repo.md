# Getting Started for Developers

## Phase 1: Install

### Step 1: Install Brew 

```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

### Step 2: Install NVM

```brew install nvm```

### Step 3: Install Node (proper version currently lts/hydrogen)

```nvm install lts/hydrogen```

### Step 4: Install Yarn

Yarn is one of the main JavaScript package managers for the Node.jsruntime environment. Yarn constraints allow users to enforce rules for their dependencies or manifest fields across scoped workspaces.

```brew install yarn```

### Step 5: Install Lerna

```npm install -g lerna@6.6.2```

### Step 6: Install brew gh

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

```https://github.com/NCIOCPL/ncids.git```

### Use current node version in repo

```nvm use```

### Run Lerna

```npx lerna bootstrap -- --frozen-lockfile```

Now you can start editing and doing work on NCIDS.