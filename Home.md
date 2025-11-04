# Overview

The Arrivals component was refactored, and the LoadingState component and composables were created using Claude AI once I achieved a working app.

## Description
* Provides predicted train arrivals based on a selected station using the Washington Area Metro Transit Authority API.
* A user selects a station from a list of stations returned from a request to the API.
* A table is rendered based on a request to the API using the station _**Code**_ retrieved from the stations API call.

## Data Types
* _**Request Data:**_ Station data is retrieved when the app loads. Arrival data is retrieved by passing a station  _**Code**_ to the backend service.
* _**Response Data:**_ Station details, including the full station name and arrival details, including the destination and predicted time before the next arrival.
* _**Cache:**_ Arrival response are cached locally in a Map() data structure. Polling is used to check for changes in data.

## Service Interactions
* UI Auto-populates stations when the app loads.
* Makes a call to the WMATAService with the selected Code from stations.

## Expected Usage
* UI provides look-up functionality for predicted times of train arrivals.
* WMATAService backend service handles queries.

## Testing
* Test backend endpoints for handling service availability of WMATA API.
* Test backend endpoints for handling invalid Codes for error and exception handling.
* Test with concurrent users for fault tolerance.
* Test error and exception handling on frontend and backend layers, and graceful degradation in the UI.