Commit -> push GitHub -> GitHub Actions (tests) -> [staging] -> [production]

Étape	Automatisée aujourd'hui ?	Outil ou séance où on l'ajoutera
Commit et push	Non, je le fais à la main	Git (déjà utilisé)
Lint (style, syntaxe)	Non, pas encore	ShellCheck, ajouté au TP 2
Tests unitaires	Oui, à chaque push	GitHub Actions (mon ci.yml)
Build d'une image	Non	Docker, séance 04
Scan de sécurité	Non	DevSecOps, séance 08
Déploiement staging / prod	Non	Séance 07 (déploiement et rollback)
Supervision	Non	Séance 09 (observabilité)
