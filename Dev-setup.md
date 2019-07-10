## Tools

The following global tools are recommended to simplify development:

  * [NVM](https://github.com/nvm-sh/nvm) - lets you manage multiple versions of Node on one machine (the version this project currently uses is in [`.nvmrc`](https://github.com/textbook/starter-kit-cyf/blob/master/.nvmrc)).
  * [`direnv`](https://direnv.net/) - lets you manage environment variables (and the active version of Node) based on the [`.envrc`](https://github.com/textbook/starter-kit-cyf/blob/master/.envrc) of the directory you're in.

## Installation

 1. [Clone](https://help.github.com/en/articles/cloning-a-repository-from-github) the repository (or your/your team's [fork](https://help.github.com/en/articles/fork-a-repo) of it) to your local machine.

 2. `cd` into the repository's directory on your local machine. You can run `git status` to check you're in the right place, it should say something like
    ```
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
    ```

      * If you have [`direnv`](https://direnv.net/) installed, you may see 

        ```
        direnv: error .envrc is blocked. Run `direnv allow` to approve its content.
        ```

        If you trust the repo, you can run `direnv allow` as suggested.

 3. Install the dependencies by running `npm install`; this will create a `node_modules/` directory and fill it with the requirements specified in `package.json` and `package-lock.json`.

 4. Run the app using either `npm run dev` (developer mode, with watching/reloading of your code as you make changes) or `npm run serve` (production mode, to check what will actually get deployed).