Hoe heb ik dit project gemaakt?

#Voorbereiding
- open een terminal/console/dosbox
- voer het commando in: `composer about`
- als je nu informatie ziet over het programma composer is je voorbereiding klaar; als je een foutmelding krijg is composer niet goed geinstalleerd. Download en installeer dan Composer [www.getcomposer.org], sluit je dosbox en probeer nogmaals het bovenstaande composer commando.

#Stappen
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