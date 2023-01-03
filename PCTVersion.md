## Description

Display PCT version.

## XML namespace

`<pct:version />`

## Parameters

| **Attribute**| **Description**| **Default value**|
|:-------------|:---------------|:--------:|
|property  |The name of the property to set|None |

## Parameters as nested elements

None

## Examples

### Example 1

```xml
<PCTVersion />
```
Will display :
```
[PCTVersion] PCT Version : pct-221-master-6a069eab179c9bf5f2e5b40ee81b444641c394d1
```

### Example 2

```xml
<PCTVersion property="pct.version" />
<echo message="PCT version number is *** ${pct.version} ***" />
```
Will display :
```
[echo] PCT version number is *** pct-221-master-6a069eab179c9bf5f2e5b40ee81b444641c394d1 ***
```

## Notes

[This ticket](https://github.com/Riverside-Software/pct/issues/499) explains how to check the PCT version number from an Ant script.