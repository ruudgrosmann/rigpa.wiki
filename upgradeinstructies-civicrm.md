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
  * ssh rigpa306@ams5.siteground.eu -p18765

 # versies
| versie | datum |
|-|-|
| 4.6.37 | aug 2018 |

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
http://civicrm-dev.rigpa.nl, http://civicrm.rigpa.nl of
http://civicrm-nw.rigpa.nl 

## stap 1: ingelogd zijn
Belangrijk! Tijdens de procedure kan het gebeuren dat het lastig of onmogelijk wordt om opnieuw in te loggen in CiviCRM. Zorg daarom dat gedurende de procedure een scherm blijft openstaan waarmee de laatste stap kan worden gedaan, die via de browser verloopt.

omg | url
-|-
O | https://civicrm-dev.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
P | https://civicrm.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1
T | https://civicrm-nw.rigpa.nl/wp-admin/admin.php?page=CiviCRM&q=civicrm/upgrade&reset=1

Laat dit scherm in de browser openstaan. 
