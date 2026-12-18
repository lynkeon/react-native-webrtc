# LYNKEON fork of react-native-webrtc

This repository is a fork of
[react-native-webrtc/react-native-webrtc](https://github.com/react-native-webrtc/react-native-webrtc).
It keeps the upstream package name, native names and WebRTC binaries, so it installs in place of the upstream
package:

```json
"react-native-webrtc": "github:lynkeon/react-native-webrtc#<commit sha>"
```

Pin a commit, never a branch.

## What this fork adds

| Change | Platform | Why |
| --- | --- | --- |
| `WebRTCModule.getPeerConnectionFactory()` and `WebRTCModule.registerTrack(...)` | Android | Lets another native module create a source and a track with this module's factory, feed the source itself, and hand the track over so JavaScript can use it by its ID. Upstream keeps the factory package-private and the track registry private. |
| `+[WebRTCModule currentModule]` | iOS | Gives another native module the instance that React Native created. `peerConnectionFactory`, `localTracks` and `workerQueue` were public properties already, but a module that React Native did not create had no way to reach the instance. Add to `localTracks` on `workerQueue`. |

The branch `external-video-tracks` holds exactly these changes on top of upstream, with nothing else, so that
it can be offered upstream as it is. Keep it free of anything that is specific to this fork.

## Keeping up with upstream

Merge `upstream/master` after each upstream release, then check that every row of the table above is still in
place. Keep the fork's changes small and separate from upstream code so that merges stay clean, and offer each
one upstream so that it can be dropped here once upstream has it.

## The built output is committed

`lib/` is committed here, although `.gitignore` lists it as upstream does. A git dependency gets `lib/` only from
its `prepare` script, and that script does not run where npm is set to ignore scripts, which leaves the package
without its type declarations and its CommonJS build.

After every change to `src/`, and after every upstream merge, build and commit it again:

```sh
npm install --ignore-scripts
npx bob build && node tools/postbuild.mjs
git add -f lib
```
