To display debug messages in Frontend and Backend you need to edit the includes/config.inc file and enable debugging here by changing :
`define("DEBUGGING", true);`  to  `define("DEBUGGING", false);`

![Screen Shot 2021-03-01 at 08 04 18](https://user-images.githubusercontent.com/1982011/109448886-ab63ad80-7a79-11eb-859b-b7e2c8ce29b0.png)

```
<?php
    define("DB_NAME", 'databasename');
    define("DB_USER", 'databaseuser');
    define("DB_PASSWORD", 'databasepassword');
    define("DB_HOST", 'localhost');
    define("DB_PORT", '3306');
    define("SYS_URL", 'https://yourdomain.tld');
    define("DEBUGGING", true);
    define("DEFAULT_LOCALE", 'en_us');
    define("LICENCE_KEY", 'somelicensekeycanbeinsertedhere');
    ?>
```
![Screen Shot 2021-03-01 at 08 06 30](https://user-images.githubusercontent.com/1982011/109448887-ac94da80-7a79-11eb-9a25-9654d3fe8e0c.png)

## Issue
https://github.com/T3Social/T3Social-Community/issues/101