## Steps
1. In the Jellyfin Dashboard select the `Plugins -> Repositories` Tab and add the manifest `https://raw.githubusercontent.com/Divi-0/Jellyfin.Plugin.Crunchyroll/refs/heads/main/manifest.json`
2. Go to the `Catalog` and install `"Crunchyroll"`
3. The Requests to the Crunchyroll API need to bypass a bot detection. Install FlareSolverr via https://github.com/FlareSolverr/FlareSolverr?tab=readme-ov-file#installation
4. Go to the configuration page of the "Crunchyroll" plugin ``Plugins -> My Plugins -> Crunchyroll``
5. Enter the FlareSolverr URL (Example: `http://localhost:1234`)
6. Optional but recommended: Enter the path with your anime collection you want to scan (Example: `/mnt/Anime`)
7. Edit your folder structures, to have all features working [Usage](./Usage#folder-structure)

## Basic config

![image](https://github.com/user-attachments/assets/6c49c37b-05e2-4264-8090-c9d84d637fa1)
