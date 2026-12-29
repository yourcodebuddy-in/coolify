---
type: fixed
---
Missing generated secrets in the `InfluxDB`, `NewAPI`, and `Redis Insight` service templates

- `InfluxDB`: Coolify shows the admin token that InfluxDB uses. Before, the token in Coolify was empty, and InfluxDB made its own
- `NewAPI`: users stay logged in after a restart of the container
- `Redis Insight`: you can add a database with a password while encryption is on. Before, this failed with `Keytar unavailable`
- Only new services get the generated values. An existing service does not change
