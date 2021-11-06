# inleiding
De site en civicrm draaien op een server die gehost wordt door siteground.
Om daar veranderingen gedaan te krijgen kan je dat hetzij via de browser-interfaces
doen, of via ssh in een terminal.

# siteground
| | waarde |
| -- | ----- |
| Host | https://ua.siteground.com/login.htm |
| account | rigpa306 |
| pwd | onveranderd laten mala |

# ssh
Om _ssh_ te kunnen gebruiken moet je wel in siteground de public key van 
je computer doorgeven:

* Log in op de siteground-site
* tabje 'my accounts'
* linksboven knop 'go to cpanel'
* onderdeel 'Advanced', 'ssh access'
* vul public key in. SSH is nu mogelijk via port 18765 met
  * (was ssh rigpa306@ams5.siteground.eu -p18765)
  * ssh -p18765 u221-wa9sagacmxh4@ams5.siteground.eu 

 # versies
| versie | datum |
|-|-|
| 4.6.37 | aug 2018 |
| 5.43 | nov 2021 |

Nieuwe versies kunnen worden opgehaald op [de site van civicrm](https://civicrm.org/download)

# draaiboek voor ssh

Het originele draaiboek is te vinden in dit documentje van Martijn:
https://docs.google.com/document/d/1QGOWpWAF5zQqYfeT7osO3ckei1twVQDI3QFOQGYX1z4/edit?usp=sharing

De essentie van de upgrade is dat er een zipbestand met de nieuwe versie van civicrm wordt neegezet op de server. Daarnaast moeten ook de goede internationalization files voor Nederland worden neergezet.

## aanpassingen server
Aanpassingen worden gedaan door met ftp of met ssh in combinatie met ftp/scp de instructies uit te voeren. In directory public_html staat directory

* civicrm-dev voor de dev-omgeving
* civicrm-nw voor de test1-omgeving
* civicrm voor de live-omgeving

De upgrade moet in het juiste directory worden uitgevoerd.

De onderstaande instructies zijn gebaseerd op gebruik van ssh en scp. Het juiste directory wordt in onderstaande instructies door systeemvariabele env weergegeven. Set ze in je shell als je de commando's rechtstreeks wil gebruiken.

omg | env
-|-
O | export env=civicrm-dev
T | export env=civicrm-nw
P | export env=civicrm

De site is hier te benaderen:
* http://civicrm-dev.rigpa.nl, http://civicrm.rigpa.nl of
* http://civicrm-nw.rigpa.nl 

## stap 1: ingelogd zijn
Belangrijk! Tijdens de procedure kan het gebeuren dat het lastig of onmogelijk wordt om opnieuw in te loggen in CiviCRM. Zorg daarom dat gedurende de procedure een scherm blijft openstaan waarmee de laatste stap kan worden gedaan, die via de browser verloopt.

omg | url
-|-
O | https://civicrm-dev.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
P | https://civicrm.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
T | https://civicrm-nw.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1

Laat dit scherm in de browser openstaan. 

## stap 2: gebruikers
Zorg dat er niemand aan het werk is in CiviCRM en/of vraag iedereen uit te loggen. Je kan deze upgrade ook heel vroeg in de ochtend doen zodat je zeker weet dat niemand aan het werk is. (hoewel je dit nooit zeker weet natuurlijk; never assume ;-)

## stap 3: downloads en voorbereiding

Download twee bestanden van de juiste versie via https://civicrm.org/download

* CiviCRM x for Wordpress
* CiviCRM x localization files

De localization files staan in een tar.gz-bestand. Het bevat veel meer dan nodig is. Bovendien staat op de server gunzip niet. Maak lokaal een zip- of tarbestand van de benodigde files als volgt:

* Pak het tar.gz-bestand uit
  * de uitgepakte boom bevat de directory's l10n en sql. Ga de directory's in en verwijder alle bestanden in directory's die niet betrekking hebben op de locale van NL.
    * cd civicrm/sql
    * mkdir ../tmp; mv \*NL\* ../tmp; rm -r \*; mv ../tmp/\* .; rmdir ../tmp
    * cd ../l10n
    * mkdir ../tmp; mv \*NL\* ../tmp; rm -r \*; mv ../tmp/\* .; rmdir ../tmp
    * cd ../..
    * maak een zipbestand van de boom. Dat is dus vanaf het niveau civicrm.
      * tar cvf civiloc.tar civicrm
* Zet vervolgens met scp het wordpress-bestand en de aangepast localization-zip met ftp op de goede server, in het plugins-directory
  * scp -P 18765 civiloc.tar civicrm-4.6.37-wordpress.zip rigpa306@ams5.siteground.eu:public_html/$env/wp-content/plugins
  * scp -P 18765 civiloc.tar civicrm-4.6.37-wordpress.zip u221-wa9sagacmxh4@ams5.siteground.eu:www/$env.rigpa.nl/public_html/wp-content/plugins

## stap 4: database backuppen

Het is niet altijd nodig om deze stap daadwerkelijk uit te voeren. Schat het afbreukrisico in. Toch backuppen? Lees verder.
Zorg dat je bent ingelogd op de site _https://ua.siteground.com/login.htm_ Maak een backup van de database via PhpMyAdmin, of via een SSH tunnel en een lokale MySQL? client.

Voor PhpMyAdmin, via cPanel, kopje “Databases” het icoon PhpMyAdmin. Kies naam_database>tabellen>exporteren. Naam database:
* O 	cividev
* P 	civicrm

Via de browser kan maak je lokaal een sql-dump van de databasestructuur en de data erin.

```
mysqldump -u rigpa306_cividev -p rigpa306_civinw > backup.sql
ls -ltr
drwxr-x---  7 rigpa306 nobody       4096 Aug 10 13:39 ./
-rw-r--r--  1 rigpa306 rigpa306    12288 Aug 10 13:39 .wp-config.php.swp
-rw-r--r--  1 rigpa306 rigpa306 57268376 Aug 10 13:39 backup.sql
```

Dat gaat echt SUPERsnel. Dus laat je niet op het verkeerde been zetten. En lokaal een kopie maken:

```
ruud@dechenZ scp -P 18765 rigpa306@ams5.siteground.eu:public_html/civicrm-nw/backup.sql overz 
backup.sql                                    100%   55MB   1.4MB/s   00:38 
ruud@dechenZ  
```

## stap 5: configuratie bewaren
Directory ~/public_html/civicrm(-dev)?/wp-content/plugins/civicrm gaat opnieuw neergezet worden. Er moet een configuratiebestand worden veiliggesteld en in de nieuwe installatie worden teruggezet. Dat heet civicrm/civicrm.settings.php.

Instructie voor ssh:

* ssh rigpa306@ams5.siteground.eu -p18765
* stel variabele env in met
    * export env=civicrm-dev (voor dev) of
    * export env=civicrm (voor live) of
* cd ~/www/$env.rigpa.nl/public_html/wp-content/plugins
* cp civicrm/civicrm.settings.php ~/tmp/settings.bu

## stap 6: oude versie veiligstellen
* geef ~/www/$env.rigpa.nl/public_html/wp-content/plugins/civicrm een backup-naam
    * mv civicrm civicrm.vorig

## stap 7: installeren nieuwe versie
In stap 3 zijn twee archiefbestanden neergezet in directory plugins. Die worden nu geinstalleerd.

* Pak civicrm-VERSIE-wordpress.zip uit in het plugins-directory en zet de in stap 5 gemaakte backup-settingsfile terug in het gecreeerde directory civicrm.
    * unzip civicrm-VERSIE-wordpress.zip
    * mv ~/tmp/settings.bu civicrm/civicrm.settings.php
* Pak de l10n-directory's uit in het civicrm-directory. De bestanden moeten uiteindelijk terecht komen in civicrm/civicrm/l10n en civicrm/civicrm/sql. Door de structuur van het tarbestand/zipbestand moet het dus in het eerste civicrm-directory worden uitgepakt.
    * cd civicrm
    * tar xvf ../civiloc.tar

## stap 8 legen cache.
Verwijder nu alle bestanden en directories die staan in: ~/www/$env.rigpa.nl/public_html/wp-content/plugins/files/civicrm/templates_c , met uitzondering van .htaccess.

## stap 9: uitvoeren upgrade
Als het goed is staat er in de browser een scherm klaar met een button waarmee de daadwerkelijke upgrade wordt uitgevoerd. Zoniet, is te hopen dat je alsnog kan inloggen ;) Het script achter de link zal met name de database gaan aanpassen.

omgeving|url
-|-
Dev|https://civicrm-dev.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
Nw|https://civicrm-nw.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
Live|https://civicrm.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1

Volg de instructies op het scherm en ga via de link die terug gaat naar de CiviCRM? homepage.

## Stap 10: testen
Test CiviCRM of alles nog werkt. (wat?)

Als alles correct werkt: laat zonodig iedereen weten dat ze weer kunnen inloggen. 
