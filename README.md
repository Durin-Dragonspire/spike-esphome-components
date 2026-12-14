# SPIKE ESPHome Components

> **Archived.** SPIKE Home Alarm is now RUBISE Home Alarm, and this repository
> is succeeded by
> [rubise-esphome-components](https://github.com/Durin-Dragonspire/rubise-esphome-components).
> New releases, starting with `fingerprint-grow-v3.0.0`, are published there.
> The tags below stay available here, unchanged, for YAML that pins them.
>
> To move: let RUBISE Home Alarm regenerate the device YAML, or change the
> source block to
> `url: https://github.com/Durin-Dragonspire/rubise-esphome-components.git` and
> `ref: fingerprint-grow-v3.0.0`, and rename the component's `spike_*` control
> methods to `rubise_*` in hand-written YAML. Readers flashed with
> `fingerprint-grow-v2.10.0` keep working without a reflash.

This public repository distributes narrowly scoped ESPHome compiler components
used by SPIKE Home Alarm. It does not contain the SPIKE integration, private
repository history, configuration, credentials, or runtime data.

## Fingerprint Grow

Release `fingerprint-grow-v2.10.0` is published with enrollment correlation and
detailed failure results. Use its immutable tag with this GitHub source block:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/Durin-Dragonspire/spike-esphome-components.git
      ref: fingerprint-grow-v2.10.0
    components:
      - fingerprint_grow
    refresh: never
```

Earlier published tags remain available for YAML generated against those
releases. Do not move or rewrite published tags.

The release manifest records the component version, component runtime-control
ABI, firmware/Home Assistant handshake version, release tag, and SHA-256 digest
of every distributed file. Those two protocol numbers are separate contracts:
the integration-generated YAML may advance its status handshake without
rewriting this immutable component tag. See `RELEASES.md` before upgrading an
installed reader.

## Repository lifecycle

This repository is a temporary standalone distribution channel while the main
SPIKE Home Alarm repository remains private. When the final public SPIKE Home
Alarm release can host these ESPHome components directly, this repository will
be archived read-only rather than deleted.

Published tags and release files will remain available for existing YAML that
pins an immutable version. New SPIKE releases will point generated YAML to the
canonical component location under SPIKE Home Alarm, and the archive notice
will provide the replacement URL and migration instructions. Do not replace a
pinned component URL until SPIKE publishes that migration guidance.
