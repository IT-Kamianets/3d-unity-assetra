# AI.md: 3d-unity-assetra (for coding agents)

`com.itkamianets.3d-unity-assetra` connects a Unity game to Assetra (assetra.itkamianets.com), one library of 3D
models shared between games. The game lists the models it needs in `assetra.json`, Assetra fills them, and the filled
models come back into the game. It is an Editor tool plus a REST client. Namespaces `WebArt.Assetra` (Runtime) and
`WebArt.Assetra.Editor`; assemblies `WebArt.Assetra.Runtime`, `WebArt.Assetra.Editor` (Editor only, references
Runtime) and `WebArt.Assetra.Tests.Editor`. Needs `com.unity.nuget.newtonsoft-json` and
`com.unity.modules.unitywebrequest`; it depends on no other engine package. Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/AssetraClient.cs` | `AssetraClient(idToken, apiUrl = DefaultApiUrl)`: products (`ListAsync`, `GetAsync`, `PutAsync`, `DeleteAsync`), `UploadAsync`, projects (`ListProjectsAsync`, `GetProjectAsync`, `PutProjectAsync`, `DeleteProjectAsync`, `SyncProjectAsync`), placeholders (`List/Get/Put/Fill/DeletePlaceholderAsync`, `PlaceholderUrlId`), models (`ListModelsAsync`, `GetModelAsync`, `CreateModelAsync`), collections (`ListCollectionsAsync`, `GetCollectionAsync`, `CreateCollectionAsync`), `DownloadAsync`. |
| `Runtime/AssetraHttp.cs` | `AssetraHttp.SendAsync`, `GetBytesAsync`, `AssetraHttpException` (`Status`). |
| `Runtime/AssetraProduct.cs` | `AssetraProduct`, `AssetraDetails`, `AssetraDimensions`: the library entry of a model. |
| `Runtime/AssetraTypes.cs` | `AssetraSource`, `AssetraModelRef`, `AssetraPlaceholder` (`IsFilled`), `AssetraProject`, `AssetraModel`, `AssetraCollection`, `AssetraSyncResult`. |
| `Editor/AssetraAuth.cs` | static `AssetraAuth`: `ClientId`, `ClientSecret`, `Configured`, `SignedIn`, `Email`, `SignInAsync`, `GetIdTokenAsync`, `SignOut`, `UseToken`, and the pure PKCE and Firebase request builders (`NewVerifier`, `Challenge`, `AuthUrl`, `ExchangeBody`, `IdpUrl`, `IdpBody`, `RefreshUrl`, `RefreshBody`, `TryReadOauthFile`). |
| `Editor/AssetraProjectFile.cs` | static `AssetraProjectFile`: reads and writes `assetra.json` (`Parse`, `Serialize`, `Info`, `BuildSyncBody`, `FindAsset`, `SourcePathFor`, `SetSourceIfMissing`, `InsideRoot`); `AssetraProjectInfo`. |
| `Editor/AssetraSync.cs` | `AssetraSync.RunAsync(client, path, prune, download)`, `AssetraSyncReport`. |
| `Editor/AssetraPush.cs` | `AssetraPush.RunAsync(client, path, collectionId)`: uploads local GLBs of empty placeholders. |
| `Editor/AssetraWindow.cs` | `AssetraWindow : EditorWindow`, menu `Window/Assetra` (project sync, collections, publish a model). |
| `Editor/ModelMetadataExtractor.cs` | `ModelMetadataExtractor.Extract(GameObject)` returns an `AssetraProduct` (polygons, vertices, meshes, LODs, bones, clips, materials, textures, size, `game:<product name>` tag); `Slugify`. |
| `Tests/Editor/AssetraTests.cs` | Edit-mode tests: sign-in requests, PKCE, `assetra.json` reading, sync body, path check. |

## Usage rules

- Every call sends a Firebase ID token of the Assetra project (`vroom-8ef42`) as `Authorization: Bearer`. The API
  refuses tokens of any other Firebase project, so do not pass a game's own account token.
- The game owns `assetra.json` (a `3d-asset-schema` library in the repository root). A sync never removes an
  entry, never overwrites an existing file and never writes outside the repository (`InsideRoot`). `prune` is off
  by default and deletes placeholders only, never models.
- Keep the Google OAuth client id and secret in the developer's Editor preferences, never in the project.
- Admin rights are decided by the API from the verified Google email, not by this package.
- Keep game specifics out of this package; it must stay usable by any game.

## Traps

- It is an Editor tool: `AssetraAuth`, sync and push live in the Editor assembly and are not in builds. The Runtime
  assembly holds only the client and types.
- Files above 7 MB are not uploadable yet (the `/api/cloudflare/upload-intent` direct upload is open). Importing a
  listed model into the project is not implemented.
- A placeholder id with `/` is written `__` in URLs (`AssetraClient.PlaceholderUrlId`).
- A token pasted from the Assetra site works for about an hour.
- The assembly names keep the older `WebArt.Assetra.*` prefix; do not rename them without migrating references.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or write it by hand and check with `node .release/check-package.mjs`. Never
  rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. The package has not been tried against the live API with a
real Google sign-in. Compile and run the Test Runner (EditMode) in Unity 6000.6 before opening a pull request and
say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.
