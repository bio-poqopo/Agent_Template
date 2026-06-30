# Reference Specs

This directory defines external methods, libraries, tutorials, and analysis workflows that the project uses as references.

Reference specs are not input-data specs and are not product specs. They explain how an external tool or workflow should inform local contracts, without making the external tutorial itself the application behavior.

Each reference spec should define:

- External reference name and URL.
- What the reference is used for.
- Which parts are adopted.
- Which parts are explicitly not adopted.
- How local input-data or encryption specs map to the reference.
- Version or stability notes where relevant.

## Current Specs

- `scanpy.md`: Scanpy reference workflow for preprocessing filtered 10x RNA expression matrices.
