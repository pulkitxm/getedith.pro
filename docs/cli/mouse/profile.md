# `ed mouse profile`

[`ed mouse`](./README.md)

[The `ed` command line](../README.md)

```bash
ed mouse profile VENDOR[:PRODUCT] [--name NAME] [--ignore] [--speed N] [--lines N] [--smooth|--no-smooth] [--linear|--no-linear] [--vertical DIRECTION] [--horizontal DIRECTION] [--json]
```

Saves a profile for a device by vendor and product id in hex, or for every mouse from a vendor when the product is left out. An exact product profile wins over a vendor profile. Options left out follow the main settings; `--ignore` leaves that mouse alone. Directions are `system`, `natural` or `standard`, speed is 25 to 400 percent and lines are 1 to 10. A profile already on that id is replaced and reported as `replaced`. JSON output has `action`, `profile`, `replaced` and `status`.
