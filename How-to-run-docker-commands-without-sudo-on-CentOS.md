
**1. Install docker on CentOS if not done.**
$  sudo yum install docker -y 

**2. Check the docker service running or not**
$ sudo systemctl status docker 
$ sudo systemctl start docker

**3. Create a normal user specific for docker ( should have root privileges for user creation)**
$ sudo useradd $user

**4. Add the normal user to docker group**
$ usermod -aG docker $user

**5. Now execute docker commands without sudo.If required restart docker service (optional)**
$ sudo systemctl restart docker 

**6. Now you should be able to execute docker commands without sudo.**
$ docker help
