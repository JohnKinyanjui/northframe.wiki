# JavaScript Dependencies

Northframe applications can use browser libraries without maintaining an application `package.json`.

```sh
north add date-fns
north add chart.js@4.5.0
north remove date-fns
north update
```

```north
<script lang="ts">
import { format } from "date-fns";
import { calculateTax } from "$client/tax";

let today: string = format(new Date(), "PP");
</script>
```

`northframe.toml` records direct browser dependencies and the shared `web/client` source. `northframe.lock` records exact versions, tarballs, and integrity hashes. Northframe verifies packages, never runs lifecycle scripts, and bundles compatible JavaScript with esbuild's Go API.

Node built-ins, native addons, install scripts, and package-imported CSS are not supported. Keep application CSS beside routes or layouts.
