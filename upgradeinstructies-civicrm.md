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

