# locale_api
Locale is a developer tool for anyone who needs to know Nigeria geographically. Locale's API shows Nigeria's regions, states, and local government areas (LGAs). Locale is looking to be a handy tool for the thousands of businesses building for Nigeria's 200M+ population size. It is designed to provide geospatial information about Nigeria. This API documentation will guide developers on how to integrate and utilize the Locale API effectively.


## Authentication and Authorization

To ensure the security and integrity of the API, Locale requires authentication and authorization for each request. Developers must include an API key in their requests to authenticate their access. Upon signing up, developers will receive a unique API key, which they can find in their account settings. This key should be kept secure and treated as confidential information.

Include the API key in the request headers as follows:

```
Authorization: Bearer <API_KEY>
```

## Search

The Locale API allows developers to search for information about Nigeria based on the following categories: region, state, and local government area (LGAs). Developers can retrieve data at each level of granularity and obtain associated metadata. The search functionality supports the following queries:

### Search by Region

To search for information about a specific region, make a GET request to the following endpoint:

```
GET /api/regions/{regionId}
```

Replace `{regionId}` with the unique identifier of the desired region. This request will return information about the specified region and the states contained within it.

### Search by State

To retrieve information about a specific state, use the following endpoint:

```
GET /api/states/{stateId}
```

Replace `{stateId}` with the unique identifier of the desired state. This request will provide details about the specified state, including the local government areas (LGAs) within it.

### Search by Local Government Area (LGA)

To obtain information about a specific local government area (LGA), utilize the following endpoint:

```
GET /api/lgas/{lgaId}
```

Replace `{lgaId}` with the unique identifier of the desired LGA. This request will retrieve details about the specified LGA, along with its associated metadata.

## General APIs

In addition to the search functionality, Locale offers general APIs to retrieve comprehensive data about Nigeria's regions, states, and local government areas. These APIs provide a broader perspective and can be useful for various applications. Use the following endpoints to access the data:

### Get All Regions

To retrieve information about all regions in Nigeria, make a GET request to the following endpoint:

```
GET /api/regions
```

This request will return a list of all regions, including their respective states and LGAs.

### Get All States

To obtain information about all states in Nigeria, use the following endpoint:

```
GET /api/states
```

This request will provide a list of all states, including their associated regions and LGAs.

### Get All LGAs

To retrieve information about all local government areas (LGAs) in Nigeria, utilize the following endpoint:

```
GET /api/lgas
```

This request will return a list of all LGAs, along with their associated states and regions.

## Conclusion

Locale's API is a valuable resource for developers who require geospatial information about Nigeria. By utilizing the authentication and search functionalities, developers can access specific data based on regions, states, and local government areas. The general APIs provide comprehensive information about Nigeria's geospatial divisions. We hope that this documentation enables you to make the most of the Locale API in your projects. Should you have any further questions or need assistance, please contact our support team.
