## Welcome to the DevOps on amazon AMI Linux wiki!

Installing docker:
`sudo yum install docker`

Running: 
`sudo dockerd`

Also, I have noticed that running dockerd as background process doesn't help

Note: For some reason it is required to run daemon manually. Doesn't work out of the box in Amazon AMI linux
Supporting page: https://docs.docker.com/config/daemon/
