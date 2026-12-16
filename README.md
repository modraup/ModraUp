<p align="center">
  <a href="https://www.modraup.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/logo-dark.svg">
      <img src="assets/logo.svg" width="264" alt="ModraUp">
    </picture>
  </a>
</p>

<p align="center"><strong>Free 3D modeling for the web, macOS, Windows and Linux</strong></p>

<p align="center">
  <a href="https://github.com/modraup/ModraUp/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/modraup/ModraUp"></a>
  <a href="https://github.com/modraup/ModraUp/releases"><img alt="Total release downloads" src="https://img.shields.io/github/downloads/modraup/ModraUp/total"></a>
  <a href="https://github.com/modraup/ModraUp/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/modraup/ModraUp"></a>
  <a href="https://github.com/modraup/ModraUp/issues"><img alt="Open issues" src="https://img.shields.io/github/issues/modraup/ModraUp"></a>
</p>

<p align="center">
  <strong><a href="https://app.modraup.com/">Try it in your browser</a> · <a href="https://github.com/modraup/ModraUp/releases/latest">Download desktop</a> · <a href="https://www.modraup.com/help/">Help</a> · <a href="https://ruby.modraup.com/">Ruby API</a></strong>
</p>

[![ModraUp for Web — start modeling in your browser without installing anything](assets/readme/web.svg)](https://app.modraup.com/)

## Build your first model

[Open ModraUp for Web](https://app.modraup.com/), draw a rectangle and use **Push/Pull** to turn it into a solid. Draw a smaller rectangle on one face and push it inward to make a recess. Orbit around the model to check the depth.

Prefer to explore an existing design? [Download the sample house](https://raw.githubusercontent.com/modraup/ModraUp/main/assets/SmallHouse.osk3d) and open it in ModraUp.

<p align="center">
  <a href="https://app.modraup.com/"><img src="assets/readme/ipad-rounded.png" width="49%" alt="Model on iPad with touch gestures and Apple Pencil"></a>
  <a href="https://app.modraup.com/"><img src="assets/readme/cloud-rounded.png" width="49%" alt="Open and save models with Google Drive or OneDrive"></a>
</p>

The web app uses the same modeling engine as the desktop app. You can work with local files or connect cloud storage. On smartphones, you can view models but editing requires a computer or iPad.

## Get the desktop app

[Download the latest release](https://github.com/modraup/ModraUp/releases/latest) and choose the file for your system.

| Platform | Processor | Package |
| --- | --- | --- |
| macOS | Apple Silicon | `.dmg` |
| Windows | x64 | `.msi` |
| Linux | x86_64 or ARM64 | `.tar.xz` |

**Working with SketchUp files?** ModraUp can import and export `.skp` files. Save a native `.osk3d` copy to preserve section entities and shadow settings that may not survive an SKP round trip.

**Building extensions?** The desktop app supports Ruby extensions. Check the [ModraUp Ruby API documentation](https://ruby.modraup.com/) and test each plugin individually, as compatibility is still evolving.

## Help and feedback

Visit the [Help Center](https://www.modraup.com/help/) or [report an issue](https://github.com/modraup/ModraUp/issues). Include the app version, operating system, browser if applicable, and steps to reproduce the problem.

ModraUp is free to use. The application source code is currently private.
