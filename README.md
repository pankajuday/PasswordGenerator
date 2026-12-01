# pg

`pg` is a terminal generator for strong passwords and cryptographic secrets.
It uses Java's `SecureRandom`, not a predictable pseudo-random generator.

Build and run:

```bash
mvn package
java -jar target/PasswordGenerator-1.0.0.jar --help
```

Generate a password:

```bash
java -jar target/PasswordGenerator-1.0.0.jar pw
java -jar target/PasswordGenerator-1.0.0.jar pw --length 28 --exclude-ambiguous
java -jar target/PasswordGenerator-1.0.0.jar pw --no-symbols --count 3
```

`pw` defaults to 20 characters and includes uppercase letters, lowercase letters, digits, and symbols. Every selected character group is represented in each password. Candidates containing entries from `src/main/resources/forbidden_words.txt` are rejected; configured substitutions in `substitutions.properties` are attempted before generating another candidate.

Generate a secret:

```bash
java -jar target/PasswordGenerator-1.0.0.jar sec
java -jar target/PasswordGenerator-1.0.0.jar sec --bytes 64 --format hex
```

`sec` defaults to 32 random bytes (256 bits), encoded as unpadded URL-safe Base64. This is suitable for a JWT HMAC signing secret when the algorithm and key size meet the requirements of the JWT library you use. Treat generated output as sensitive: do not commit it, add it to shell history, or share it in logs.

## Windows portable app

With JDK 21 on `PATH`, run the following in PowerShell:

```powershell
.\scripts\package-windows.ps1
```

JPackage creates a portable application image at `dist\pg`. WiX is not required. Run the console launcher directly:

```powershell
.\dist\pg\pg.exe pw
.\dist\pg\pg.exe sec --format hex
```

Keep the complete `dist\pg` directory when copying the application to another Windows computer, because it contains the launcher, application JAR, and bundled Java runtime.

### Integrate with Windows Terminal (Global Command)

To execute `pg` directly from PowerShell or CMD, configure a directory junction and add it to the user `PATH`.

**1. Install the application image**

Copy the complete application image to a permanent location:

```powershell
$source = (Resolve-Path ".\dist\pg").Path
$install = Join-Path $env:LOCALAPPDATA "Programs\pg"

New-Item -ItemType Directory -Force -Path $install | Out-Null

Copy-Item -Path "$source\*" `
    -Destination $install `
    -Recurse -Force
```

The application will be installed at:

```text
%LOCALAPPDATA%\Programs\pg\
├── pg.exe
├── app\
└── runtime\
```

**2. Create a directory junction**

Create a directory that points to the installed application image:

```powershell
$linkDir = Join-Path $env:LOCALAPPDATA "bin"
$link = Join-Path $linkDir "pg"

New-Item -ItemType Directory -Force -Path $linkDir | Out-Null

if (-not (Test-Path $link)) {
    New-Item -ItemType Junction -Path $link -Target $install
}
```

The directory junction provides a stable reference to the installation directory.

**3. Add the junction to user PATH**

```powershell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

$entries = @(
    $userPath -split ';' |
    Where-Object { $_ -ne "" }
)

if ($entries -notcontains $link) {
    $newPath = ($entries + $link) -join ';'

    [Environment]::SetEnvironmentVariable(
        "Path",
        $newPath,
        "User"
    )
}
```

Open a new PowerShell or CMD window to apply the updated PATH.

To use the command immediately in the current PowerShell session:

```powershell
$env:Path = "$link;$env:Path"
```

**4. Verify the installation**

```powershell
pg --version
pg --help

pg pw
pg pw --length 28 --exclude-ambiguous
pg sec --bytes 64 --format hex
```

Check the executable location:

```powershell
Get-Command pg
```

Or in CMD:

```cmd
where.exe pg
```

**5. Uninstall terminal integration**

Remove the user PATH entry:

```powershell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

$entries = @(
    $userPath -split ';' |
    Where-Object {
        $_ -ne "" -and $_.TrimEnd('\') -ine $link.TrimEnd('\')
    }
)

[Environment]::SetEnvironmentVariable(
    "Path",
    ($entries -join ';'),
    "User"
)
```

Remove the directory junction:

```powershell
cmd.exe /c "rmdir `"$link`""
```

Remove the installed application:

```powershell
Remove-Item -Path $install -Recurse -Force
```

## Linux portable app

With JDK 21 on `PATH`, run:

```bash
bash scripts/package-linux.sh
./dist/linux/pg/bin/pg pw
```

Keep the complete `dist/linux/pg` directory when distributing the application.

### Integrate with Linux Terminal (Global Command)

To execute `pg` directly from any terminal location, create a symbolic link inside `/usr/local/bin`.

**1. Install the application image**

Copy the complete application image to `/opt/pg`:

```bash
sudo mkdir -p /opt/pg

sudo cp -a dist/linux/pg/. /opt/pg/
```

The application will be installed at:

```text
/opt/pg/
├── bin/
│   └── pg
└── lib/
    ├── app/
    └── runtime/
```

**2. Create a symbolic link**

```bash
sudo ln -s /opt/pg/bin/pg /usr/local/bin/pg
```

The resulting symbolic link:

```text
/usr/local/bin/pg -> /opt/pg/bin/pg
```

`/usr/local/bin` is normally included in the system PATH, making the command globally accessible.

**3. Verify the installation**

```bash
pg --version
pg --help

pg pw
pg pw --length 28 --exclude-ambiguous
pg sec --bytes 64 --format hex
```

Check the command location:

```bash
which pg
```

Expected output:

```text
/usr/local/bin/pg
```

Verify the symbolic link:

```bash
ls -l /usr/local/bin/pg
readlink -f /usr/local/bin/pg
```

**4. Uninstall terminal integration**

Remove the symbolic link:

```bash
sudo rm /usr/local/bin/pg
```

Remove the application:

```bash
sudo rm -rf /opt/pg
```

### User-Level Installation (Without sudo)

Alternatively, install the application for the current Linux user without requiring administrator privileges:

```bash
mkdir -p ~/.local/opt/pg
mkdir -p ~/.local/bin

cp -a dist/linux/pg/. ~/.local/opt/pg/

ln -s ~/.local/opt/pg/bin/pg ~/.local/bin/pg
```

Add `~/.local/bin` to your PATH.

For Bash, add the following to `~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

For Zsh, add it to `~/.zshrc` instead.

Reload the shell configuration:

```bash
source ~/.bashrc
```

Execute the application:

```bash
pg --version
pg --help
pg pw
pg sec
```

## macOS portable app

With JDK 21 on `PATH`, run:

```bash
bash scripts/package-macos.sh
./dist/macos/pg.app/Contents/MacOS/pg pw
```

Keep the complete `dist/macos/pg.app` application bundle when distributing the application. The bundle is unsigned; signing and notarization are required before distributing outside your own Mac environment.