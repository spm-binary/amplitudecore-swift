# amplitudecore-swift

Minimal SwiftPM binary mirror for AmplitudeCore.

Upstream package:
`https://github.com/amplitude/AmplitudeCore-Swift.git`

Mirrored package URL:
`https://github.com/spm-binary/amplitudecore-swift.git`

Resolved upstream version:
`1.4.5`

## Consumer Override

Keep the real upstream dependency in the consuming manifest and redirect SwiftPM
resolution from the consumer package root:

```sh
swift package config set-mirror \
  --original https://github.com/amplitude/AmplitudeCore-Swift.git \
  --mirror https://github.com/spm-binary/amplitudecore-swift.git
```

## Scope

The resolved upstream `1.4.5` manifest points its binary targets at `v1.4.3`
release artifacts. This mirror preserves those artifact URLs and checksums.
