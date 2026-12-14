# elaina-encore

Rust → WebAssembly core for [elaina-baileys](https://github.com/rexxzyid/elaina-baileys).

Fork of `baileys-core` from the [Baileys monorepo](https://github.com/WhiskeySockets/Baileys/tree/master/packages/core), renamed for the elaina package scope. See [NOTICE.md](NOTICE.md).

## Surfaces

| Module | Exports |
|---|---|
| binary | `encodeNode`, `decodeNode` |
| noise | `NoiseSession`, `processHandshakeInit`, `processHandshakeFinish`, `getWAConnHeader` |
| signal | `SessionBuilder`, `SessionCipher`, `SessionRecord`, `GroupCipher`, `GroupSessionBuilder`, `SenderKey*`, legacy record import/projection |
| app state | `processAppStatePatch`, `processAppStateSnapshot`, `processBundleWithSnapshot`, `expandAppStateKeys`, `LTHashAntiTampering` |
| message secret | `deriveAddonKey`, `encryptAddon`, `decryptAddon`, `deriveBotMessageSecret`, bot message helpers |
| curve / crypto | `calculateAgreement`, `calculateSignature`, `generateKeyPair`, `verifySignature`, `md5`, `hkdf` |
| media | `generateProfilePicture`, `convertToWebP`, `getStickerMetadata`, `generateAudioWaveform`, `getImageDimensions` |
| voip | frame encode/decode helpers |

## Build

Requires Rust `1.100.0` with the `wasm32-unknown-unknown` target, `wasm-pack`, `wasm-opt` (binaryen), Node 20+.

```bash
npm install
npm run build
```

Output: `dist/index.js`, `dist/index.cjs`, `dist/index.d.ts`, `dist/wasm/{simd,nosimd}.wasm`, plus `pkg/elaina_encore.d.ts`.

Full parity with upstream `baileys-core@0.6.1`. Environment flags are read from `ELAINA_ENCORE_*`.

## License

MIT. Upstream copyright retained in [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
