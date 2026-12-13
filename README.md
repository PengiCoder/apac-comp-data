# apac-comp-data

The competition archive for [TMFAST Feed](https://results.pengi.net): one YAML file per competition and match for Australian, New Zealand and Asia-Pacific Trackmania events.

This repository is where the competition files are written. The archive's own repository mirrors it on a schedule, so a change here reaches the database and the website without being copied by hand.

## Layout

```text
competitions/<competition>.yml              one competition, with its results
competitions/<event>/info.yml               an event's shared details
competitions/<event>/<stage>.yml            one board or stage of the event
competitions/<event>/standings.yml          the event's overall standings
competitions/<event>/matches/<match>.yml    one match of a bracket
```

A file is named by its `id`, which never changes: correct a name or a result, not the id. A competition that is one board of a larger event lives in that event's folder, so the event page can draw every round together.

## The format

- `comp`, `id` and `results` are required; `type` is `solo`, `team` or `duel` and defaults to `solo`.
- `results` are in finishing order, so the first entry is first place.
- Player names are the display name the account uses on Trackmania.
- A team result names the team and then its members. A duel also carries the side's short name and its score.
- Dates are `DD/MM/YY`; a multi-day event uses `start-date` and `end-date`.
- An event folder's `info.yml` holds what every file in it shares: the event's logo, description and source link. Name the page the results came from there with `liquipedia:` or `source:`.

## Adding or fixing a competition

Open a pull request with the YAML file. Keep the id, keep every result in finishing order, and name the source page in the event's `info.yml` when there is one.

## Licence

The competition data is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Reuse it freely, credit TMFAST Feed (https://results.pengi.net) as the source, and say whether you changed it.
