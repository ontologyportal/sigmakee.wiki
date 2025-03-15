[Back to Sigmakee repository](https://github.com/ontologyportal/sigmakee/tree/master)

[Other ways to install Sigmakee](https://github.com/ontologyportal/sigmakee/wiki/Sigmakee-Wiki)

# Container-Based installation

First, install docker if you don't have it already

```sh
sudo apt-get update
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce
```

Then get the docker image and run it

Pull with
```sh
sudo docker pull apease/sigmakee:latest
```

Run with
```sh
sudo docker run -it -d -p 8080:8080 --name trial04 apease/sigmakee:latest
```
Access from a browser with http://localhost:8080/sigma/login.html . Use admin for username and admin for password

