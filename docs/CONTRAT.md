# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (type S), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (nom nettoyé par `secure_filename`) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "<uuid4>",
  "bucket": "uploads",
  "key": "<job_id>/<filename>",
  "submitted_at": "<date ISO 8601 UTC>"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API, puis worker | clé de partition |
| `status` | S | API, puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API, puis worker | nom du fichier |
| `submitted_at` | S | API | date de dépôt, ISO 8601 UTC |
| `processed_at` | S | Worker | date de traitement, si `DONE` |
| `lines` | N | Worker | nombre de lignes, si `DONE` |
| `words` | N | Worker | nombre de mots, si `DONE` |
| `bytes` | N | Worker | taille en octets, si `DONE` |
| `sha256` | S | Worker | empreinte hexadécimale, si `DONE` |
| `error` | S | Worker | cause de l'échec, si `FAILED` (contient « introuvable » si le fichier est absent) |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file`, 10 Mo max | `202 {"job_id": "…"}` · `400 {"error": "…"}` si fichier manquant |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB en JSON · `404 {"error": "…"}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "…"}` · `503 {"status": "error"}` si Floci est injoignable |
| `GET /metrics` | — | `200`, format texte Prometheus |

Ordre imposé dans `POST /upload` : S3, puis DynamoDB (`PENDING`), puis SQS, puis réponse `202`.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | écrire l'item `DONE`, puis `delete_message`, puis incrémenter `jobs_processed_total` |
| Fichier S3 absent | erreur définitive : écrire l'item `FAILED` avec `error`, puis `delete_message`, puis incrémenter `jobs_failed_total` |
| Message illisible (ou toute autre exception) | `change_message_visibility(VisibilityTimeout=0)` pour un nouvel essai immédiat, puis incrémenter `jobs_failed_total` ; après 3 essais, le message part dans `jobs-dlq` |

Le worker ne doit jamais planter à cause d'un message.

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000` (`/metrics`) | `uploads_total` (Counter) · `http_requests_total{route,code}` (Counter) · `upload_bytes` (Histogram) |
| Worker | `9100` (`/metrics`) | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | pas de défaut dans le code ; `http://floci:4566` fourni par compose et la stack |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` (la DLQ s'appelle `<QUEUE_NAME>-dlq`) |
| `TABLE_NAME` | `results` |
| `SECRETS_DIR` | `/run/secrets` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API) | `dev` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | `test` en compose ; absentes en Swarm (Docker secrets) |

**Secrets** : `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>`. Si le fichier
est absent, repli sur les variables `AWS_ACCESS_KEY_ID` et `AWS_SECRET_ACCESS_KEY` (cas de compose).