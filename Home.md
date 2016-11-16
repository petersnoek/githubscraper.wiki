Hoe heb ik dit project gemaakt?

#Voorbereiding
- open een terminal/console/dosbox
- voer het commando in: `composer about`
- als je nu informatie ziet over het programma composer is je voorbereiding klaar; als je een foutmelding krijg is composer niet goed geinstalleerd. Download en installeer dan Composer [https://getcomposer.org/doc/00-intro.md#installation-windows] - volg de stappen bij "installation - windows", sluit daarna je dosbox, herstart je computer, open een nieuwe dosbox, en probeer nogmaals het bovenstaande composer commando.

#Stappen om Blade te laten werken
- maak een nieuwe repository
- clone repository to a local folder (je krijgt nu een nieuwe lege map, hierin komt je project)
- google naar "laravel blade standalone" en vind (PhiloNL/Laravel-Blade)[https://github.com/PhiloNL/Laravel-Blade]
- maak een nieuw bestand "composer.json" en zet daar het volgende in:  
`
    {  
        "require": {  
            "philo/laravel-blade": "3.*"  
        }  
    }  
`
- je hebt nu een nieuw mapje "vendor" gekregen met composer, doctrine, illuminate, paragonie, philo, psr, symfony en autoload.php
- je hebt nu ook een composer.lock file gekregen met daarin de versies die door composer zijn binnengehaald.
- maak in je projectmap nieuwe directories `cache` en `views`
- als je op een mac of linux machine werkt, moet je de map cache de juiste rechten geven via de terminal: `chmod 777 cache`
- maak in je views map een nieuw bestand `index.blade.php` en maak hier een heel eenvoudige html pagina met "hallo wereld" bericht, ongeveer zo:

```
<!doctype html>
<html>
<head>
    <title>Hello World</title>
</head>
<body>
    <h1>Hallo blije wereld.</h1>

</body>
</html>
```

- maak een index.php en geef dit de volgende inhoud:

```
    require 'vendor/autoload.php';
    
    use Philo\Blade\Blade;
    
    $views = __DIR__ . '/views';
    $cache = __DIR__ . '/cache';
    
    $blade = new Blade($views, $cache);
    echo $blade->view()->make('index')->render();
```

# Stappen om een stukje HTML code te downloaden met Curl
- wijzig de inhoud van `views/index.blade.php` naar 
```
{{ $html }}
```
- wijzig de inhoud van `index.php` naar:
```
<?php

require 'vendor/autoload.php';
use Philo\Blade\Blade;
$views = __DIR__ . '/views';
$cache = __DIR__ . '/cache';
$blade = new Blade($views, $cache);

// load an html page
$url = "https://github.com/petersnoek";
$curl = curl_init($url);
curl_setopt($curl, CURLOPT_RETURNTRANSFER, TRUE);
$html = curl_exec($curl);

echo $blade->view()->make('index')->with('html', $html)->render();
```