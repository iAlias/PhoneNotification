# Phone Notifications Logger

**Storico persistente delle notifiche Android per Home Assistant, con una card Lovelace per sfogliarlo.**

[![Piattaforma](https://img.shields.io/badge/piattaforma-Home%20Assistant-41BDF5)](https://www.home-assistant.io/)
[![Home Assistant Marketplace](https://img.shields.io/badge/Marketplace-custom%20repository-41BDF5)](https://www.home-assistant.io/)
[![Versione](https://img.shields.io/badge/versione-0.2.1-blue)](custom_components/phone_notifications_logger/manifest.json)
[![Licenza](https://img.shields.io/badge/licenza-MIT-green)](LICENSE)

[![Offrimi un caffè](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇬🇧 [Read in English](README.md)

Un custom component per Home Assistant che ascolta il sensore di notifiche esposto dall'app
**Home Assistant Companion** su Android e mantiene su disco uno storico persistente di ogni
notifica ricevuta, in modo che sopravviva ai riavvii di Home Assistant. Una card Lovelace inclusa
permette di scorrere le notifiche recenti direttamente in dashboard.

---

## Indice

- [Cosa fa](#cosa-fa)
- [Requisiti](#requisiti)
- [Installazione](#installazione)
- [Configurazione](#configurazione)
- [Card Lovelace](#card-lovelace)
- [Attributi del sensore](#attributi-del-sensore)
- [Come funziona](#come-funziona)
- [Licenza](#licenza)

---

## Cosa fa

- Ascolta i cambi di stato di un'entità `sensor` di notifiche Android (gli attributi
  `android.title` / `android.text` riportati dall'app Companion)
- Salva lo storico delle notifiche nello storage di Home Assistant (`.storage`), così non va
  perso al riavvio
- Crea un'entità sensore il cui:
  - **stato** è il titolo o il testo dell'ultima notifica ricevuta
  - **attributi** sono `history_count`, `last_notification` e `notifications`
- Include una card Lovelace (`custom:phone-notifications-card`) che mostra lo storico come una
  lista scorrevole

## Requisiti

- Un'istanza Home Assistant funzionante
- L'app **Home Assistant Companion** sul telefono Android di cui vuoi registrare le notifiche,
  con il sensore delle notifiche attivo (un'entità del tipo
  `sensor.<telefono>_active_notification_count`)

## Installazione

### Dal Marketplace di Home Assistant (consigliato)

1. Apri **Impostazioni → Marketplace**.
2. Scegli **Add from link** in alto a destra.
3. Incolla `https://github.com/iAlias/PhoneNotification` e premi **Add** (tipo **Integration**, se richiesto).
4. Apri **Phone Notifications Logger**, premi **Installa** e riavvia se richiesto.

Con Home Assistant 2026.10 o precedenti si usa HACS: **Repository personalizzati**, categoria **Integration**.

### Manuale

Copia la cartella `custom_components/phone_notifications_logger` nella directory
`config/custom_components/` della tua installazione Home Assistant, poi riavvia.

## Configurazione

Aggiungi una voce della piattaforma `sensor` a `configuration.yaml`:

```yaml
sensor:
  - platform: phone_notifications_logger
    sensor_entity_id: sensor.samsung_s21_active_notification_count_2
    name: "Notifiche Telefono"
    max_history: 1000
```

| Opzione | Obbligatoria | Predefinito | Descrizione |
|---|---|---|---|
| `sensor_entity_id` | Sì | — | Il sensore di notifiche Android del telefono da ascoltare |
| `name` | No | `Phone Notifications` | Nome amichevole del sensore creato da questa integrazione |
| `max_history` | No | `1000` | Numero massimo di notifiche conservate nello storico (le più vecchie vengono eliminate per prime) |

Riavvia Home Assistant: viene creata un'entità sensore (ad esempio
`sensor.notifiche_telefono`, in base al `name` scelto) che inizia subito a registrare.

## Card Lovelace

Quando installata tramite HACS, la risorsa della card viene servita da:

```
/hacsfiles/phone_notifications_logger/phone_notifications_card.js
```

Aggiungila come risorsa (HACS la registra automaticamente nella maggior parte dei casi) e poi
aggiungi una card manuale alla tua dashboard:

```yaml
type: custom:phone-notifications-card
entity: sensor.notifiche_telefono
max_items: 10
title: "Storico Notifiche"
```

| Opzione | Descrizione |
|---|---|
| `entity` | L'entità sensore creata da questa integrazione |
| `max_items` | Quante notifiche mostrare |
| `title` | Il titolo della card |

La card mostra le ultime `max_items` notifiche con **data/ora, titolo e testo**.

## Attributi del sensore

| Attributo | Contenuto |
|---|---|
| `history_count` | Numero di notifiche attualmente salvate |
| `last_notification` | L'ultima notifica ricevuta, come oggetto `{ timestamp, title, text }` |
| `notifications` | L'intero storico salvato |

## Come funziona

L'integrazione si iscrive agli eventi di cambio stato del `sensor_entity_id` configurato tramite
l'helper `async_track_state_change_event` di Home Assistant. Ogni volta che il sensore sorgente
si aggiorna e porta con sé gli attributi `android.title` o `android.text`, un record
`{timestamp, title, text}` viene aggiunto a una lista in memoria, lo stato del sensore viene
aggiornato con il titolo (o il testo) della notifica, e la lista viene troncata a `max_history`
elementi prima di essere scritta nello `Store` di Home Assistant — un file JSON per entità sotto
`.storage/`. All'avvio lo storico salvato viene ricaricato, così nulla va perso tra un riavvio e
l'altro.

## Licenza

[MIT](LICENSE) © 2025 Antonio
