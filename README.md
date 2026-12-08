# TicketDesk
API de gestion de tickets techniques (projet pédagogique, données fictives).
## Lancer les tests

E1 : l'événement est le push sur main (ligne on: du fichier), la machine est un runner ubuntu-latest fourni par GitHub, et la durée s'affiche à côté de l'exécution.
E2 : permissions: contents: read donne au workflow le minimum (lecture du code). Avec des droits plus larges, un script malveillant ou une dépendance compromise pourrait modifier ton dépôt ou lire des secrets.