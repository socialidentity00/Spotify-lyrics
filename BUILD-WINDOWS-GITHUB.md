# Build Lyric Notch for Windows (without installing Rust on your PC)

This project includes a GitHub Actions workflow that builds the Windows installer on a GitHub-hosted Windows machine. Your PC only needs a browser to download the finished installer.

## One-time setup

1. Create a new repository at https://github.com/new. A private repository is fine.
2. Extract `lyric-notch-fixed-github-build.zip` on your PC.
3. Open the extracted `lyric-notch-main` folder. Upload **the contents of this folder** to the repository root using **Add file → Upload files**. Do not upload the ZIP as a single file. Make sure the `.github` folder is included; in File Explorer, enable **View → Show → Hidden items** if needed.
4. Commit the uploaded files to the `main` branch.

## Download the installer

1. Open the repository on GitHub and select the **Actions** tab.
2. Open **Build Lyric Notch for Windows**. A run should start automatically after the commit.
3. Wait until the run shows a green check mark, then open that run.
4. At the bottom, under **Artifacts**, download `Lyric-Notch-Windows-Installer`.
5. Extract the downloaded artifact ZIP and run the `.exe` installer inside it.

No Rust, Cargo, Visual Studio, or C++ Build Tools need to be installed on your PC for this cloud build. GitHub Actions availability and usage limits depend on your GitHub account and repository settings.
