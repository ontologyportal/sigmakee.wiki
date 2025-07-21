[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki)

# Container-Based installation (at least 16GB RAM required)

First, install docker if you don't have it already

### For WIN
- Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install)
### For *nix
- Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/linux/ubuntu/)
### For macOS
- Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/)
```sh
brew install --cask --no-quarantine docker
```

Then get the docker image and run it

```sh
sudo docker pull apease/sigmakee:latest
```

Run with
```sh
sudo docker run -it -d -p 8080:8080 --name trial04 apease/sigmakee:latest
```
Access from a browser with http://localhost:8080/sigma/login.html . Use admin/admin for username and password
