# Gebruiksscenario's van de API

Deze pagina geeft vier Python-voorbeelden voor verzoeken van betrokkenen: een bestand aan een verzoek koppelen, de aanvrager een bericht met dat bestand sturen, de nieuwe verzoeken weergeven en filteren op de naam van de organisatorische eenheid. De voorbeelden gebruiken de bibliotheek `requests` en authenticeren met de header `X-API-Key` (zie [Authenticatie](authentication.md)).

```sh
pip install requests
```

Alle voorbeelden gebruiken deze instellingen:

```python
import os
import requests

API_URL = "https://api.dastra.eu"
WORKSPACE_ID = 123  # your workspace identifier
HEADERS = {"X-API-Key": "<your private key>"}
```

## 1. Een bestand aan een verzoek koppelen

`POST /v1/ws/{workspaceId}/DataSubjectAttachments/{dataSubjectRequestId}`

Het bestand wordt verzonden als `multipart/form-data`, in het veld `file`. Het antwoord bevat de identifier van de bijlage (`id`), die u in het volgende voorbeeld gebruikt.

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

attachment = upload_attachment("<request id>", "access-export.pdf")
print(attachment["id"], attachment["fileName"])
```

## 2. Een bericht met de bijlage versturen

`POST /v1/ws/{workspaceId}/DataSubjectMessages`

De JSON-body bevat de identifier van het verzoek, de tekst van het bericht (maximaal 3.000 tekens) en de lijst met bijlagen (maximaal 20). Heeft het verzoek een e-mailadres, dan ontvangt de aanvrager een melding per e-mail.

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

message = send_message("<request id>", "Hello, please find attached the export of your data.", [attachment["id"]])
print(message["id"])
```

## 3. De nieuwe verzoeken weergeven

`GET /v1/ws/{workspaceId}/DataSubjectRequests`

Filters worden als queryparameters meegegeven:

| Parameter       | Effect                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------ |
| `states`        | Status van het verzoek: `Open`, `IdentityValidation`, `Processing`, `Active`, `Closed`. Kan worden herhaald. |
| `purposes`      | Type recht: `Access`, `Rectification`, `Erasure`, `Opposition`, `Portability` enzovoort. Kan worden herhaald. |
| `q`             | Zoeken in tekst                                                                            |
| `areaId`        | Organisatorische eenheid                                                                   |
| `sortBy`, `asc` | Sorteervolgorde, bijvoorbeeld `sortBy=dateCreation&asc=false` voor de meest recente eerst  |
| `page`, `size`  | Paginering (standaard 20 resultaten per pagina)                                            |

Gearchiveerde verzoeken worden uitgesloten. Het antwoord bevat de resultaten in `items` en de velden `page`, `size` en `total`.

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

## 4. Filteren op de naam van de organisatorische eenheid

De parameter `filters` van een lijst accepteert een voorwaarde in JSON-indeling. Om de verzoeken te vinden waarvan de organisatorische eenheid een naam heeft die een tekst bevat, filtert u op het veld `Area.Label`:

| Veld | Waarden |
| --- | --- |
| `field` | `Area.Label` |
| `operator` | `contains`, `doesNotContains`, `equal` of `notEqual` |
| `value` | De te vergelijken tekst, verplicht: een voorwaarde zonder waarde wordt genegeerd en de lijst wordt zonder dit filter geretourneerd. |

De vergelijking negeert hoofdletters en accenten en geldt alleen voor de naam van de eenheid die aan het verzoek is gekoppeld. Het resultaat is hetzelfde als bij de geavanceerde filters van de toepassing (zie [Geavanceerde filters](../features/general/filters.md)).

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

Dezelfde voorwaarde werkt op de andere API-lijsten die de organisatorische eenheid beschikbaar stellen, bijvoorbeeld `/v1/ws/{workspaceId}/DataProcessings` of `/v1/ws/{workspaceId}/Assets`.

De volledige lijst met endpoints en parameters staat in de [API-referentie](https://api.dastra.eu/swagger/index.html).
