## Use ScottyStack as a template

https://github.com/new?template_name=ScottyStack&template_owner=scottylabs-labrador

_The `demo` branch includes more example code used by https://stack.scottylabs.org._

You would want to rename all instances of "ScottyStack" to your preferred project 
name. Using the "Match Case" option provides granular control: replace `ScottyStack` with the public‑facing project name and `scottystack` 
with the codebase name. You would also want to exclude `*.md` files to prevent links within them from breaking.

## Setup Guide

**Prerequisites**: [Homebrew](https://brew.sh/) and [Docker](https://www.docker.com/)

1. Clone and open the repository locally.

2. Run the setup script from the repository root:
   ```sh
   zsh ./scripts/setup.sh
   ```

3. Install recommended extensions. You can view them by opening the command palette and 
   run the command `Extensions: Show Recommended Extensions`.

4. Visit the README files in the corresponding folder to start developing!

## Troubleshooting

### Port in Use Error

If you see "port in use" error, use `lsof -i :<PORT>` to find the process using that port and kill it with `kill -9 <PID>`.

### Windows

The dev container using Docker should mostly work on Windows, but we will add more tips here as we gather more data from Windows setups.

`scripts/setup.sh` requires `zsh` and Homebrew, so on Windows you should run the setup inside WSL2 with Docker Desktop's WSL2 backend enabled.
