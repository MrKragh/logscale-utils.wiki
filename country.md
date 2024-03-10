# Description

# Parameters
ip field (string) no ip.country specify the field containing the country code.

# Output
country_name field string Return the country name, can me remad afterwards.

# Example
`iplocation(ip) | $logscale/utils:country()`

`iplocation(src_ip) | $logscale/utils:country(ip=src_ip.country)`

# Description
 
Enriches the country code from `ipLocation()` with country name, by using ISO XYZ.

# Parameters

| name |  type  | required |   default    | Description                                                  |
|------|:------:|:--------:|:------------:|--------------------------------------------------------------|
| `ip` | string |    No    | `ip.country` | Expected the field where to find the country code to enrich. |

# Outputs

| name           | return type | type   | Description                              |
|----------------|-------------|--------|------------------------------------------|
| `country_name` | field       | string | Name of the country for the country code |

<br />

# Example

```
ipLocation(ip) | $logscale/utils:country()
```

```
ipLocation(src_ip) | $logscale/utils:country(ip=src_ip.country)
```