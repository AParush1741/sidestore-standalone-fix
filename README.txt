PATCHED STANDALONE SIDESTORE BUILD BUNDLE

Contents
- patches/SideSign.patch: SideSign sign-in retry and anisette changes.
- patches/SideStore.patch: SideStore integration and standalone sign-in flow changes.
- .github/workflows/build-standalone.yml: GitHub Actions workflow to build ONLY standalone SideStore. It does not build or package LiveContainer.

Build method
1. Create a new GitHub repository (or a private fork) and add these three files while preserving their folder paths.
2. Open the repository's Actions tab.
3. Enable GitHub Actions if prompted.
4. Select "Build patched standalone SideStore" and choose "Run workflow".
5. Wait for the workflow to finish. Download the artifact named "Patched-Standalone-SideStore" from the successful run.

Pinned source
LiveContainer/SideStore commit:
6c257acf15ef95a47759aaf4ff73819d5305d03a

The patches are applied to this exact revision. Do not substitute a newer SideStore commit without checking/rebasing the patches.

Important
- The uploaded SideStore IPA is used only as a reference for its bundle ID/version. The source build creates a fresh IPA; it does not patch the compiled IPA in place.
- Build uses macOS GitHub Actions with Xcode 27.2, SwiftPM tests, ldid, and wget.
- This workflow does not sign the IPA with your Apple developer identity. Sign/install the resulting IPA with your normal sideloading method.
- Treat the result as unofficial and experimental. Test with an account you can recover, and never share Apple passwords, 2FA codes, pairing files, anisette data, certificates, or device identifiers.
- The supplied patches are third-party changes. Review their code and upstream licenses before redistributing a build.
