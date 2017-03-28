**Zweck**: Kyélà nativ (ohne Docker und ohne Root) auf einem Uberspace installieren.

# Voraussetzungen
Lauffäiges PHP, MySQL und Apache. Gibt es bei Uberspace alles.

# Automatische Installation
Das ganze in ein Script gepackt. Das bei Bedarf als automatische Installation durch läuft.
```
curl -o curl -LsS https://gist.githubusercontent.com/NoodleBB/17b33f8e38ee80d967af7218b680a100/raw/5ffd6ac72d81fc6d5b5c7a637093670940069475/install_kyela.sh
chmod +x install_kyela.sh
# Ggfs. Port am Ende anpassen
./install_kyela.sh
```

# Manuelle Installation
## Basis Installation
Wechsel ins Heimverzeichnis. Composer and Symfony installieren.
```
cd ~
curl -LsS https://getcomposer.org/installer | php -- --install-dir=$HOME/bin --filename=composer
curl -LsS https://symfony.com/installer -o $HOME/bin/symfony && chmod a+x $HOME/bin/symfony
```

Neues Symphony Projekt für Kyélà erstellen. Zum App Verzeichnis wechseln und "_web components_" der Konfig hinzufügen.
```
symfony new kyela 2.8
cd kyela
sed -i -e "s#\"config\": {#\"config\": {\n\t\"component-dir\"\: \"web\/components\",#" $HOME/kylea/composer.json
```

Laden und installieren des Kyélà Bundle
```
composer require "abienvenu/kyela dev-master"
```

Der `AppKernel.php` das Bundle und die Abhängigkeiten hinzufügen.
```
sed -i -e "s#new AppBundle\\\AppBundle(),#new Symfony\\\Bundle\\\AsseticBundle\\\AsseticBundle(),\n\ \ \ \ \ \ \ \ \ \ \ \ new Abienvenu\\\KyelaBundle\\\KyelaBundle(),\n\ \ \ \ \ \ \ \ \ \ \ \ new AppBundle\\\AppBundle(),#" app/AppKernel.php
```

Die Route der `app/config/routing.yml` hinzufügen
```
cat <<__EOF__ >> app/config/routing.yml
kyela:
    resource: "@KyelaBundle/Resources/config/routing.yml"
    prefix: /kyela
__EOF__
```

Die Bundle Config der App Config hinzufügen `app/config/config.yml`
```
sed -i -e "s#imports:#imports:\n\ \ \ \ - { resource: "@KyelaBundle/Resources/config/config.yml" }#" app/config/config.yml
```

Kyela den Bundels die "_assetic_" verwenden hinzufügen `app/config/config.yml`
```
cat <<__EOF__ >> app/config/config.yml

## Kyela Bundles
assetic:
    bundles:        [ 'KyelaBundle' ]
    filters:
        cssrewrite: ~
__EOF__
```

Die Assets dumpen
```
app/console assetic:dump
```

Die Verbindungsdaten für die MySQL Datenbank eintragen `app/config/parameters.yml`
```
eval $(grep -A 5 "\[client\]" ~/.my.cnf | grep "^port=") && eval $(grep -A 5 "\[client\]" ~/.my.cnf | grep "^user=") && eval $(grep -A 5 "\[client\]" ~/.my.cnf | grep "^password=") && sed -i -e "s#database_port: null#database_port: ${port}#" -e "s#database_name: symfony#database_name: ${user}_kyela#" -e "s#database_user: root#database_user: ${user}#" -e "s#database_password: null#database_password: ${password}#" app/config/parameters.yml
```

Erzeuge Datenbank
```
app/console doctrine:database:create
```

## Beispiel Laden
Fixtures stehen mit den geladenen Beispielen (Konzert und Picknick) zur Verfügung.

Installiere das DoctrineFixturesBundle
```
composer require "doctrine/doctrine-fixtures-bundle ^2.2"
```

Registriere das Bundle
```
sed -i -e "s#new AppBundle\\\AppBundle(),#new Doctrine\\\Bundle\\\FixturesBundle\\\DoctrineFixturesBundle(),\n\ \ \ \ \ \ \ \ \ \ \ \ new AppBundle\\\AppBundle(),#" app/AppKernel.php
```

Lade die Fixtures
```
php app/console doctrine:schema:create
php app/console doctrine:fixtures:load --append
```

## Kyélà starten
Starte den App Server
```
php app/console server:start
```

# Steuere Kyélà
Stoppe den App Server
```
php app/console server:stop
```

Starte den App Server horche auf einem anderen Port
```
php app/console server:start 127.0.0.1:61234
```

Stoppe den App Server der auf dem anderen Port horcht
```
php app/console server:stop 127.0.0.1:61234
```

# Uninstall Kyélà
Stoppe App Server, dann lösche Datenbank. Lösche App Verzeichnis. Entferne symphony und composer.
```
cd ~/kyela/ && app/console doctrine:database:drop --force
cd ~ && rm -rf kyela/
rm ~/bin/symfony
rm ~/bin/composer
```

-----
Fortsetzung folgt...