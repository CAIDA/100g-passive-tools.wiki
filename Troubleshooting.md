# Troubleshooting

## SignatureDoesNotMatch Errors
`The request signature we calculated does not match the signature you provided. Check your key and signing method`

1) If you're coming across a similar error, please check that your credentials match the ones in your confirmation email. Any spaces or additional characters will cause your request to fail.

2) Check whether your `~/.aws/config` file has a default `region` specificed. If so, comment out or remove the `region` field.

## (403) Forbidden Errors

1) Confirm that your credentials match the ones in your confirmation email. Any spaces or additional characters will cause your request to fail.

2) Confirm with the administrator (point of contact via confirmation email) that you've provided the correct IP/IP Range.