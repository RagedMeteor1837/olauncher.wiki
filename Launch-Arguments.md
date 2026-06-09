## CLI Flags

These must all be passed in the following form: `java -jar olauncher.jar --forceUpdate`

* `--workDir <path>`<br>
Override the Minecraft working directory (.minecraft)

* `--proxyHost <host>`<br>
SOCKS proxy hostname to route all launcher network traffic through

* `--proxyPort <port>`<br>
SOCKS proxy port. Defaults to 8080. Requires --proxyHost

* `--winTen`<br>
Forces the launcher to assume the host OS is Windows 10

* `--forceUpdate`<br>
Forces the self-update check and dialog to run even if the launcher is current, or the build is a dirty working build

* `--user <uuid>`<br>
Pre-select the authenticated user by UUID on startup, skipping the account picker

---

## JVM system properties

These must all be passed with a "-D" preceding them, for instance: `java -Ddev.figboot.olauncher.forceUpdate=true -jar olauncher.jar`

* `dev.figboot.olauncher.forceUpdate`<br>
Same effect as --forceUpdate. Set to true to force the update check

* `dev.figboot.olauncher.URLNews`<br>
Override the News tab URL

* `dev.figboot.olauncher.URLAbout`<br>
Override the About tab URL

* `dev.figboot.olauncher.URLGitHub`<br>
Override the GitHub repo link shown in the About tab sidebar

* `dev.figboot.UseJFXBrowser`<br>
Set to true to use a JavaFX WebView for the embedded browser tabs instead of the default fallback. Requires _jfxrt.jar_ present in $JAVA_HOME/lib/

* `net.minecraft.launcher.WindowTitle`<br>
Override the launcher window title. Example: -Dnet.minecraft.launcher.WindowTitle="Not OLauncher"

* `dev.figboot.autool.simulateOldRedist`<br>
Simulates the launchers build date as 1970-01-01. true or false.