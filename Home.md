# Natural Resource Common Permitting Data Specifications

[![lifecycle:maturing](https://img.shields.io/badge/Lifecycle-Maturing-007EC6)](https://github.com/bcgov/repomountie/blob/master/doc/lifecycle-badges.md)
[![Contributions:Welcome](https://img.shields.io/badge/Contributions-Welcome-green)](https://github.com/bcgov/nr-permitting-data-spec/issues)
![Data:Schema](https://img.shields.io/badge/Data-Schema-aqua)

## Description
This repository contains common schemas related to permitting in the Natural Resources and includes other artifacts developed for permitting modernization initiative. Leveraging common schemas will enable consistency, cross sector governance, identify patterns and opportunities and allow reporting and analytics to feed into decision making.

## Purpose

The common specifications are to

* create cross sector data governance
* feed intelligence to the sector
> * moving towards harmonized statuses 
> * activity-based permit bundling
> * and application process tracking
* enable consistent collection of data and metadata
* leverage for an integrated data schema for reporting and analytics
* identify opportunities on data quality, data visualizations, and gaps
* develops data patterns and guidelines
* develop common schema patterns for other areas like First Nations Consultation

## Overview

### Schemas

| Subject | Description |JSON| DOC| 
| --- | --- | --- | --- |
| Common Specification | The core permitting content, structure, data types, and expected enums that are consistent across all permitting datasets. | [json](mvd.schema.json)| [doc](mvd.md) | 
| Housing Specification | The housing specific schema elements that extend the core schema. | [json](housing-permit-schema.json)| |
| Metadata Specification |The metadata elements required and captured while discovering and onboarding into an integrated dataset. |[json](discovery.schema.json) |[doc](discovery.md)  |

### Scripts

| Subject | Description |Readme|
| --- | --- | --- |
| Validation | This package takes a JSON document and validates it against an expected schema structure as defined in a JSON Schema definition file. |[readme](https://github.com/bcgov/nr-permitting-data-spec/blob/630b56ce631adf02dc819ec54bd710cc1e57276e/tools/schemas/validation/README.md) |
| Auto-generation of docs | This package converts JSON Schema definition files into markdown files. | [readme](https://github.com/bcgov/nr-permitting-data-spec/blob/630b56ce631adf02dc819ec54bd710cc1e57276e/tools/autogen/docs/README.md) |

## Future

### Schemas
* client/proponent
* status, states and process tracking
* activity bundling
* other permitting initiatives

### Design

Along with the data specification will be the form presentation to enable a common look and feel.

