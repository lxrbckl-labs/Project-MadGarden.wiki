## Docker Compose

*`docker-compose.yml`*
> `variable` **`required?`** `variable purpose`
```yml
version: '3.8'

services:
  madgarden:
    image: lxrbckl/project-madgarden:latest
    environment:

      - splitDelimeter=\n
      - bigBreaker=\n\n---\n
      - smallBreaker=\n\n# \n
      - urlElementResources=
      - urlElementDescriptions=
      
      - branch=
      - owner=
      - file=README.md
      - repository=
      - excludedBranches=
      - token=
      - source=
      - urlGitHubUsers=
```

---

## Resources
[`Docker Hub`](https://hub.docker.com/r/lxrbckl/project-madgarden)

---