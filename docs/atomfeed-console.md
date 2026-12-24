# AtomFeed Console (optional)

AtomFeed Console is an optional administrative tool used to inspect and reset
failed Atom Feed events for OpenMRS, OpenELIS, Odoo and PACS integrations.

It is not included in the default Bahmni Standard or Bahmni Lite distribution.
The `atomfeed-console` service has been removed from both Compose files, and the
Bahmni Proxy no longer exposes the `/atomfeed-console` route. A default
installation does not run the console.

## Enabling AtomFeed Console

If you need AtomFeed Console, add it explicitly to your Compose deployment.

### Image

Use the official image and pin a specific tag:

```text
bahmni/atomfeed-console:<version>
```

### Service configuration

Add the service to `bahmni-standard/docker-compose.yml` or
`bahmni-lite/docker-compose.yml`. Keep it behind a dedicated profile so it is
not started by the default `docker compose up`.

The console listens on port `9080` and is served under the `/atomfeed-console`
context path.

#### Bahmni Standard

```yaml
  atomfeed-console:
    image: bahmni/atomfeed-console:<version>
    profiles: ["atomfeed-console"]
    restart: ${RESTART_POLICY}
    ports:
      - "127.0.0.1:9080:9080"
    environment:
      TZ: ${TZ}
      OPENMRS_DB_HOST: ${OPENMRS_DB_HOST}
      OPENMRS_DB_NAME: ${OPENMRS_DB_NAME}
      OPENMRS_DB_USERNAME: ${OPENMRS_DB_USERNAME}
      OPENMRS_DB_PASSWORD: ${OPENMRS_DB_PASSWORD}
      ODOO_DB_HOST: ${ODOO_DB_HOST}
      ODOO_DB_NAME: ${ODOO_DB_NAME}
      ODOO_DB_USER: ${ODOO_DB_USER}
      ODOO_DB_PASSWORD: ${ODOO_DB_PASSWORD}
      OPENELIS_DB_HOST: ${OPENELIS_DB_HOST}
      OPENELIS_DB_USER: ${OPENELIS_DB_USER}
      OPENELIS_DB_PASSWORD: ${OPENELIS_DB_PASSWORD}
      PACS_INTEGRATION_DB_HOST: ${PACS_DB_HOST}
      PACS_INTEGRATION_DB_NAME: ${PACS_INTEGRATION_DB_NAME}
      PACS_INTEGRATION_DB_USERNAME: ${PACS_INTEGRATION_DB_USERNAME}
      PACS_INTEGRATION_DB_PASSWORD: ${PACS_INTEGRATION_DB_PASSWORD}
```

#### Bahmni Lite

```yaml
  atomfeed-console:
    image: bahmni/atomfeed-console:<version>
    profiles: ["atomfeed-console"]
    restart: ${RESTART_POLICY}
    ports:
      - "127.0.0.1:9080:9080"
    environment:
      TZ: ${TZ}
      OPENMRS_DB_HOST: ${OPENMRS_DB_HOST}
      OPENMRS_DB_NAME: ${OPENMRS_DB_NAME}
      OPENMRS_DB_USERNAME: ${OPENMRS_DB_USERNAME}
      OPENMRS_DB_PASSWORD: ${OPENMRS_DB_PASSWORD}
```

> The database environment variables above are the same values already defined
> in your `.env` file. The service must share a Docker network with the database
> containers it reads from (the default Compose network is sufficient).

### Start the service

The service is only started when its profile is selected:

```shell
docker compose --env-file .env --profile atomfeed-console up -d atomfeed-console
```

### Access

To access the console safely, bind the published port to the Docker host only
(`127.0.0.1`) and connect through an SSH tunnel.

The service configuration above already binds the port to `127.0.0.1:9080` on
the Docker host. Open an SSH tunnel from your machine to the Docker host:

```shell
ssh -L 9080:127.0.0.1:9080 <user>@<bahmni-host>
```

Then browse to:

```text
http://localhost:9080/atomfeed-console
```

## Notes

- The default Bahmni home page may still contain an AtomFeed Console link in the
  implementation config (`extension.json`). With the console disabled that link
  will not resolve. Implementations that enable the console can add the link
  back through their own configuration.
- Removing the proxy route only takes effect once a Bahmni Proxy image built
  from the updated configuration is deployed.
