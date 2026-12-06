# Agents

Les agents suivent les consignes de `CLAUDE.md`.

## Preuves d'étape obligatoires

Une étape de parcours métier n'est comptée que si elle a trois preuves matérielles, reliées depuis la page de suivi. Le seul décompte annoncé est « jouées avec preuves ».

1. La vidéo et la trace Playwright de l'étape jouée à l'écran du rôle, avec un sous-titre incrusté indiquant le parcours, l'étape, le rôle et ce qui est vérifié. Seule la dernière vidéo de chaque étape est conservée : chaque nouveau passage remplace l'ancien.
2. Le lien vers l'exécution de l'intégration continue et le nom du test.
3. La ligne horodatée en base dans le dossier de démonstration.

Les artefacts d'intégration continue des preuves ont une conservation courte (7 jours). Ce contrôle est informatif : il ne doit jamais ralentir ni bloquer l'implémentation des parcours. Si l'enregistrement des preuves venait à ralentir l'implémentation, il est suspendu.

Chaque parcours affiche sur la page de suivi sa vidéo de preuve sous-titrée, sans voix, mise à jour automatiquement, avec un carton « Fait / Reste à faire ».

Les vidéos de démonstration commentées à voix haute, et le montage destiné au client (un fichier par parcours, avec sous-titres et carton final, sans identifiants internes), ne se font que sur demande expresse.
