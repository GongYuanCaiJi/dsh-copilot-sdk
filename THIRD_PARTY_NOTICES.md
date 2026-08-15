# Third Party Notices

`dsh-copilot-sdk` is a port of the **`@github/copilot-sdk`** Node.js/TypeScript
SDK (the `nodejs/` package of the [`github/copilot-sdk`](https://github.com/github/copilot-sdk)
monorepo), MIT licensed. The SDK library and its test suite are copied verbatim;
the dsh bridge (`.pi/extensions/copilot/`) is this port's own addition.

## Upstream pin

| | |
|---|---|
| npm package | `@github/copilot-sdk` |
| version | `1.0.11` |
| published | 2026-08-14 |
| tarball integrity | `sha512-ngrnfa9052fLTOMoY0iiQS2B6pFDYJpWNj3syCdjzdje0R5mWoij9b8exJZciLvX7BbJjKz2/lIdwo24av3e3A==` |
| tarball shasum | `6605d21a133641b2080cce5c6ea1444f00925732` |
| source commit (this port was copied from) | `18002a81fa52d006589b813441f98b53e118fe8a` |

## Verbatim library files (SHA-256)

The complete SDK library under `src/` is byte-identical to the pinned commit:

```
88a1309e42ad81a8572b3d28033e53aa5ba15e520378311e33b38beade17d358  src/canvas.ts
1d9a52ca4cd5315bbb769c19df69e3bc33f833f29451fbbebaa0a27a147a5ff1  src/client.ts
1aed8eebeee9173e25acac18c69e2f3bcc6e298b0d11dfe6a6b861b4d169730b  src/copilotRequestHandler.ts
d871b815b5b902419dcd71b39718df74e2e44caf1e1a998265b2741b7c68d78b  src/extension.ts
f98f68fe9bfda3af4e2de3a212bc3219cb9dbb628985d915e1f331d52cceba2d  src/factory.ts
879ced0894d4a7b2601ae7d57846eb7f29a8f284636128565e8a850acbba29c6  src/ffiRuntimeHost.ts
878457b7ed0568b21d892298a235e758151016c85d1f3369de6fb7daff3deb51  src/generated/rpc.ts
a3e21d21e037cd4c45f852594338d1cadea20eab1b2823163c06bc0eff4aa6a2  src/generated/session-events.ts
d12da8d3cb3768533491fb05761edbe5916084d68ac29c8ddcea9d45c84d8d1f  src/index.ts
8d5ba19e1239d79188e8c43104a1ee29064aede101d405fa7345cb4eda5af5af  src/sdkProtocolVersion.ts
02e9035f9ee18e9dd0001bdeb3f9f91f6dff6768ffc0cc874a8ef1bce8d228d4  src/session.ts
5d710fb7a6d2b419801406d6800b3355c679d4401a1c49e6a5990d1d56eed8af  src/sessionFsProvider.ts
6d654deec297f2731d3c749a163d2e5714157693e479c714e9dc2e8c146e8ce1  src/telemetry.ts
05bdebb33139f668908c37f17c3d88c882a46f0a17414a2483af7e1acf297f8d  src/toolSet.ts
815286f7541b9bf210f51f0c62618e2a977ed66ef5b93312b3572f79078e2595  src/types.ts
```

Verify:

```bash
cd /path/to/dsh-copilot-sdk
shasum -a 256 src/**/*.ts src/*.ts | grep -E "$(awk '{print $1}' THIRD_PARTY_NOTICES.md | tr '\n' '|')" # every hash above must appear
```

## Whole-tree verbatim check

Everything else copied from upstream (docs/, samples/, examples/, scripts/,
test/ fixtures and harness, the monorepo-root `test/harness`, `test/snapshots`,
`scripts/codegen`, `sdk-protocol-version.json`) is also byte-identical to the
pinned commit, with the exception of the port's documented adaptations
(relative-path depth fixes in 14 test files and
`scripts/update-protocol-version.ts`, `vitest.config.ts`
harness exclude, `tsconfig.test.json` additions,
`esbuild-copilotsdk-nodejs.ts` plugin-entry bundle,
`package.json`/`package-lock.json` port identity and dsh wiring).
Verify the whole claim:

```bash
git clone https://github.com/github/copilot-sdk.git /tmp/copilot-sdk-upstream
git -C /tmp/copilot-sdk-upstream checkout 18002a81fa52d006589b813441f98b53e118fe8a
diff -r /tmp/copilot-sdk-upstream/nodejs /path/to/dsh-copilot-sdk \
  --exclude=node_modules --exclude=dist --exclude=.serena --exclude=.git \
  --exclude=.pi --exclude=LICENSE --exclude=THIRD_PARTY_NOTICES.md \
  --exclude=CHANGELOG.md --exclude=cordis.patch.yml --exclude=README.md \
  --exclude=sdk-protocol-version.json --exclude=test/snapshots \
  --exclude=test/harness --exclude=scripts/codegen
```

The only differing files must be the documented adaptations listed above.
