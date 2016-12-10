## Setup

First, clone this repo and install all dependencies using *Composer*:

```bash
composer install
```

Next, create new instance of Moonwalker client:
```php
<?php
use x1unix\Moomwalker;

$domain = 'mydomain.com'; // Domain name of your validated site where player is working
$client = new Moonwalker\Client($domain);

?>
```

## Get Movie Info
To identify movies, we use Kinopoisk ID.

```php
<?php

$movie = $client->getMovieByKinopoiskId(770);

var_dump($movie);

?>
```


