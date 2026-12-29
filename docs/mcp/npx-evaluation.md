# npx as a Docker launcher: evaluation

Recommendation: keep `docker compose up -d` as the supported path; do not publish an
npx launcher now. Compose already handles image architecture, persistent volumes,
restart policy and updates without Node or a package-registry dependency. An npx wrapper
could reduce typing and provide interactive checks, but must still require Docker,
manage ports and volumes safely, surface errors, handle OS differences and add supply
chain, version-pinning and maintenance costs. It does not remove image download time.
Reconsider only after a measured onboarding problem justifies a maintained wrapper.
This is a recommendation, not a published package or a benchmark.
