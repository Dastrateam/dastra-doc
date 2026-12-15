# Cas d'usage de l'API

Cette page donne quatre exemples en Python sur les demandes d'exercice de droits : joindre un fichier à une demande, envoyer au demandeur un message avec ce fichier, lister les nouvelles demandes et filtrer sur le nom de l'unité organisationnelle. Les exemples utilisent la bibliothèque `requests` et s'authentifient avec l'en-tête `X-API-Key` (voir [Authentification](authentication.md)).

```sh
pip install requests
```

Tous les exemples partagent ces réglages :

```python
import os
import requests

API_URL = "https://api.dastra.eu"
WORKSPACE_ID = 123  # identifiant de votre espace de travail
HEADERS = {"X-API-Key": "<votre clé privée>"}
```

## 1. Joindre un fichier à une demande

`POST /v1/ws/{workspaceId}/DataSubjectAttachments/{dataSubjectRequestId}`

Le fichier est envoyé en `multipart/form-data`, dans le champ `file`. La réponse contient l'identifiant de la pièce jointe (`id`), utilisé dans l'exemple suivant.

```python
def upload_attachment(request_id, path):
    with open(path, "rb") as f:
        response = requests.post(
            f"{API_URL}/v1/ws/{WORKSPACE_ID}/DataSubjectAttachments/{request_id}",
            headers=HEADERS,
            files={"file": (os.path.basename(path), f, "application/pdf")},
        )
    response.raise_for_status()
    return response.json()

attachment = upload_attachment("<id de la demande>", "export-acces.pdf")
print(attachment["id"], attachment["fileName"])
```

## 2. Envoyer un message avec la pièce jointe

`POST /v1/ws/{workspaceId}/DataSubjectMessages`

Le corps JSON contient l'identifiant de la demande, le texte du message (3 000 caractères au plus) et la liste des pièces jointes (20 au plus). Si la demande a une adresse e-mail, le demandeur est prévenu par e-mail.

```python
def send_message(request_id, text, attachment_ids):
    response = requests.post(
        f"{API_URL}/v1/ws/{WORKSPACE_ID}/DataSubjectMessages",
        headers=HEADERS,
        json={
            "dataSubjectRequestId": request_id,
            "message": text,
            "attachments": [{"id": attachment_id} for attachment_id in attachment_ids],
        },
    )
    response.raise_for_status()
    return response.json()

message = send_message("<id de la demande>", "Bonjour, vous trouverez ci-joint l'export de vos données.", [attachment["id"]])
print(message["id"])
```

## 3. Lister les nouvelles demandes

`GET /v1/ws/{workspaceId}/DataSubjectRequests`

Les filtres se passent en paramètres de requête :

| Paramètre       | Effet                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------- |
| `states`        | État de la demande : `Open`, `IdentityValidation`, `Processing`, `Active`, `Closed`. Répétable. |
| `purposes`      | Type de droit : `Access`, `Rectification`, `Erasure`, `Opposition`, `Portability`, etc. Répétable. |
| `q`             | Recherche texte                                                                             |
| `areaId`        | Unité organisationnelle                                                                     |
| `sortBy`, `asc` | Tri, par exemple `sortBy=dateCreation&asc=false` pour les plus récentes d'abord             |
| `page`, `size`  | Pagination (20 résultats par page par défaut)                                               |

Les demandes archivées sont exclues. La réponse contient les résultats dans `items`, ainsi que les champs `page`, `size` et `total`.

```python
def list_new_requests():
    response = requests.get(
        f"{API_URL}/v1/ws/{WORKSPACE_ID}/DataSubjectRequests",
        headers=HEADERS,
        params={"states": "Open", "sortBy": "dateCreation", "asc": "false", "size": 50},
    )
    response.raise_for_status()
    return response.json()["items"]

for request in list_new_requests():
    print(request["id"], request["title"])
```

## 4. Filtrer sur le nom de l'unité organisationnelle

Le paramètre `filters` d'une liste accepte une condition au format JSON. Pour retrouver les demandes dont l'unité organisationnelle porte un nom qui contient un texte, filtrez sur le champ `Area.Label` :

| Champ | Valeurs |
| --- | --- |
| `field` | `Area.Label` |
| `operator` | `contains`, `doesNotContains`, `equal` ou `notEqual` |
| `value` | Le texte à comparer, obligatoire : une condition sans valeur est ignorée et la liste est renvoyée sans ce filtre. |

La comparaison ne tient compte ni des majuscules, ni des accents, et porte sur le seul nom de l'unité rattachée à la demande. Le résultat est le même que dans les filtres avancés de l'application (voir [Filtres avancés](../features/general/filters.md)).

```python
import json

def list_requests_of_unit(name_part):
    condition = {"field": "Area.Label", "operator": "contains", "value": name_part}
    response = requests.get(
        f"{API_URL}/v1/ws/{WORKSPACE_ID}/DataSubjectRequests",
        headers=HEADERS,
        params={"filters": json.dumps(condition), "size": 50},
    )
    response.raise_for_status()
    return response.json()["items"]
```

La même condition fonctionne sur les autres listes de l'API qui exposent l'unité organisationnelle, par exemple `/v1/ws/{workspaceId}/DataProcessings` ou `/v1/ws/{workspaceId}/Assets`.

La liste complète des points d'accès et de leurs paramètres se trouve dans la [référence de l'API](https://api.dastra.eu/swagger/index.html).
