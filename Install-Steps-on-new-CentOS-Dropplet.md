```
yum install -y yum-utils device-mapper-persistent-data lvm2 git tmux
yum-config-manager     --add-repo     https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce
systemctl enable docker.service
systemctl start docker.service
yum install -y python-pip
pip install docker-compose
git clone https://github.com/cruscio/civicrm-docker && cd civicrm-docker
docker-compose build
docker compose up
```