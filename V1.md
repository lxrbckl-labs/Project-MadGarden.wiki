# Background
The following notebook provides key information about the project, including its purpose, structure, guidelines, and algorithms, helping those who want to learn more by addressing these topics.

> [`Google Drive`](https://drive.google.com/file/d/16kppEnlth8bDEl__1qnshhTXhd9iSoSW/view?usp=sharing)

---

# Installation

`docker-compose.yml`
```yml
version: '3.8'

services:
  madgarden:
    image: lxrbckl/project-madgarden:latest
    environment:

      - tokenOctokit=

      - branch=
      - owner=
      - file=README.md
      - repository=
      - excludedBranches=empty
      - tree=
      - urlGitHubUsers=

      - urlElementResources=
      - urlElementDescriptions=
```
> **`image`** [`project-madgarden:latest`](https://hub.docker.com/r/lxrbckl/project-madgarden)<br>
> **`variable`** `purpose of variable`

---