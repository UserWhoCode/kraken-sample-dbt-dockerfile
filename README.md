# kraken-sample-dbt

Exemple de job **dbt** pour Kraken. Type détecté : `dbt` (`dbt_project.yml` à la racine).

Le projet charge `seeds/stations.csv` (stations de vélos), construit `station_status` (statut et taux de remplissage par station) et teste les colonnes clés. L'adapter est **DuckDB** ; `profiles.yml` est dans le dépôt, et l'image définit `DBT_PROFILES_DIR`.

## Lancer en local

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
DBT_PROFILES_DIR=. .venv/bin/dbt build
```

Attendu : seed, modèles et tests en `PASS`.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.
