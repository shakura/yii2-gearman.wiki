#####1. add the following piece of code into the <root>/composer.json (doesn't the subfolder)
`{
    "require": {
       "shakura/yii2-gearman": "dev-master"
    }
}`

Notice: if you install fail through composer you can direct download the source code into <root>/vender/ subfolder make sure the structure like this:
```
[root@xxxx shakura]# tree
.
-- yii2-gearman
    |-- Application.php
    |-- BootstrapInterface.php
    |-- Client.php
    ...
```
#####2. about the gearman config just fill into common/config/main.php, it doesn't need withe to other module's config

#####3. create a new job on common/jobs

#####4. create a client in any web or console controller

#####5. the steps to run 
  + use `gearmand -d` to start gearman server
  + use `./yii gearman/start 1` to register function
  + exec your test function to call the job