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

### Opzetten https op aws loadbalancers met certbot
Voor het opzetten van https op de aws loadbalancers zijn er een aantal stappen nodig.

1. Als eerste moet er een ec2 instance zijn waarop certbot kan runnen (In de huidige situatie zijn er voor zowel production als voor staging al ec2 instances voorzien)

![Certbot instances](../images/Certbot_instances.png)

2. Zorg dat er aan de instance waarmee je verbinding wilt maken een ssh keypair hangt. Dit kun je aanpassen of toevoegen zoals uitgelegd in deze aws tutorial: [Add or replace a public key on your Linux instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/replacing-key-pair.html). Het huidige keypair kan aangevraagd worden aan Pjotr Brunain via: [pjotr.brunain@student.odisee.be](mailto:pjotr.brunain@student.odisee.be).

3. Zorg dat de instance van de environment die je wilt vernieuwen aanstaat en noteer het PRIVAAT ip adres van deze instance.

![Privaat IP adres](../images/Private_Ip_Address.png)

4. Hierna ga je naar de Target Groups tab waar je de specifieke target group waarvan je het certificaat wilt verniewen / wilt aanmaken aanklikt.

![Target group location](../images/TG_Location.png)
![Target group selection](../images/TG_Selection.png)

5. In dit paneel ga je eventuele registered targets deregisteren, en de ec2 instance waarvan we het privaat ip adres hierboven bijgehouden hebben registeren.

![Target group panel](../images/TG_Panel.png)
![Target group register panel](../images/TG_Register_Panel.png)

6. Maak verbinding met de juiste ec2 instance via ssh en run volgende commando's om een nieuw certificaat te genereren of te vernieuwen en te importeren in aws acm:
```sh
sudo /opt/certbot/bin/certbot certonly --apache -d <Gewenste url>
sudo aws acm import-certificate --certificate fileb:///etc/letsencrypt/live/<Gewenste url>/cert.pem --certificate-chain fileb:///etc/letsencrypt/live/<Gewenste url>/fullchain.pem --private-kay fileb:///etc/letsencrypt/live/<Gewenste url>/privkey.pem
```

7. Na vorige stap kan de ec2 instance afgesloten worden
8. Deregister de ec2 instance van de Target group waar we hem daarnet aan toegevoegd hebben.
9. Ga naar de loadbalancers en selecteer de correcte loadbalancer.

![alt text](../images/LB_Location.png)
![alt text](../images/LB_Selection.png)

10. Selecteer de https listener.

![alt text](../images/LB_Listeners.png)

11. Klik op de certificates tab op de change default knop.

![alt text](../images/LB_Certificates.png)

12. Selecteer het juist aangemaakte certificaat en save as default.