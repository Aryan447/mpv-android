# Publishing to Maven Central

The library is published to the Sonatype Central Portal under the
`io.github.aryan447` namespace as `io.github.aryan447:mpv-android-lib`.

The build uses the [Vanniktech Maven Publish](https://github.com/vanniktech/gradle-maven-publish-plugin)
plugin, so the POM, sources JARs, and signatures are produced automatically.

## 1. One-time setup

### Namespace

Your namespace `io.github.aryan447` is already listed under
[Publishing → Namespaces](https://central.sonatype.com/publishing/namespaces).
The group ID in `lib/build.gradle.kts` must match it exactly (lowercase).

### Central Portal credentials

Gradle does **not** use your portal login password. Generate a user token instead:

1. Sign in to <https://central.sonatype.com>.
2. Open your account menu → **View User Token** (or **Generate User Token**).
3. Copy the generated username and password.

These become `MAVEN_CENTRAL_USERNAME` and `MAVEN_CENTRAL_PASSWORD`.

### GPG signing key

Maven Central rejects unsigned artifacts.

```bash
# Create a key (RSA 4096 or ECC both work). Use a passphrase.
gpg --full-generate-key

# Find the key ID (the part after rsa4096/ or ed25519/)
gpg --list-secret-keys --keyid-format=long

# Publish the public key so Central can verify your signatures
gpg --keyserver keyserver.ubuntu.com --send-keys YOUR_KEY_ID
```

Export the **binary** secret key ring for Gradle:

```bash
gpg --export-secret-keys YOUR_KEY_ID | base64 -w0 > signing-key.b64
```

`signing.secretKeyRingFile` expects a binary key ring, so do not add `--armor`.

### GitHub Actions secrets

In the repository, go to **Settings → Secrets and variables → Actions** and add:

| Secret | Value |
| --- | --- |
| `SIGNING_KEY_BASE64` | contents of `signing-key.b64` |
| `SIGNING_KEY_PASSWORD` | the GPG passphrase |
| `SIGNING_KEY_ID` | your key ID, e.g. `3AA5C34371567BD2` |
| `MAVEN_CENTRAL_USERNAME` | Central Portal user token username |
| `MAVEN_CENTRAL_PASSWORD` | Central Portal user token password |

Delete `signing-key.b64` after uploading it.

## 2. Cut a release

1. Bump `version` in `lib/build.gradle.kts`.
2. Commit the change.
3. Tag the commit and push the tag:

   ```bash
   git tag 0.1.0
   git push origin 0.1.0
   ```

The `release.yml` workflow then:

1. Builds the native libraries for `armv7l`, `arm64`, `x86`, and `x86_64`.
2. Uploads the native output as an artifact.
3. On a macOS runner, builds the Android AAR and iOS klibs, signs them, and
   uploads the deployment to the Central Portal.

## 3. Release the deployment

The workflow uses `publishAllPublicationsToMavenCentralRepository`, which
uploads a **deployment** without releasing it. This gives you a chance to
inspect it first.

1. Open <https://central.sonatype.com/publishing/deployments>.
2. Find the deployment for the new version.
3. Click **Publish**.

If you would rather release automatically, change the publish step in
`.github/workflows/release.yml` to:

```bash
./gradlew publishAndReleaseToMavenCentral \
  -Psigning.secretKeyRingFile=/tmp/keyring.gpg \
  -Psigning.password="$SIGNING_PASSWORD" \
  -Psigning.keyId="$SIGNING_KEY_ID" \
  -PmavenCentralUsername="$MAVEN_CENTRAL_USERNAME" \
  -PmavenCentralPassword="$MAVEN_CENTRAL_PASSWORD"
```

A release usually appears on Maven Central within 15–30 minutes after publishing.

## Local publishing

For a quick check that the artifacts are valid, install them into your local
Maven cache. The native libraries must be built first:

```bash
cd buildscripts
./download.sh
./buildall.sh --arch arm64 mpv
./buildall.sh --arch x86 mpv
./buildall.sh --arch x86_64 mpv
./buildall.sh                 # builds armv7l and assembles the AAR
cd ..

./gradlew publishToMavenLocal
```

To publish to Central from your machine, add these to `~/.gradle/gradle.properties`:

```properties
signing.keyId=YOUR_KEY_ID
signing.password=YOUR_GPG_PASSPHRASE
signing.secretKeyRingFile=/home/aryan/.gnupg/maven-secret.gpg
mavenCentralUsername=YOUR_TOKEN_USERNAME
mavenCentralPassword=YOUR_TOKEN_PASSWORD
```

Export the key ring to that path first:

```bash
gpg --export-secret-keys YOUR_KEY_ID > ~/.gnupg/maven-secret.gpg
chmod 600 ~/.gnupg/maven-secret.gpg
```

Then run:

```bash
./gradlew publishAndReleaseToMavenCentral
```

## Checklist

- [ ] `group` in `lib/build.gradle.kts` is `io.github.aryan447`
- [ ] `version` is bumped and matches the git tag
- [ ] Public GPG key is on a keyserver
- [ ] All five GitHub secrets are set
- [ ] Native libraries for all four architectures were built
- [ ] Deployment released from the Central Portal
