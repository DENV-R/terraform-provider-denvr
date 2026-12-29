# Historique des versions

Les versions suivent `MAJEUR.MINEUR.CORRECTIF`. Une version publiée ne se réécrit jamais :
un correctif donne une nouvelle version.

## 0.4.1 — 29 décembre 2026

- Textes : le préfixe des jetons d'API est `dnvr_` (la documentation et les exemples disaient `dvr_`) ; libellés des attributs relus (plus de majuscule accentuée, « conformité » écrit en toutes lettres). Aucun changement de comportement ni de schéma.

## 0.4.0 — 9 décembre 2026

- Vente par site : `denvr_bucket` et `denvr_espace` acceptent `site` (le code d'un site DENV-R en service, ex. `NAN-C01`) ; absent, la console prend le site en service pour cette famille. Un site en cours d'ouverture, inconnu ou qui ne porte pas la fonction est refusé en clair (`400 site_indisponible`). L'attribut se lit sur tout espace ; vide pour un espace créé avant ce choix. Changer de site remplace la ressource.
- Chaîne de publication : briques GitHub montées en versions Node 24 (checkout 7.0.1, setup-go 7.1.0, import-gpg 7.1.0, goreleaser-action 7.3.0), toujours épinglées par commit.
- Documentation : le provider est éprouvé avec OpenTofu (section « OpenTofu » du README).

## 0.3.0 — 8 décembre 2026

- `denvr_machine` : `terraform destroy` détruit réellement la machine et ses disques sur le socle (DELETE /api/v1/espaces/{id}/machines/{machine_id}/), la facturation s'arrête à l'heure ; une machine déjà retirée ne fait pas échouer la destruction.
- Le compte a des plafonds (machines, vCPU, mémoire, disque) : une création au-delà est refusée en clair par la console.

## 0.2.2 — 14 octobre 2026

- Facturation à l'heure dite dans les schémas et la documentation : un espace et une machine
  sont facturés pour les heures existées, heure commencée due, sur la facture du mois suivant.

## 0.2.1 — 14 octobre 2026

- Textes de facturation alignés sur ce que la console facture réellement.

## 0.2.0 — 14 octobre 2026

- Le socle de calcul mutualisé DENV-R en trois ressources : `denvr_espace` (réseau privé et
  cluster Kubernetes de trois nœuds, ou réseau seul), `denvr_machine` (machine virtuelle nue
  Debian, Ubuntu ou Alpine) et `denvr_redirections` (liste complète des ports publiés).
- `terraform destroy` d'un espace demande la fermeture à l'équipe ; le provider ne détruit rien
  sur le socle.
- Parité avec la console et l'API : mêmes règles, mêmes refus, mêmes raisons.

## 0.1.0 — 6 octobre 2026

- Première publication sur le registre HashiCorp et sur le registre DENV-R.
- Quatre ressources de stockage : `denvr_bucket`, `denvr_credential`, `denvr_cloud`, `denvr_policy`.
- Mode « immuabilité gérée par l'application » sur `denvr_bucket` (Object Lock sans rétention par
  défaut, pour Veeam et consorts).
- Releases signées par GoReleaser à chaque tag `vX.Y.Z`.
