# k9x-oas-generator-archetype guide

An extension of the contract: the Maven template that `k9x-oas-definition` uses to turn `openapi.yaml` into
the Java stubs of the backend. It has no features of its own, and the guide of the contract applies here.

**When to touch it:** only when a maintenance issue asks for it, usually to update Spring Boot or the
generator. What is generated is decided in `src/main/resources/archetype-resources/pom.xml`.

## Validate

A change is right if the contract still generates and the backend still builds with the result:

```bash
make -C ../k9x-oas-definition stubs-local     # generates the stubs with this folder's template
make -C ../k9x-backend verify LOCAL_STUBS=1   # builds the backend with them
```

## Rules

- Every change gets a new version in `pom.xml`, and the same one in `ARCHETYPE_VERSION`, in
  `k9x-oas-definition/.github/workflows/oas-java-stub-gen.yml`. This repository is published first.
- The Spring Boot version is the one the backend uses.
- A push to `main` publishes it. The user does that.
