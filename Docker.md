# Docker Commands

# Docker Compose Commands
- docker compose up
- docker compose down
- docker compose run


# Docker Third Party tools
- [Docker run to Docker Compose](https://www.composerize.com/)

# Issues with Docker Desktop on Windows

## Error response from daemon: no command specified
- this error happens on both the docker run command and the docker compose file when turning up the netscaler cpx image.
- similar issues found
  - https://forums.docker.com/t/how-to-fix-error-response-from-daemon-no-command-specified/128302/14

Attempted
- upgrading Docker desktop

```bash
 docker compose up
[+] Running 1/2
 ✔ Network netscaler_default  Created                                                                              0.1s
 - Container cpx-hello-world  Creating                                                                             0.0s
Error response from daemon: no command specified
```

```bash
docker run -dt -P --privileged=true -e EULA=yes --ulimit core=-1 --name cpx-hello-world quay.io/netscaler/netscaler-cpx:14.1-25.111
```

```docker
name: netscaler
services:
    netscaler-cpx:
        tty: true
        privileged: true
        environment:
            - EULA=yes
        ulimits:
            core: -1
        container_name: cpx-hello-world
        image: cpx:14.1-34.42
```

# References
- https://docs.docker.com/storage/volumes/