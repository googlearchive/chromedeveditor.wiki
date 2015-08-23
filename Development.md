### Prerequisites

 1. Install Dart SDK. Spark is based on [Dart](https://www.dartlang.org/) - a new object-oriented programming language for writing scalable web apps and reusable libraries. You must install [Dart SDK](http://www.dartlang.org/tools/sdk/) in order to build and run Spark. One easy and highly recommended way to do that is to install the DEV channel of [Dart Editor](https://www.dartlang.org/tools/editor/), which is an excellent open-source IDE for editing, debugging, and running web applications based on Dart/HTML/CSS. *DO NOT* use the big "DOWNLOAD DART" buttons on that page: these are for the STABLE channel, which lags behind the DEV channel in terms of added features and bug fixes, including those in the included Dart SDK and Dartium; use the 32-bit and 64-bit links *under* the buttons.
 2. Set the `DART_SDK` environment variable to point at your Dart SDK installation, and add SDK's bin directory to your PATH environment variable. For example, with bash on Mac or Linux:
<pre>
    export DART_SDK=/path/to/dart-sdk
    PATH=$PATH:$DART_SDK/bin
</pre>
   Don't forget to re-source you environment configuration file or reboot your machine afterwards for the changes to take effect.

##### Windows-specific:

On Windows, we use the [7zip](http://www.7-zip.org/download.html) utility for archiving Spark (see below). That step is optional, but if you want to run it, you should install 7zip and add its installation directory (the default is "C:\Program Files\7-Zip") to your PATH environment variable.

### Debug

Below is the current de-facto debugging process that the core team uses. This process foregoes the complete build and uses the "uncompiled" version of Spark to speed up development. However, this approach relies on Spark's dependency packages not changing during the build process, as packages can do now with the recent introduction of the notion of *transformers* to the pub package manager, with `pub build` step carrying out the transformation. So this way of debugging may become obsolete in some near future if any of the dependency packages or their dependency packages start using this feature.

Anyway, the minimum required set of steps to launch Spark in Dart Editor are:

 1. Add the Spark checkout directory using `File -> Open Existing Folder...` menu.
 2. Right-click on the `ide/pubspec.yaml` and select `Pub Get`, unless you ran `pub get` from the command line already.
 3. **NOTE**: after the initial run of `Pub Get`, you should subsequently use `Pub Upgrade` instead in order to keep your dependency packages up-to-date as new versions become available.
 4. Right-click ide/build.dart and select `Run`. This will copy the dependency packages from the `ide/packages` symlink (created by pub in step 2 or 3) into the `ide/app/packages` directory: this is necessary because of the current misalignment of pub's way of doing things and Chrome app requirements.
 5. Right-click `ide/app/manifest.json` and select `Run As Chrome App`. This will launch Dartium, install Spark as a Chrome app into it, and launch Spark (you will see two windows opening - Dartium and Spark). At this point, you can debug the app (set breakpoints in the Dart code, etc.).
 6. If you are not able to see the application layout correctly, You MUST turn on the "Enable experimental Web Platform features" flag in chrome://flags in your Dartium, unless you've already done so.

**IMPORTANT**: You should debug Spark using Dart SDK's [checked mode](https://www.dartlang.org/dart-tips/dart-tips-ep-2.html), not production mode, in order to catch problems early. To do that, after the first launch, go to `Run -> Manage Launches...`, select the launch configuration corresponding to your Spark (it will initially look something like `__MSG_app_name__ (1)...` initially, but you can change it), and make sure that the `Checked mode` checkbox is selected.

**NOTE**: Dart Editor's Run button/menu/shortcut are context dependent by default: they will launch different things depending on what kind of file you currently have opened. It might be a good idea to check the `Run -> Always Run Last Launch` to make launches more predictable. 

### Build / Deploy

##### Linux and Mac:

Building is done using the `./grind` script. We have two main build targets, `./grind setup` and `./grind deploy`. You should run `./grind setup` whenever you start working on the project or whenever the dependencies are changed by you or somebody else in your updated version of the code (particularly whenever the pubspec.yaml changes).

For the `deploy` target:

 * A full copy of the app is made to `build/deploy`
 * A polymer deploy step is run on that copy, with the output going into `build/deploy-out`
 * `dart2js` is run on the results.
 * A fully polymerized, JavaScript compiled version of the app is available in `build/deploy-out/web`

Similarly for the `deploy-test` target:

 * App copied into `build/deploy-test`
 * Polymer deployed, and dart2js compiled, into `build/deploy-test-out`
 * That version of the app has our tests compiled in, and can test itself.

##### Windows:
 * Use the `.\grind.cmd` batch file instead of the `grind` script. The build targets become, respectively, `./grind.cmd deploy` and `.grind.cmd deploy-test`.

### Archive (optional)

##### Linux and Mac:

The `./grind archive` command will run the `deploy` step, and archive the results into `dist/spark.zip`.

##### Windows:

The `.\grind.cmd archive` command will run the `deploy` step, and archive the results into `dist/spark.zip`.
