## Description

Create a sports2020 database

## XML namespace
`<pct:sports2020 />`

## Parameters

| **Attribute**| **Description**| **Default value**|
|:-------------|:---------------|:---------------|
|dbName ‡        |Database name   | |
|destDir       |Destination directory where to create the database| Current work directory.|

† Only one of those attributes is mandatory ‡ Mandatory attribute

PCTCreateBase inherits attributes from [[PCT]].

## Parameters as nested elements

## Examples
```xml
<sports2020 dbName="sp2k20" destDir="db" dlcHome="${DLC}" />
```
Creates a copy of sports2020 database named sp2k20 in `db` directory.