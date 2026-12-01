# bidama-shisutemu

shisutemu (システム): system — process, filesystem, env, clock

shisutemu (システム): a blue bidama: system — process, filesystem, env, clock

## Use

In a project's Bluefile:

```
source("bidama-shisutemu", "github:pleme-io/bidama-shisutemu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("shisutemu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/shisutemu/shisutemu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/shisutemu` with its history.
