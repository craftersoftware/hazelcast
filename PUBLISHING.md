# Publishing Crafter's Hazelcast fork

The Crafter fork is maintained on `develop`, not the upstream-style `master`.
Publish to `https://maven.pkg.github.com/craftersoftware/hazelcast`.
Coordinates remain `org.craftercms.hazelcast:*`. CMS currently needs version
`5.7.0-craftercms-1`, including `hazelcast-parent` and `hazelcast-root` POMs.

```sh
./mvnw --batch-mode --no-transfer-progress clean deploy -Prelease -Dgpg.skip=true -DskipTests
```

The release profile retains source/Javadoc generation and attribution. GPG
signing is optional for GitHub (omit `-Dgpg.skip=true` when signing locally).
Deployment is deferred until the reactor succeeds. Existing module deployment
exclusions remain in effect, including SQL, native TPC and test-only modules.
The publishing command skips the extensive test suite; run the existing build
and test workflow before publishing a release. Central publishing profiles have
been removed. Maven Central remains a dependency repository.

## Authentication

Configure a `github` server in `~/.m2/settings.xml`:

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>${env.GITHUB_ACTOR}</username>
      <password>${env.GITHUB_TOKEN}</password>
    </server>
  </servers>
</settings>
```

For local publishing, use a classic PAT with `write:packages` and access to the
publishing repository. Never commit tokens. The manual **Publish Maven packages**
workflow uses its own repository's `GITHUB_TOKEN` with `packages:write` and runs
only in the upstream `craftersoftware` repository. No Sonatype credentials are
needed. Choose the reviewed branch/tag in the workflow; no push or PR event
publishes artifacts. Existing Central releases remain available. Do not overwrite
versions already published to GitHub; use a new version for future releases.

Before merging CMS consumer PRs, publish every version required by both CMS
branches, then run clean-cache builds with a classic PAT with `read:packages`.
GitHub Maven packages require authentication even when public.
