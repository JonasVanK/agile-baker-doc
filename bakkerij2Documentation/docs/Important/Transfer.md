# Overdracht
## Huidige situatie
De omgeving is gehost op AWS Europa(Paris). Voor een eventueel gebruiker kan men aan de IT dienst vragen om deze voor hen aan te maken. Als men deze gebruiker toevoegd aan de groep “normale_user_group” dan zou deze de nodig rechten moeten hebben om de infrastructuur opstelling aan te kunnen passen.

## Opbouw project
Het project bestaat uit 2 docker containers, 1 voor frontend en een voor backend. Hiernaast is er ook nog een database. 

Bij het builden van de backend container moet de url van frontend worden mee gegeven en de gegevens van de databank. Op dit moment staan er 2 werkende omgevingen online, de eerste is staging(https://bakkerij.staging.vzwkompas.be/) en de tweede is production(https://bakkerij.vzwkompas.be/).

Deze 2 omgevingen hebben elk een configuratie bestand(tfstate) maar er is ook een overkoepelend configuratie bestand wat mogelijk maakt om eventueel nog een extra omgeving toe te voegen. Deze 3 bestanden kan men terug vinden in de S3-bucket “vzw-kompas-tfstate” in de respectievelijk folder staging, production of general.

![schema](../images/schema.png)

## Verwijderen
Om een omgeving te verwijderen moet men terraform installeren end het volgend bestand aan maken “main.tf”.
```hcl
terraform { 
backend "s3" {
    bucket  = "vzw-kompas-tfstate"
    key     = "***/terraform.tfstate" #verander de *** naar de correcte folder naam 
    region  = "eu-west-3"
    encrypt = true
  }
}
```
Om de omgeving te verwijderen zal er ook een access key nodig zijn. Deze zal de IT-dienst moeten aan maken want de gewone gebruiker kan deze niet aanmaken. 
Access key aanmaken:
-	Ga naar IAM 
-	Users
-	Selecteer de gebruiker waar men een access key voor wilt
-	Ga naar tab Security credentials
-	Create access key
-	Kies voor de optie “local code”
-	Accepteer de recommendation 
-	Download het CSV bestand

Voor het effectief verwijderen van een omgeving zal men een terminal moeten open doen en naar folder gaan waar de main.tf staat. Ten tweede moet het volgende command worden uit gevoerd.
```hcl
```

## Deployment

### Opzetten HTTPS op AWS Load Balancers met Certbot
Volg de onderstaande stappen om HTTPS op de AWS load balancers in te stellen:

1. Zorg ervoor dat er een EC2-instance beschikbaar is waarop Certbot kan draaien. (In de huidige situatie zijn er al EC2-instances voorzien voor zowel productie als staging.)

![Certbot instances](../images/Certbot_instances.png)

2. Zorg ervoor dat er een SSH-keypair aan de EC2-instance is gekoppeld waarmee je verbinding wilt maken. Pas het keypair aan of voeg het toe volgens de instructies in de AWS-tutorial: [Add or replace a public key on your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html). Het huidige keypair kan aangevraagd worden bij Pjotr Brunain via: [pjotr.brunain@student.odisee.be](mailto:pjotr.brunain@student.odisee.be).

3. Zorg ervoor dat de EC2-instance van de gewenste omgeving actief is en noteer het privé-IP-adres van deze instance.

![Privaat IP adres](../images/Private_Ip_Address.png)

4. Navigeer naar de Target Groups tab in de AWS-console en selecteer de specifieke target group waarvoor je het certificaat wilt vernieuwen of aanmaken.

![Target group location](../images/TG_Location.png)
![Target group selection](../images/TG_Selection.png)

5. Deregistreer de bestaande geregistreerde targets in deze target group en registreer de EC2-instance met het eerder genoteerde privé-IP-adres.

![Target group panel](../images/TG_Panel.png)
![Target group register panel](../images/TG_Register_Panel.png)

6. Maak verbinding met de juiste EC2-instance via SSH en voer de volgende commando’s uit om een nieuw certificaat te genereren of te vernieuwen, en dit certificaat in AWS ACM te importeren:
```sh
sudo /opt/certbot/bin/certbot certonly --apache -d <Gewenste url>
sudo aws acm import-certificate --certificate fileb:///etc/letsencrypt/live/<Gewenste url>/cert.pem --certificate-chain fileb:///etc/letsencrypt/live/<Gewenste url>/fullchain.pem --private-kay fileb:///etc/letsencrypt/live/<Gewenste url>/privkey.pem
```

7. Sluit de EC2-instance af zodra het certificaat is vernieuwd of aangemaakt.
8. Deregistreer de EC2-instance van de target group waaraan deze zojuist werd toegevoegd.
9. Navigeer naar de load balancers en selecteer de juiste load balancer.

![alt text](../images/LB_Location.png)
![alt text](../images/LB_Selection.png)

10. Selecteer de HTTPS Listener.

![alt text](../images/LB_Listeners.png)

11. Klik op de Certificates tab en selecteer de Change Default knop.

![alt text](../images/LB_Certificates.png)

12. Selecteer het juiste certificaat dat je zojuist hebt aangemaakt en stel dit in als standaard.