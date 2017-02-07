## Reporting

https://analytics.google.com/analytics/web

## MeTL Application

MeTL reads the tracking ID from configuration.xml:

    <googleAnalytics>UA-88641107-5</googleAnalytics>

Each environment has a different tracking ID, which corresponds to a Google Analytics property.

### Local Testing

Use the *MeTL App - Dev* tracking ID: `UA-88641107-5`.  

Update your local hosts file:

    127.0.0.1      dev.stackableregiments.com

## MeTL Website

The tracking ID is specified in `docs/config.yml`:

    google_analytics: UA-88641107-1

There is only one tracking ID, as there is only one non-development environment.

It is included in the javascript at `docs/_includes/analytics.html`.