CONTRIBUER À BDPM-DATABASE

Merci pour votre intérêt ! Les corrections et les idées sont les bienvenues.

1. Signaler un problème
Ouvrez une issue en décrivant le résultat attendu, le résultat obtenu
et les étapes pour le reproduire.

2. Installer le projet
''' bash
   git clone https://github.com/<votre-compte>/bdpm-database
   cd bdpm-database
   pip install -r requirements.txt pytest flake8
   python database.py
'''

3. Proposer une modification
- Forkez le dépôt et créez une branche : git switch -c ma-modification
- Faites des changements ciblés et ajoutez un test si nécessaire.
- Vérifiez le code : python -m pytest puis flake8 .
- Ouvrez une pull request vers main en expliquant le changement.

1. Données
Les données proviennent de la Base de Données Publique des Médicaments.
Ne modifiez pas à la main les fichiers du dossier data/.