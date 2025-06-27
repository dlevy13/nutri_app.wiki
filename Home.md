**# Welcome to the nutri_app wiki!**

![](https://github.com/dlevy13/nutri_app/blob/main/web/icons/Icon-192.png)

L'objectif de l'appli est de contrôler l'adéquation entre les besoins alimentaires et la consommation mesurés en termes de calories, protéines, lipides et glucides. Les besoins initiaux sont calculés en fonction de quelques critères puis varient chaque jour selon la phase d'entraînement programmé.

L'utilisateur renseigne les aliments consommés à chaque repas, l'appli récupère la composition en macro-nutriments pour faire ensuite les calculs. L'appli s'appuie 
- sur une base d'aliments de l'ANSES (Agence nationale de sécurité sanitaire de l'alimentation, de l'environnement et du travail) qui décrit la composition de chaque aliment de base ;
- sur l'interrogation d'une API qui recherche les aliments par nom (ou marque)
- sur une base d'aliments utilisateur s'il crée des aliments ou des repas type

L'appli est construite en Flutter pour un déploiement sur plusieurs types de terminaux : web, mobile, tablette
