# Liste des dépendances

Voici la liste des services à installer sur l'OS pour que le projet puisse fonctionner correctement :
- python 3
- php
- composer

Commandes utilisées en vrac : 

# Installation de composer

## Linux
```SH
apt install composer
```

## MacOS
```SH
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer self-update
```

# Correction de l'installation de composer

## Linux
```SH
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php --install-dir /usr/bin --filename composer
php -r "unlink('composer-setup.php');"
```

# Correction de la configuration de php

```SH
apt install software-properties-common
add-apt-repository ppa:ondrej/php
apt update
apt install php8.0
```

# Installation des dépendances

```SH
apt install php-curl php-xml php-dom php-mbstring 
composer update
```
# Installation de SASS (pour SCSS)

## Linux
```SH
sudo apt-get install sass
```

## MacOS
```SH
brew install sass/sass/sass
```

# Création du projet

```SH
composer create-project laravel/laravel <project_name>
```

# Lancement du serveur

```SH
php artisan serve
```
