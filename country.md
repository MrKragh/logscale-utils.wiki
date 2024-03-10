# Description
 
Enriches the country code from `ipLocation()` with country name, by using [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2).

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