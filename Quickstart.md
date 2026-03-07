## Use ScottyStack as a template

https://github.com/new?template_name=ScottyStack&template_owner=ScottyLabs

## Dev Container Setup Guide

**Prerequisites**: [Docker](https://docs.docker.com/get-docker/) and [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

1. Clone and open the repository locally in VS Code (or any other IDE that supports Dev Containers).

2. Initialize the git submodule with the following command:

   ```
   git submodule update --init --recursive --remote
   ```

3. If you are building with ScottyStack as a template, you would want to rename all instances of "ScottyStack" to your preferred project 
   name. Using the "Match Case" option provides granular control: replace `ScottyStack` with the public‑facing project name and `scottystack` 
   with the codebase name.
   - You might also want to exclude `*.md` files to prevent links within them from breaking.

4. Click on the `Reopen in Container` button that pops up in the bottom left corner of the VS Code window.

   - Or open the command palette and run the command `Dev Containers: Reopen in Container`.

5. Wait for the container to start. It may take a few minutes to install dependencies and run post create script.

6. Install recommended extensions. You can view them by opening the command palette and 
   run the command `Extensions: Show Recommended Extensions`.

7. Visit the README files in the corresponding folder to start developing!

## Troubleshooting

### Git submodule

If you want to clone with https instead of ssh, see this [Stack Overflow post](https://stackoverflow.com/questions/66536953/git-can-you-clone-via-https-even-if-ssh-style-gitgithub-is-used).

Optionally you can also just directly clone [secrets sync scripts](https://github.com/ScottyLabs/secrets-sync-scripts/tree/main) to the correct directory.

### Dev Container Installation Issues

Check if the Docker Desktop version is up to date.

### Port in Use Error

If you see "port in use" error, use `lsof -i :<PORT>` to find the process using that port and kill it with `kill -9 <PID>`.

### Windows

The dev container using Docker should mostly work on Windows, but we will add more tips here as we gather more data from Windows setups.

### Post Create Script Failure

If the post create command in dev container fails, you can manually run the post create script in the container by running the following command in the root directory:

```zsh
./.devcontainer/post-create.sh
```

### Unknown Network Issue

Run the frontend with [-host flag](https://vite.dev/config/server-options#server-host)

## Script Setup Guide

**Prerequisites**: [Docker](https://docs.docker.com/get-docker/) and [Homebrew](https://brew.sh/).

Replace step 4 and 5 in Dev Container Setup with:

1. `docker compose -f .devcontainer/docker-compose.yml up -d`

   - The ports forwarding needs to be defined

   - Environment variables such as DATABASE_URL needs to be changed. 
     - `DATABASE_URL="postgresql://postgres:donotuseinprod@localhost:5432/cmumaps"` ?

2. Run `.devcontainer/post-create.sh`
