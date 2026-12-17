# Novum WebGL test build

Test deployment of the Novum (cynor2.0) WebGL release build.

- Play: https://developersg89-arch.github.io/novum-webgl-test/
- Each build is a release with a `build.zip` asset; then run the "Deploy WebGL build to Pages" workflow.
- Files are Brotli-compressed `.unityweb`; the Unity loader unpacks them itself because GitHub Pages does not send `Content-Encoding: br`.
