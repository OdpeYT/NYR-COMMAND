
# _   ___   ______        ____ ___  __  __ __  __    _    _   _ ____
#| \ | \ \ / /  _ \      / ___/ _ \|  \/  |  \/  |  / \  | \ | |  _ \
#|  \| |\ V /| |_) |____| |  | | | | |\/| | |\/| | / _ \ |  \| | | | |
#| |\  | | | |  _ <_____| |__| |_| | |  | | |  | |/ ___ \| |\  | |_| |
#|_| \_| |_| |_| \_\     \____\___/|_|  |_|_|  |_/_/   \_\_| \_|____/

**A New Year countdown directly from your Linux terminal.**

NYR-Command is a lightweight countdown application written in C that displays the time remaining until the next New Year.

It features a large digital-style counter, automatically centered in your terminal and updated every second.

The project is designed to be simple, lightweight, and easy to compile, without requiring additional external libraries.

## ✨ Features

- **Large digital counter:** Large numbers displayed in the center of your terminal.
- **Real-time updates:** The countdown refreshes every second.
- **Two operating modes:** `instantly` and `non-instant`.
- **Local time detection:** Uses your system's local date, time, and timezone.
- **Persistent configuration:** Saves preferences in `nyr.conf`.
- **New Year celebration:** Displays `HAPPY NEW YEAR!` when the countdown reaches zero.
- **Lightweight:** Written in C with no additional external dependencies.
- **Linux terminal support:** Uses ANSI escape sequences and Unicode characters.

## 📋 Requirements

Before installing NYR-Command, make sure you have:

- A Linux distribution.
- GCC.
- A terminal emulator supporting Unicode and ANSI escape sequences.
- Basic compilation tools.

On Debian and Debian-based distributions, install GCC with:

```bash
sudo apt update
sudo apt install gcc
```

## 📥 Installation

### 1. Clone the repository

```bash
git clone https://github.com/USERNAME/NYR-Command.git
```

Navigate to the project directory:

```bash
cd NYR-Command
```

Alternatively, download the source code directly from GitHub and extract it.

### 2. Compile the source code

NYR-Command uses a single C source file.

Compile it using GCC:

```bash
gcc -std=c11 -Wall -Wextra -O2 nyr.c -o nyr
```

This generates the executable named `nyr`.

### 3. Run NYR-Command

Start the application:

```bash
./nyr
```

On the first launch, the program displays its banner and asks you to select an operating mode.

## 🚀 Operating Modes

NYR-Command provides two different countdown modes.

### `instantly`

Starts a countdown toward the next January 1st at exactly 00:00:00, using your system's local time.

Example:

```text
NYR-Command

Select mode:
1) instantly
2) non-instant

Mode > 1
```

After configuration, the terminal displays the large countdown.

When the countdown reaches zero, the program displays:

```text
HAPPY NEW YEAR!
```

After the celebration message, it automatically starts counting down toward the following New Year.

### `non-instant`

Allows you to configure a time interval in minutes.

For example:

```text
Mode > 2
Minutes > 60
```

The program works as follows:

1. Counts down toward New Year.
2. Displays `HAPPY NEW YEAR!`.
3. Starts displaying elapsed time as a negative countdown.
4. Once the configured interval expires, it starts counting down toward the following New Year.

For example, with a 60-minute interval, the program displays the elapsed time after New Year using a negative value. After those 60 minutes, the countdown resets to the next annual New Year target.

## ⚙️ Available Commands

| Command | Description |
|---|---|
| `./nyr` | Starts NYR-Command. |
| `./nyr --help` | Displays the help information. |
| `./nyr --version` | Displays the installed version. |
| `./nyr --change-mode` | Changes the operating mode and configuration. |

### Changing the configuration

You can change your configuration without manually editing the configuration file:

```bash
./nyr --change-mode
```

Your changes are saved and used on subsequent executions.

## 📁 Project Structure

```text
NYR-Command/
├── nyr.c
├── nyr
├── nyr.conf
└── README.md
```

- `nyr.c`: Main application source code.
- `nyr`: Compiled executable.
- `nyr.conf`: Automatically generated configuration file.
- `README.md`: Project documentation.

The executable is generated during compilation and does not need to be included in the GitHub repository.

## 🛠️ Configuration

NYR-Command stores its preferences in `nyr.conf`, located in the current working directory.

The configuration file stores the selected operating mode and the configured time interval.

If you delete `nyr.conf`, the program will ask you to configure it again on the next launch.

## ⌨️ Stopping the application

To stop the countdown, press:

```text
Ctrl + C
```

## 🔧 Troubleshooting

**The countdown does not display correctly**

Make sure your terminal supports Unicode characters and ANSI escape sequences.

**GCC cannot find `nyr.c`**

Make sure you are inside the directory containing the source code.

**The configuration is not being saved**

Check whether you have write permissions in the directory where you are running the program.

**The countdown displays an incorrect time**

Check your system date, time, and timezone settings.
