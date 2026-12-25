<!-- JEROMEX-LICENSE-START -->
<div align="center">

![Closed Source](https://img.shields.io/badge/Source-Closed-e11d48?style=for-the-badge)
![Private Use](https://img.shields.io/badge/License-Private_Use_Only-0891b2?style=for-the-badge)
![Freeware](https://img.shields.io/badge/Price-Freeware-16a34a?style=for-the-badge)
![Commercial Use](https://img.shields.io/badge/Commercial_Use-Prohibited-dc2626?style=for-the-badge)

**Proprietary Software · Free for private use only**

Kostenlose Privatnutzung · Keine kommerzielle Nutzung · Closed Source

[License / Lizenz](LICENSE)

Copyright © 2026 Malte Speck (JeromeX)

</div>

<!-- JEROMEX-LICENSE-END -->

# PIWIGO-DIRECT-RE-STORE-TOOL
A powerful, standalone Windows tool designed to restore images in a **Piwigo Gallery**. It intelligently matches local backup files against the Piwigo database and uploads them via SCP directly into the correct directory structure on the server.

This tool is ideal for scenarios where the database still exists, but the physical image files on the server have been lost, corrupted, or need to be re-uploaded.

# PIWIGO DIRECT RE-STORE TOOL (C# Final Edition)

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square)
![Language](https://img.shields.io/badge/Language-C%23-239120?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## 🚀 Features

* **Intelligent Restore:** Queries the MySQL database (`piwigo_images`) to determine the exact target path (e.g., `./upload/2023/10/xyz.jpg`) for every local file.
* **Direct SCP:** Fast and secure file transfer via SSH/SCP protocol.
* **Standalone:** No installation required. Runs as a single `.exe` file (C# 5.0 compatible, no external DLL dependencies).
* **Security:**
    * Supports both SSH-Key and Password authentication.
    * Stores credentials locally encrypted using Windows DPAPI in `jx_restore_creds_csharp.xml`.
    * Stores logs in a custom, encrypted database format `jx_restore_log.db`.
* **Modern UI:** Dark Mode design with Neon accents and an integrated Log History Viewer.
* **Multi-Language:** Switch instantly between English and German.

---

### Prerequisites
* Windows 10 or 11
* .NET Framework (pre-installed on Windows)

## 📖 Usage

1.  Start **`PiwigoRestore.exe`**.
2.  **SSH Connection:**
    * Enter Host (IP/Domain), Port (Default 22), and SSH User.
    * Select your SSH Key (recommended) or enter your SSH Password.
3.  **Database:**
    * Enter the MySQL credentials for the Piwigo database (DB User, DB Name, DB Password).
4.  **Paths:**
    * **Local:** Select the folder on your PC containing your backup images.
    * **Remote:** Enter the absolute path to the Piwigo installation on the server (e.g., `/var/www/html/piwigo`).
5.  Click **START UPLOAD**.

> **Note:** The tool automatically creates missing subdirectories on the server.

---

## 🔒 Security Notes

* **Credentials:** Saved passwords are encrypted using the Windows Data Protection API (DPAPI). They can only be decrypted on the same PC by the same Windows user.
* **Logs:** The log file `jx_restore_log.db` is fully encrypted to protect sensitive path or server information. It can only be read using the tool's built-in "LOG HISTORY" viewer.

---

## 👨‍💻 Author & Copyright

**© 2025 Malte Speck**

Developed as a "Final Edition" in C# for maximum compatibility and security without external dependencies.
