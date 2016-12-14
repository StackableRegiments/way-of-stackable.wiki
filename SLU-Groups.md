SLU group data comes from their own auth server.  Production (slu-prd-aurora) has a prod key, and test (d2l-metl-test) has a different test key.

MeTL loads the group data on startup if it is empty, which can take a long time.

## Pregenerating the group data

- Login to `slu-prd-aurora`.
  - Open `/srv/jetty/appConf/configuration.xml`.
  - Copy the `<flatFileGroups format="d2l">` element.
- Login to `d2l-metl-test`.
  - Open `/srv/jetty/appConf/configuration.xml`.
  - Paste the element (next to the existing one).
  - Restart d2l-metl-test.
  - Wait up to 1 hour.
  - Check the content of `/srv/jetty/d2lGroups_prod.csv`.