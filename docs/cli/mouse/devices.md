# `ed mouse devices`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse devices [--json]
```

Lists the pointing devices seen while Mouse Tuner runs, with the vendor and product id in hex (`046d:c52b`) and the profile that matches each. Needs Input Monitoring. JSON output is an array of objects with `id`, `name`, `vendorID`, `productID`, `transport` and `trackpad`. Does not change anything.
