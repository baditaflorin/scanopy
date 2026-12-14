# Initial discovery policy

An initial work pull must respect a disabled Scheduled discovery. A Scheduled discovery with no previous run is dispatched only when enabled; AdHoc retains its one-shot behavior. Historical discoveries are not dispatched.

The controller change is based on upstream Scanopy v0.17.22 (commit `2b47caa1bd17088531d8ac873ed2a13de6f4d545`). Four targeted Rust unit tests passed on an isolated worker. A local candidate image built from that source plus the behaviorally identical unformatted patch passed an isolated HTTP startup/work-pull test against its own PostgreSQL: disabled yielded no work; enabled yielded work. No scanner process or production controller participated. The formatted commit and candidate image are not byte-identical source inputs and must be rebuilt and retested together before deployment.

The upstream Dockerfile uses mutable package sources and downloads an OUI database during build. Pinned base-image digests alone do not prove reproducibility. Production rollout requires a reviewed image and source availability consistent with the repository's AGPL-3.0 license, a pinned rollback image, owner coordination, and a controller/daemon integration test without unplanned discovery.

The fork default branch did not contain Woodpecker configuration at preparation time. The added pipeline is a proposed validation configuration; it has not been activated or run. Do not activate the repository on ci.0exec.com until the default branch contains a valid root Woodpecker configuration and the instance is verified.
