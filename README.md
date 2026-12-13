# MyTcl

A Tcl/Tk editor, debugger, form designer and builder for Windows and Linux. Write [incr Tcl], snit, TclOO and XOTcl programs with completion and checks as you type. Debug them with breakpoints inside procs and methods, lay out their windows with the mouse, and build each one into a single executable.

MyTcl also writes, checks, runs and debugs **ns-2 network simulation scripts**. It draws a script's topology without running ns and runs parameter sweeps. See [ns-2 scripts](#ns-2-scripts).

![MyTcl stopped at a breakpoint inside an [incr Tcl] method: the editor with breadcrumbs and reference counts, the code outline, and the Variables pane with the method's arguments and the object's variables](screenshot.png)

**[Download the latest version](https://github.com/hanulso78/mytcl-release/releases/latest)**

Website: [hanulso78.github.io/mytcl-release](https://hanulso78.github.io/mytcl-release/) · **[Buy a license](https://hanulso78.github.io/mytcl-release/#pricing)**: Personal $99, Company $990, one-time.

This repository only hosts the release files. Each release has a zip file for Windows and a tar.gz file for Linux.

## Features

**Editor**

- Scintilla editor with syntax colors, folding, minimap, breadcrumbs and sticky lines (the heads of the blocks you are in stay at the top)
- Completion and call tips for the commands, subcommands and options of Tcl, Tk, ttk, [incr Tcl], TclOO, snit, Tcllib, BWidget, BLT, TkTreeCtrl, Tktable, Tablelist, tkribbon and more, and for the widgets your code creates
- Completion, go to definition (F12), peek definition (Alt+F12), find references and rename for your own procs, methods and classes
- Checks as you type: braces and quotes left open, the wrong number of arguments, names that look mistyped, unused variables, `expr` without braces
- Code outline, find in files, quick open (Ctrl+P), go to symbol, command palette, several carets and rectangular selection
- Regular expression tester, file comparison, snippets, line tools, colors shown in their color
- Vim keys (Edit › Vim Keys): normal, insert and visual modes, motions, operators with text objects, registers, `.` to repeat, search and `:w :q :s/a/b/g`
- A TODO pane with the TODO, FIXME and HACK comments of your files, and keys of your own for any command (Options › Keys)
- Files are read and saved in their own encoding and line endings (UTF-8, UTF-16, CP949, Shift-JIS and others)

**Debugger**

- Step into, over and out, run to cursor, pause and restart, for programs on Tcl 8.5, 8.6 and 9.0
- Set Next Statement (Ctrl+Shift+F10) goes on from another line of the proc, and Restart Frame calls the proc stopped in again with the same arguments
- Apply on Save: saving a file redefines the procs and methods that changed in the running program, without starting it again
- Breakpoints inside procs and inside [incr Tcl], snit, TclOO, XOTcl/NX and OTcl methods, and in the event callbacks of Tk programs
- Conditional breakpoints, pass counts and log points, breakpoints on a variable being written or a proc being entered, break on errors
- Variables, Watch, Call Stack and Breakpoints panes, a debug console that runs Tcl in the stopped program, and a line profile
- Child interpreters and threads are debugged too
- Tk Inspector: the widget tree of the running program, with the options, layout and bindings of a widget; click a widget in the program to pick it, and change its options while it runs
- Remote debugging of a Tcl program on another computer, in a virtual machine or in a container

**Tests and coverage**

- A Tests pane for tcltest files: run all, the failed ones, one file or one test; debug a test; run them again when a file is saved
- Coverage: the lines that never ran get a red bar in the margin, and a report shows each file with how much of it ran

**Form designer**

- Place Tk, ttk, BWidget, tkribbon, BLT, Tktable, TkTreeCtrl, Tablelist and mkWidgets widgets with the mouse, and set their options in a property pane
- place, grid and pack layouts, a menu bar, a ribbon, tool bars, a status bar and dock panes
- Double-click a widget to write its event proc. A form is saved as a `.ui` file, which is a plain Tcl script
- Preview (F5) runs the form with its code

**Builder**

- Builds a single executable with tclkit (Tcl 8.5, 8.6 or 9.0), with build profiles such as Release and Debug
- Finds the packages your scripts require and puts them in the executable
- Windows version information, manifest and icon

**ns-2 scripts**

- Completion and call tips for ns-2.35 scripts: the classes after `new`; the commands of `$ns`, nodes, links, agents and applications; and variables such as `window_`, also inside `$ns at 1.0 "$ftp start"`
- Checks for what ns runs without a word but is wrong: no `$ns run`, `finish` without `exit`, agents not attached or connected, applications never started, and mistyped class names. The quick fix (Ctrl+.) adds what is missing
- Run (Ctrl+F5) runs the script with ns and shows the line of an error. Debug (F5) stops at breakpoints inside the script and the procs `$ns at` calls, with the simulation time. ns can also run inside WSL on Windows
- Topology (Debug › Topology): the nodes, links, LANs and agents of the script, drawn as you type without running ns
- Sweep (Debug › Sweep): runs the script once for each value of a variable (`set queue 20` → 5..40/5) and compares what the runs printed and what their traces tell in a table and a chart
- Templates that run as they are: a TCP/UDP dumbbell, DropTail against RED, and an AODV wireless network. **Debug › Install ns-2** shows how to install ns on Windows (WSL) and Linux, and checks each step
- The animations and traces open in [NAM Viewer](https://github.com/hanulso78/nam-viewer)

**Other**

- Open, edit and save files on SFTP and FTP servers
- Terminal pane, Tcl console, and the manuals of Tcl/Tk, Tcllib, Tklib, BWidget, BLT, TkTreeCtrl and more, with F1 on the word at the caret
- Sessions that keep your open files, breakpoints, watches, run profiles and build settings
- Nine color themes and an Options window for every setting

## Screenshots

**Form designer.** Drop widgets from the palette on the left onto the form, then set their properties and events on the right. The form is saved as `login.ui`, and its event procs go into `login.tcl` beside it.

![The form designer with a sign-in form: the widget palette, the form and the property pane](screenshots/designer.png)

**Regular expression tester (Edit › Regex).** Put the caret on a `regexp` or `regsub` command and open the tester. It takes the pattern and switches from the command and marks each match and group in the sample text. The command you end up with goes back into the editor.

![The regular expression tester with four matches and five groups in a log](screenshots/regex.png)

**Build Executable.** Choose the program type, the Tcl version of the runtime, the main script and the output file. The Files, Version and Steps tabs cover the files the program needs, its version information and the commands to run before and after building.

![The Build Executable dialog](screenshots/builder.png)

## ns-2 scripts

**Topology and Run.** The ns-2 Topology pane draws the nodes, the links with their bandwidth and delay, the agents and applications, and which agent is connected to which, without running ns. Point at an item to see what it is; click it to go to its line. Run sends the script to ns (here, ns inside WSL), and the Output pane shows what it printed and the trace files it wrote.

![A dumbbell script with its topology and the output of ns](screenshots/ns2-topology.png)

**Parameter sweep.** Pick a variable the script sets and type its values. Each run uses a copy of the script in a folder of its own. Here, the bottleneck queue goes from 5 to 40 packets: the throughput rises and the drops fall. Click the title of a column to put it in the chart; a measure of another size goes on the axis at the right.

![A sweep of the queue size: a table of the runs and a chart of throughput and drops](screenshots/ns2-sweep.png)

ns-2 does not come with MyTcl. On Windows it runs inside WSL (Debian has the package `ns2`). On Linux, Debian and Ubuntu have the package; on other distributions, `tools/ns2-build.sh` builds ns 2.35 from its sources without root. **Debug › Install ns-2** walks through these steps.

## Requirements

- Windows 10 or 11, 64-bit
- Linux x86_64 with glibc 2.28 or later (tested on AlmaLinux 8). It needs X11 or XWayland with the usual desktop libraries (libX11, libXft, fontconfig, freetype), and curl for remote files

MyTcl brings its own Tcl/Tk 9 and the tclkits for building. To debug with another Tcl, choose its `tclsh` or `wish` in **Debug › Settings**.

## Install

**Windows:** download `mytcl-<version>-windows-x64.zip`, unzip it to any folder you can write to, and run `mytcl.exe`. No installation is needed.

**Linux:** download `mytcl-<version>-linux-x86_64.tar.gz`, then:

```
tar xzf mytcl-<version>-linux-x86_64.tar.gz
mytcl-<version>/mytcl
```

Settings are kept in `%APPDATA%\MyTcl` on Windows and in `~/.mytcl` on Linux.

## Trial and license

MyTcl runs as a 30-day trial with everything enabled from the first start. After the trial, the editor, the files, help, the console and Run keep working. The debugger, the form designer, the builder, remote files and the regex tester need a license key, which you enter in **Help › License**. The status bar shows the days left.

A license is perpetual and includes one year of updates: the versions released within a year of the purchase keep working forever. A version released after that year needs a renewal of the license for the features above; the editor keeps working without it.

**Getting a license.** Buy a Personal license ($99, for one person) or a Company license ($990, for every developer of one organization) on the [pricing page](https://hanulso78.github.io/mytcl-release/#pricing). Orders are handled by Paddle.com, our reseller, which sends you a receipt; the license key is emailed to you. Until the checkout opens, you can get a personal license by sponsoring the project on [GitHub Sponsors](https://github.com/sponsors/hanulso78) with a one-time amount of $99, then emailing your GitHub user name and the name to put on the license to inhak.min@gmail.com.

## Update

**Help › Check for Updates** looks for a newer release in this repository. MyTcl also checks once a day when it starts; you can turn this off in **Options › General**. To update, download the new archive and unpack it over the old folder. Your settings are kept.

## Uninstall

Close MyTcl and delete its folder. To remove its settings as well, delete `%APPDATA%\MyTcl` on Windows or `~/.mytcl` on Linux.

## Privacy

MyTcl does not collect or send usage data. It connects to the internet only to check for updates (the GitHub API of this repository) and to the SFTP and FTP servers you connect to yourself. For remote debugging it listens on the port you choose, only while you use it. `tools/ns2-build.sh` downloads ns-allinone-2.35 from SourceForge when you run it. The license key is checked on your computer.

## License

MyTcl is licensed under `EULA.txt` in the release. MyTcl includes software made by others under their own licenses: Tcl/Tk, [incr Tcl], Thread, SQLite, Scintilla and Lexilla, litehtml, Tcllib and Tklib, BWidget, BLT, Tablelist, TkTreeCtrl, Tktable, uchardet, curl, libssh2, OpenSSL (libcrypto), zlib, GNU make and others. `THIRD-PARTY-NOTICES.txt` lists them all with their license texts. The tkribbon packages that MyTcl's window is built with are linked into the executable and have their own license.

## Contact

Questions, problems and ideas: https://groups.google.com/g/mytcl (also **Help › Support Forum** in the program)
