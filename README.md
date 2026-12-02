# Instant Surgery 0.9.6

Character customization mod for Crimson Desert.
Includes the 0.9.6 graphics overlay compatibility update.

## Build

Install Visual Studio 2022 with Desktop development with C++ and Windows SDK,
and Python 3. Open an x64 Native Tools Command Prompt, change to this folder
and run build.cmd. The release archive is written to dist/.

source/ contains runtime, editor, profile and UI code and its dependencies.
package/ contains the default configuration. Existing user profiles and
configuration should be retained when installing an update.

Game bindings are version-specific. Building successfully does not establish
compatibility with a different game executable or graphics configuration.

See LICENSE.txt for community continuation permission. Third-party notices
and licenses are retained in THIRD_PARTY_NOTICES.txt and LICENSES/.
