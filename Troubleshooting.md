# Troubleshooting

## SignatureDoesNotMatch Errors
`The request signature we calculated does not match the signature you provided. Check your key and signing method`

1) If you're coming across a similar error, please check that your credentials match the ones in your confirmation email. Any spaces or additional characters will cause your request to fail.

2) Check whether your `~/.aws/config` file has a default `region` specificed. If so, comment out or remove the `region` field.

3) Confirm that the IP address/range you've provided on the request form matches the machine(s) you're running the recipes on. If they don't match, please email `data-info@caida.org` with the correct IP address/range.

4) The current code requires `python3.6`; any version above `3.6` will result in the `SignatureDoesNotMatch Error`

* Determine whether your device is behind a [DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) server, in which case you'll need to provide an IP range if you haven't already
* Determine whether your machine is beind a [NAT](https://en.wikipedia.org/wiki/Network_address_translation) device, in which case you'll need to provide the outbound IP address that your machine maps to

## (403) Forbidden Errors

1) Confirm that your credentials match the ones in your confirmation email. Any spaces or additional characters will cause your request to fail.

2) Confirm with the administrator (point of contact via confirmation email) that you've provided the correct IP/IP Range.