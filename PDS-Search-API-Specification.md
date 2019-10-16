# Abstract

The purpose of developing a PDS REST API definition and set of guidelines is to encourage application developers to have resources accessible to them via a RESTful HTTP interface based upon a consistent set of syntax and best practices. To allow for smooth, seamless integration of PDS and IPDA search applications, as well as provide the simplest possible experience for developers and scientist attempting to access these applications.

PDS APIs SHOULD follow consistent design guidelines to make using them easy and intuitive.

The eventual goal of this specification is for it to be defined using the [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification).

---

# Table of Contents

* [Abstract](#Abstract)
* [Reference Documents](#Reference-Documents)
* [Application of Guidelines](#Application-of-Guidelines)
* [HTTP Request Details](#HTTP-Request-Details)
  * [URI Specification](#URI-Specification)
  * [PDS Search URI](#PDS-Search-URI)
* [Query Parameter Guidelines](#Query-Parameter-Guidelines)
  * [Query Parameter Syntax Specification](#Query-Parameter-Syntax-Specification)
    * [Dot Notation](#Dot-Notation)
      * [Examples](#Examples)
    * [Exceptions and Nuances](#Exceptions-and-Nuances)
  * [Reserved Query Parameters](#Reserved-Query-Parameters)
  * [PDS Common Query Parameters](#PDS-Common-Query-Parameters)
  * [Geometry Query Parameters](#Geometry-Query-Parameters)
  * [Imaging Query Parameters](#Imaging-Query-Parameters)
* [Response Formats](#Response-Formats)
* [Advanced REST Web Services](#Advanced-REST-Web-Services)
* [Acknowledgements](#Acknowledgements)

---

# Reference Documents

Several websites and documents were used as references for designing this API and the accompanying guidelines, including:
1. [Open API Initiative](https://www.openapis.org/)
2. [Open APIs Specification](http://spec.openapis.org/oas/v3.0.2)
3. [Microsoft API Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md)
4. [Microsoft API Design Best Practices](https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design)
5. [NASA Earth Data APIs](https://earthdata.nasa.gov/collaborate/open-data-services-and-software/api)
6. [Google Custom Search REST API](https://developers.google.com/custom-search/v1/using_rest)
7. [EPN-TAP](https://arxiv.org/pdf/1407.5738.pdf)
8. [Earth Data Common Metadata Repository (CMR)](https://cmr.earthdata.nasa.gov/search/site/docs/search/api.html)
9. [Swagger for Developing API Spec](https://swagger.io/)

---

# Application of Guidelines

TBD description of expectations of application of these guidelines into practice

---

# HTTP Request Details

## URI Specification

In an attempt to encourage consistency across the discipline node and international community, the following REST API endpoint guideline should be followed:

```
https://{domain}/{function}/v{pds.api.version}/
```

## PDS Search URI
In an attempt to provide a consistent URI across discipline nodes and international partners, the following PDS Search API URI should be used where possible. Further specification of GET and POST requests will be described below.

```
https://{node.domain}/search/v{pds.api.version}/
```

Here is a base URI for searching data at the Geosciences Node:
```
https://pds-geosciences.wustl.edu/search/v1/
```

Where possible, using this consistent URI is preferred, but in the event that is not possible, a table of HTTP Request endpoints will be maintained for the entire PDS. 

---

# Query Parameter Guidelines

Due to the varying types of data available in the PDS, the applicability and use of certain query parameters will vary dramatically. However, the goals here are:
1. To define a common syntax and best practice for defining query parameters
2. To define a _common set of query parameters_ for top-level search criteria with the widest-ranging applicability across all PDS data
3. To define a set of best practices and procedures for _extending the common set of query parameters_ with node-specific query parameters
4. To provide a _managed central location_ for describing and documenting all query parameters across the PDS.

## Query Parameter Syntax Specification

The PDS4 Standard is the backbone of the future for the PDS, where careful consideration has been taken in the naming of all classes and attributes throughout the information model. Instead of creating our own names or using legacy PDS3 naming, we should leverage PDS4 as much as possible.

### Dot Notation

The syntax will use a combination of the PDS4 Information Model and [dot notation](http://reeborg.ca/docs/oop_py_en/oop.html) representations of an XML XPaths (with some [exceptions](#exceptions)).

Query parameters will use a combination of an attribute with its parent class in _all lowercase_:

```
{parent_class}.{attribute}
```

In the event that the `{parent_class}.{attribute}` combination does sufficiently guarantee uniqueness when a class is inherited by multiple classes, additional ancestor classes should be prepended to the query parameter until sufficient uniqueness is attained:

```
{ancestor_class}.{ancestor_class}.{parent_class}.{attribute}
```

If the query parameter grows beyond 3 ancestor classes, a [custom query parameter](#TBD) should be considered.

In the event that multiple attributes are to be grouped together for search, the parent class should be used as the query parameter:

```
{ancestor_class}.{parent_class}
```

#### Examples

| Query Parameter | XPath |
| --------------- | ----- |
| `observing_system.description` | `//Observation_Area/Observing_System/description` |
| `camera_model_parameters.model_type` | `//geom:Camera_Model_Parameters/geom:model_type`|

### Exceptions and Nuances

There are some exceptions to the query syntax guidelines:

**1. Custom Query Parameters**

There are several cases where custom query parameters are preferred over the Dot Notation, but should only be avoided wherever possible in order to minimize confusion amongst developers attempting to use the API. These are also subject to approval by Search Integration Working Group representative for each node. That member is responsible for providing those updates to Engineering Node.

Some reasons for custom query parameters:
* Combination of multiple attribute values into one
* Special cases where XQuery needs to be used for finding specific values (e.g. instrument/spacecraft described in Observing_System_Component class)
* Custom search fields on non-PDS4 metadata (e.g. image tags, operations note, etc.)
* **Support common search or PDS4 terminology (e.g. target_name, lidvid) (??? SHOULD WE ALLOW THIS ???)**

**2. Internal / External References**

Because Internal and External References are inherited throughout discipline/mission dictionaries, the ancestor class should replace the parent. In addition, since `lid_reference` and `lidvid_reference` are both referring some identifier, we replace those both with `id_reference`, e.g.:

| Query Parameter | XPath |
| --------------- | ----- |
| `observing_system_component.id_reference` | `//Observing_System_Component/Internal_Reference/lidvid_reference` |
| `observing_system_component.id_reference` | `//Observing_System_Component/Internal_Reference/lid_reference` |

---

## Reserved Query Parameters

The following query parameters will be reserved for specific reserved API functionality:

| Query Parameter | Description |
| --------------- | ----------- |
| fields | The comma-separated list of search result fields to be returned in the response |
| return_type | The return format type (see response formats below) |
| rows | number of results to return |
| TBD | | 

## PDS Common Query Parameters

* [PDS Common - Custom Query Parameters](#)
* [PDS Common - Dot Notation Query Parameters](#)

The following are the defined set of common query parameters for PDS, with descriptions of how various parameter values will be combined in the database.

### PDS Common - Custom Query Parameters
| Query Parameter | XPath | Description |
| --------------- | ----- | ----------- |
| `identifier` | `//Identification_Area/logical_identifier`<br />`//Identification_Area/Alias_List/Alias/alternate_id`<br />`//Identification_Area/logical_identifier + //Identification_Area/version_id` | Searching by this parameter should match both the lid (logical_identifier) and lidvid (logical_identifier + version_id) |
| `title` | `//Identification_Area/title`<br />`//Identification_Area/Alias_List/Alias/alternate_title` | |
| `information_model_version` | `//Identification_Area/information_model_version` | |
| `product_class` | `//Identification_Area/product_class` | Remove `Product_` from the values that are returned. |
| `creator_list` | `//Identification_Area/Citation_Information/author_list`<br />//Identification_Area/Citation_Information/editor_list| |
| `discipline` | `//Primary_Result_Summary/Science_Facets/discipline_name<br />//Primary_Result_Summary/Science_Facets/facet1<br />//Primary_Result_Summary/Science_Facets/subfacet1<br />//Primary_Result_Summary/Science_Facets/facet2<br />//Primary_Result_Summary/Science_Facets/subfacet2` | Combine all discipline facet details |

### PDS Common - Dot Notation Query Parameters
| Query Parameter | XPath | Description |
| --------------- | ----- | ----------- |
| `citation_information.keyword` | `//Identification_Area/Citation_Information/keyword` | | 
| `citation_information.description` | `//Identification_Area/Citation_Information/description` | |
| `time_coordinates.start_date_time` | `//Time_Coordinates/start_date_time` | |
| `time_coordinates.stop_date_time` | `//Time_Coordinates/stop_date_time` | |
| `time_coordinates.local_mean_solar_time` | `//Time_Coordinates/local_mean_solar_time` | |
| `time_coordinates.local_true_solar_time` | `//Time_Coordinates/local_true_solar_time` | |
| `time_coordinates.solar_longitude` | `//Time_Coordinates/solar_longitude` | |
| `primary_result_summary.purpose` | `//Primary_Result_Summary/purpose` | |
| `primary_result_summary.processing_level` | `//Primary_Result_Summary/processing_level` | |
| `primary_result_summary.wavelength_range` | `//Primary_Result_Summary/wavelength_range` | |
| `primary_result_summary.domain` | `//Primary_Result_Summary/domain` | |
| `identification_area.version_id` | `//Identification_Area/version_id` | |
| `citation_information.publication_year` | `//Identification_Area/Citation_Information/publication_year` | |
| `investigation_area.name` | `//Observation_Area/Investigation_Area/name` | |
| `alias.comment` | `//Identification_Area/Alias_List/Alias/comment` | |
| `modification_history.modification_detail` | `//Modification_History/Modification_Detail/modification_date`<br />`//Modification_History/Modification_Detail/version_id`<br />`//Modification_History/Modification_Detail/description | Grouping each Modification Detail together. |

---

## Geometry Query Parameters
TODO

### Geometry - Custom Query Parameters
TODO

### Geometry - Dot Notation Query Parameters
TODO

---

## Imaging Query Parameters
TODO

### Imaging - Custom Query Parameters
TODO

### Imaging - Dot Notation Query Parameters
TODO

---

# Response Formats

TODO

* JSON with defined schema
* XML with defined schema
* [OpenData](https://project-open-data.cio.gov/)

---

# Advanced REST Web Services

TBD a more RESTful approach to searching the registry

---

# Acknowledgements

## Working Group

## References
Portions of these guidelines were adapted from [Microsoft API Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md) licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)