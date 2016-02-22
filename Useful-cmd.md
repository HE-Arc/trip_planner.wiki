# Configurer la BDD
## Lister les variables d'environnement
Tout :
`$ env`
Filtré : 
`$ env | grep -i ^mysql`

## Lister les serveurs
`$ cat /etc/hosts`

# Démarrer une machine
`
$ docker-compose up -d    # starts the VMs
$ docker exec -it ror_web_1 /bin/bash   # go to the web VM
$ su username
$ cd /usr/src/app/Finance_Cloud
$ bundle install --without production windows # to do after gemfile modifications
$ rails s -b 0.0.0.0  # run the server locally
`