# DCK Android — credits and licensing

DCK Android is an independent Android level editor maintained by
achris2bme-dev, inspired by Ben Morris's original Doom Construction Kit
(DCK), whose reference source is published at
https://github.com/benpetermorris/DCK. It is not an official product of
Ben Morris, id Software, or any publisher of Doom. See
[the reference notes](docs/ORIGINAL-DCK-REFERENCE.md). The Android editor
is an independent Java implementation; original DOS source is not bundled.

The newly authored DCK Android project code is offered under the GNU
General Public License, version 2 or (at your option) any later version
(SPDX: GPL-2.0-or-later). See LICENSE and LICENSES/GPL-3.0.txt.
This grant does not override a third-party file's own copyright or license.
The combined Android executable in this distribution is conveyed under
GNU GPL version 2, preserving individual upstream notices and grants.

Native playtesting uses DoomGeneric, maintained by ozkl and contributors:
https://github.com/ozkl/doomgeneric
Pinned commit: dcb7a8dbc7a16ce3dda29382ac9aae9d77d21284.
The original 1997 README.TXT is retained within the upstream source for
historical attribution; distribution relies on the accompanying GNU GPL
source licensing rather than the historical non-profit release language.
The Doom engine originated with id Software; DoomGeneric includes work by
the Chocolate Doom community and its predecessors. All upstream copyright
and licensing notices must be retained. The build copies the upstream
license into the APK and includes the pinned Android build sources in
the corresponding-source archive.

Changes by the DCK Android contributors (2026-12-26 and earlier):
Android JNI/platform bridge, AAudio sound adaptation, config persistence,
editor/runner integration and build scripts. Version 0.1.2 replaces the
upstream SHA-1 implementation with independently authored dck_sha1.c
under GPL-2.0-or-later, using the existing engine API and the published
SHA-1 algorithm (FIPS 180-4). The original GPL-3.0-or-later sha1.c is
neither built nor distributed. Unused desktop adapters and their icon,
platform-specific project files, and preview screenshots are not needed
to rebuild the Android executable and are omitted. Engine source headers
and original notices are unchanged; the Android adaptations are included.

Doom and Doom II game data are separate and not covered by this grant.
No commercial IWADs, graphics, music, samples, maps or game ROMs are
distributed. Users must provide lawfully obtained compatible game files.
