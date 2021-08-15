Problem:  After installing docker, by default user does not have permission to run the docker command

* sudo groupadd docker
* sudo usermod -aG docker $USER
* newgrp docker
