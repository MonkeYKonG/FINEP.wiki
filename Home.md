La plateforme utilise "Ruby on rails" pour le backend et "Angular2+" pour le frontend.

# Installation de ruby on rails

## Linux (debian / ubuntu)

### Installation de ruby

`sudo apt-add-repository ppa:brightbox/ruby-ng`

`sudo apt-get update`

`sudo apt-get install ruby`

Pour tester: `ruby -v`

### Installation de rails 5.1

`gem install rails`

Pour tester `rails -v`

# Installation d'Angualar2+

## Linux (debian / ubuntu)

### Installation de NodeJS

`sudo apt-get update`

`sudo apt-get install nodejs npm`

### Mise à jour de node (9.10) et npm (5.6)

`sudo npm install -g n`

`sudo n stable`

`sudo npm install -g npm`

Pour tester: `node -v && npm -v`

### Installation d'Angular2+

`sudo npm install -g @angular/cli`

**Attention l'installation peux boucle inf sur un warning il suffit de ^C, l'installation à réussie**

Pour tester: `ng -v`

# Démarrer le serveur

`cd /path/to/FINEP`

### Démarrer ruby

`cd backend`

`rails s`

### Démarrer angular

`cd frontend`

`ng serve`