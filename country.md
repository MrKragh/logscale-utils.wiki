# Description

# Parameters
ip field (string) no ip.country specify the field containing the country code.

# Output
country_name field string Return the country name, can me remad afterwards.

# Example
`iplocation(ip) | $logscale/utils:country()`

`iplocation(src_ip) | $logscale/utils:country(ip=src_ip.country)`