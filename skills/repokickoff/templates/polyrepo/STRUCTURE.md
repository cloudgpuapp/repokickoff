# Polyrepo structure

Create one repository per independently released part, named `<project-name>-<part>`.

- Each repository gets the `common` files and its own CI and lockfile.
- Publish shared contracts (API schema, types) from one repository and version them.
- List all repositories and their owners in each README.
