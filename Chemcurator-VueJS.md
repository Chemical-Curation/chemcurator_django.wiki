## Overview
Built as a tool to interface with the chemcurator_django backend, chemcurator_vuejs is a Vue SPA (Single Page Application) that allows for the curation of chemicals.

The decision to deploy this as a SPA was to abstract the front-end browser requirements of our django project from the back-end API and business logic.  This ensures that the decisions we are making for the API are focused on being the correct decisions for the data and are not driven by providing data in a way that is hard to maintain.  Both chemcurator_django and chemcurator_vuejs have their own requirements and are expected to be able to be supported independent of each other.

## User Guide

The VueJS app has the following pages

### Lists

Stub

### Substances

Displays Substance and Compound Structure data using [MarvinJS](https://chemaxon.com/products/marvin-js) and [Ketcher](https://lifescience.opensource.epam.com/ketcher/).
