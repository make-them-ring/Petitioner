# Petitioner
## Installation and User Guide

Petitioner is a Python-based application for processing and reviewing petition forms.

Installation is automated. The included setup script installs the required dependencies, configures the Python environment, and creates the appropriate application launcher for your operating system.

**Quick Links**

- [Windows Installation](#windows)
- [macOS Installation](#macos)
- [Linux Installation](#linux)
- [Troubleshooting](#Troubleshooting)

---

# Petitioner
## Installation and User Guide

Petitioner is a Python-based application for processing and reviewing petition forms.

Installation is automated. The included setup script installs the required dependencies, configures the Python environment, and creates the appropriate application launcher for your operating system.

**Quick Links**

- [Windows Installation](#1-windows)
- [macOS Installation](#2-macos)
- [Linux Installation](#3-linux)
- [Troubleshooting](#4-troubleshooting)

---

## 1. Windows

### Step 1: Install Python

Petitioner requires Python 3 to run. Python must be installed before setting up Petitioner.

1. Visit the official [Python downloads page](https://www.python.org/downloads/).
2. Download the latest compatible Python 3 installer for Windows.
3. Run the installer.
4. **Important:** Check the box labeled **Add Python to PATH** before installing.
5. Complete the installation.

### Step 2: Download and Extract Petitioner

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Right-click the ZIP file and select **Extract All...**.
7. Choose a destination and click **Extract**.
8. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Step 3: Install Petitioner

1. Open the extracted Petitioner folder in File Explorer.
2. Double-click `setup.bat`.
3. Wait for the installation to finish.

The setup script automatically installs the required dependencies and creates a Petitioner desktop shortcut.

### Step 4: Launch Petitioner

Double-click the generated Petitioner desktop shortcut to launch the application.

You may move the shortcut wherever you wish.

---

## 2. macOS

### Step 1: Install Python

Petitioner requires Python 3 to run. Python must be installed before setting up Petitioner.

1. Visit the official [Python downloads page](https://www.python.org/downloads/macos/).
2. Download the latest compatible Python 3 installer for macOS.
3. Open the downloaded installer.
4. Follow the installation instructions to complete setup.

You can verify that Python is installed by opening Terminal and running:

```bash
python3 --version
```

### Step 2: Download and Extract Petitioner

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Double-click the ZIP file. macOS will automatically extract the project folder.
7. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Step 3: Install Petitioner

1. Open the extracted Petitioner folder in Finder.
2. Open Terminal from **Applications → Utilities**.
3. Type `cd ` (including the trailing space).
4. Drag the extracted Petitioner folder from Finder into the Terminal window.
5. Press Enter.
6. Run the setup script:

```bash
bash setup.sh
```

7. Wait for the installation to finish.

### Step 4: Launch Petitioner

After setup is complete, launch Petitioner by running:

```bash
bash run_petitioner.sh
```

Run this command from inside the extracted Petitioner folder.

---

## 3. Linux

### Step 1: Install Python

Petitioner requires Python 3 to run. Python must be installed before setting up Petitioner.

1. Open your Linux distribution's software manager or package manager.
2. Search for **Python 3**.
3. Install Python 3 if it is not already installed.

You can verify that Python is installed by opening a terminal and running:

```bash
python3 --version
```

If Python is missing, install it using your distribution's package manager.

### Step 2: Download and Extract Petitioner

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Right-click the archive.
7. Select **Extract Here** or **Extract To...**, depending on your file manager.
8. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Step 3: Install Petitioner

1. Open the extracted Petitioner folder in your file manager.
2. Right-click an empty area inside the folder.
3. Select **Open in Terminal** or **Open Terminal Here** (wording varies by desktop environment).
4. Run the setup script:

```bash
bash setup.sh
```

5. Wait for the installation to finish.

The setup script automatically installs the required dependencies and creates a Petitioner desktop launcher.

### Step 4: Launch Petitioner

After setup is complete, double-click the generated `Petitioner.desktop` file to launch the application.

You may move the desktop launcher wherever you wish.

---

## 4. Troubleshooting

### Python is not installed or recognized

Petitioner requires Python 3 to run.

If the setup script reports that Python is missing:

- **Windows:** Reinstall Python and make sure **Add Python to PATH** is selected.
- **macOS:** Install Python using the official [Python macOS installer](https://www.python.org/downloads/macos/).
- **Linux:** Install Python 3 using your distribution's package manager.

Restart the setup process after installing Python.

### Installation fails

If the setup process encounters an error:

1. Make sure you have an active internet connection.
2. Verify that you extracted the entire Petitioner archive.
3. Make sure `requirements.txt` is present in the project folder.
4. Run the setup script again.
5. Save any error messages displayed in the terminal.

### Petitioner does not launch

If the application fails to open:

- Verify that the setup process completed successfully.
- Make sure the original Petitioner folder has not been moved or deleted.
- Check your log folder for errors.

If the problem persists, provide the associated log files along with your operating system and version.

---

## 5. Important Notes

- **Keep the project folder intact.** The application and its virtual environment rely on files stored inside the extracted directory.
- **Install Python before setup.** Petitioner requires Python 3 to create its virtual environment and install dependencies.
- **Internet connection required for initial setup.** Python dependencies are downloaded during installation.
- **First-time setup may take several minutes.** Installation time depends on your internet connection and computer.
- **Separate installation for each operating system.** Use the appropriate setup script for Windows, macOS, or Linux.
- **Do not delete `.venv`.** This directory contains the Python environment and dependencies required to run Petitioner.

---

**Petitioner**  
Installation and User Guide
### Download and Extract

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Right-click the ZIP file and select **Extract All...**.
7. Choose a destination and click **Extract**.
8. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Install

1. Open the extracted Petitioner folder in File Explorer.
2. Double-click `setup.bat`.
3. Wait for the installation to finish.

The setup script automatically installs the required dependencies and creates a Petitioner desktop shortcut.

### Launch

Double-click the generated Petitioner desktop shortcut to launch the application.

You may move the shortcut wherever you wish.

---

## 2. macOS

### Download and Extract

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Double-click the ZIP file. macOS will automatically extract the project folder.
7. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Install

1. Open the extracted Petitioner folder in Finder.
2. Open Terminal from **Applications → Utilities**.
3. Type `cd ` (including the trailing space).
4. Drag the extracted Petitioner folder from Finder into the Terminal window.
5. Press Enter.
6. Run the setup script:

```bash
bash setup.sh
```

7. Wait for the installation to finish.

### Launch

After setup is complete, launch Petitioner by running:

```bash
bash run_petitioner.sh
```

Run this command from inside the extracted Petitioner folder.

---

## 3. Linux

### Download and Extract

1. Locate the green **Code** button near the top of the GitHub repository.
2. Click **Code** to open the download menu.
3. Select **Download ZIP**.
4. Wait for the ZIP archive to finish downloading.
5. Locate the downloaded ZIP file.
6. Right-click the archive.
7. Select **Extract Here** or **Extract To...**, depending on your file manager.
8. Open the extracted Petitioner folder.

**Important:** Make sure you are working inside the extracted project folder, not the ZIP archive itself. Keep the folder and its contents together.

### Install

1. Open the extracted Petitioner folder in your file manager.
2. Right-click an empty area inside the folder.
3. Select **Open in Terminal** or **Open Terminal Here** (wording varies by desktop environment).
4. Run the setup script:

```bash
bash setup.sh
```

5. Wait for the installation to finish.

The setup script automatically installs the required dependencies and creates a Petitioner desktop launcher.

### Launch

After setup is complete, double-click the generated `Petitioner.desktop` file to launch the application.

You may move the desktop launcher wherever you wish.

---

## 4. Troubleshooting

### Python is not installed

Petitioner requires Python 3 to run.

If the setup script reports that Python is missing, install a compatible version from:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

Restart the setup process after installation.

### Installation fails

If the setup process encounters an error:

1. Make sure you have an active internet connection.
2. Verify that you extracted the entire Petitioner archive.
3. Make sure `requirements.txt` is present in the project folder.
4. Run the setup script again.
5. Save any error messages displayed in the terminal.

### Petitioner does not launch

If the application fails to open:

- Verify that the setup process completed successfully.
- Make sure the original Petitioner folder has not been moved or deleted.
- Check your log folder for errors.

If the problem persists, provide the log files associated with the session along with your operating system.

---

## 5. Important Notes

- **Keep the project folder intact.** The application and its virtual environment rely on files stored inside the extracted directory.
- **Internet connection required for initial setup.** Python dependencies are downloaded during installation.
- **First-time setup may take several minutes.** Installation time depends on your internet connection and computer.
- **Separate installation for each operating system.** Use the appropriate setup script for Windows, macOS, or Linux.
- **Do not delete `.venv`.** This directory contains the Python environment and dependencies required to run Petitioner.

---
