Welcome to the etcher (installer for <TBD_NAME> OS wiki!

Requirements:
* Ubuntu (or Debian based distribution).
* git
* node-js (and npm, jq)

Building and Run (On Debian):
1. Clone the repository: `git clone https://github.com/tegan-lamoureux/etcher.git`.
2. Change into the new repository (and update submodules): `cd etcher` and `git submodule update --init`.
3. Build: `make electron-develop` and then `make webpack`.
4. Run: `npm start`.