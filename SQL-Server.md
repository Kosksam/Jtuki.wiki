## Microsoft SQL Server Standard
Järjestelmään lisättiin Windows 2022-palvelin, johon asennettiin SQL Server Standard 2019. Asennushakemistot ilmenevät seuraavasta taulokosta:

Hakemisto
'C:\\'Program Files\Microsoft SQL Server\MSQL15.MSQLSERVER\MSQL\Data' SQL Server Datahakemisto
'C:\\'Program Files\Microsoft SQL Server\MSQL15.MSQLSERVER\MSQL\Backup' SQL Server varmistukset
'C:\\'Program Files\Microsoft SQL Server\MSQL15.MSQLSERVER\MSQL\Log' SQL Server Lokitiedostot
'C:\\'Program Files\Microsoft SQL Server\MSAS15.MSQLSERVER\OLAP\Data' Analysis Service datahakemisto
'C:\\'Program Files\Microsoft SQL Server\MSAS15\OLAP\Backup' Analysis Service varmistukset

SQL Server -palveluita varten luotiin AD ;n hakemistopalveluun seuraavat käyttäjätunukset, joiden salasana on Q2werty

* SQL Agent
* SQL Analysis Service
* SQL Integration Service
* SQL Reporting Service
* SQL Server Service

Named Pipes otettiin käyttöön. Koneelle Määriteltiin kiinteä IP-osoite 192.168.192.55. Palvelin käyttää TCP-oletusporttia ' 1433 ' ja palomuuriin lisättiin sisääntulevan liikenteen sääntö 'SQL Server', joka salliin liikenteen kaikista lähiverkon ' 192.168.192.0/24 ' osoitteista. 

Palvelimen uudelleenasennus voidaan tehdä [Konfiguraation tiedoston avulla.](https://github.com/Kosksam/Jtuki/commit/7b835d3c1523853f1101bad12fe1b41fcc2d5332)
