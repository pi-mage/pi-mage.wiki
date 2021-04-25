# Liste des dépendances

Voici la liste des services à installer sur l'OS pour que le projet puisse fonctionner correctement :
- composer


Commandes utilisées en vrac : 

```BASH
# Installation de composer
apt-get install composer

# Correction de l'installation de composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php --install-dir /usr/bin --filename composer
sudo php composer-setup.php --install-dir /usr/bin --filename composer
php -r "unlink('composer-setup.php');"

# Correction de la configuration de php
sudo apt-get update && apt-get upgrade
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php8.0

# Installation des dépendances
composer update
sudo apt-get install php-curl
sudo apt install php-xml
composer update
sudo apt-get install php-mbstring 
composer update

# Lancement du serveur
php artisan serve
```
