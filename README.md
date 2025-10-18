# My xbps-src Templates for Void Linux

This repository contains my xbps-src templates for installing third-party software not available in the official Void Linux repositories or the `void-packages` repository.

*Note*: These templates were created for 64-bit systems with glibc.

## Available Software

The following templates are available in this repository:

- **Bitwarden** - Password Manager
- **Brave** - Web Browser
- **Floorp** - Web Browser
- **Freetube** - Private YouTube Client
- **Heroic** - Free and open-source Epic Games, GOG, and Amazon Prime Games Launcher for Linux
- **Librewolf** - Web Browser
- **Onlyoffice** - Office Suite
- **Proton Mail** - Desktop App for the Proton Mail Service
- **Seamonkey** - Lightweight Web Browser
- **Temurin 25 JDK** - Java Development Kit focused on performance
- **Zen** - Web Browser

## Usage

### Prerequisites

1. **Clone the Void Linux packages repository**:
   ```bash
   git clone https://github.com/void-linux/void-packages.git
   cd void-packages
   ./xbps-src binary-bootstrap
   ```

2. **Clone this repository**:
   ```bash
   git clone https://codeberg.org/the_void_walker/my-xbps-src-templates.git
   ```

3. **Copy the templates**:
   Copy the contents of the `my-xbps-src-templates` folder into the `srcpkgs` directory of `void-packages`.

### Building and Installation

1. **Build a package**:
   While in the `void-packages` directory, run:
   ```bash
   ./xbps-src pkg <package-name>
   ```
   Example:
   ```bash
   ./xbps-src pkg heroic
   ```

2. **Install the built package**:
   ```bash
   xbps-install --repository hostdir/binpkgs <package-name>
   ```
   Alternatively, use the `xi` utility from the `xtools` package:
   ```bash
   sudo xbps-install -S xtools
   xi <package-name>
   ```
   Example:
   ```bash
   xbps-install --repository hostdir/binpkgs heroic
   # or
   xi heroic
   ```

## Updating Templates

### Automatic Update
In the `my-xbps-src-templates` directory, run:
```bash
git pull origin main
```

### Manual Update
If a template is not updated, manually modify the `version` and `checksum` variables in the respective template file.

### Rebuild and Update
After updating, rebuild and reinstall the package:
```bash
./xbps-src pkg <package-name> && xi <package-name>
```
Example:
```bash
./xbps-src pkg heroic && xi heroic
```

## Contributing
Contributions are welcome! If you have suggestions for improving these templates or want to add new ones, feel free to:
- Open an issue
- Submit a pull request

## Contact
If you have questions or need help:
- Open an issue in the repository
- Contact me at [the_void_walker@disroot.org]

## Acknowledgments
- Thanks to the Void Linux team for creating this excellent distribution
- To the void-packages maintainers for their work
- To the developers of the software included in these templates

## Additional Notes
- These templates are maintained unofficially
- Updates may have some delay compared to official software releases
- Please report any issues you encounter during installation

---

**Enjoy using these packages on Void Linux! 🐧**
