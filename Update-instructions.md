To update the installation of Scorecard on a server perform the following steps. This instructions are written for a linux server environment. They assume that you have opened a shell at the root directoy of symfony. It also assumes that your installation is a git working copy.

### pull new changes
```
git pull origin master
```

### update database schema

This is only necessary when you changed the database schema. I recommend doing a backup of the database before updating the schema, e.g. using mysqldump.

```
php app/console doctrine:schema:update --force
``` 

### delete cache
```
php app/console cache:clear --env=prod
```
This fails sometimes. Alternativly you can delete the cache manually
```
sudo rm -rf app/cache/*
```

### change permissions on log and cache

This depends on your ACL settings. One strategy is

```
sudo chmod -R 777 app/cache
sudo chmod -R 777 app/logs
```

### install assets
```
php app/console assets:install
php app/console assetic:dump
```

### disable debug mode

I am sure there is a more "Symfony" like way to do this but until I found it you have to use
```
rm web/app_dev.php
```