This is step by step guide to install Docker in RHEL7
1. Register RHEL

`sudo subscription-manager register --auto-attach`

2. Enable RHEL repositories

`sudo subscription-manager repos --enable=rhel-7-server-rpms \
  --enable=rhel-7-server-extras-rpms \
  --enable=rhel-7-server-optional-rpms`

3. Install Docker on RHEL7

`yum install -y docker device-mapper-libs device-mapper-event-libs`

4. Enable Docker deamon

`systemctl enable --now docker.service`

5. Start Docker service

`systemctl start Docker`

6. Check status of Docker service

`systemctl status docker`