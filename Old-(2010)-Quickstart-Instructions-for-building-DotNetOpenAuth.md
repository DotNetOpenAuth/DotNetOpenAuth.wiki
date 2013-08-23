##Quickstart – Environment

> This is a copy of a page that was hosted at [http://www.dotnetopenauth.net/developers/quickstart-environment/](http://www.dotnetopenauth.net/developers/quickstart-environment/) in 2010 but appears to have disappeared from the internet. I had to dig this page out of the [Wayback Machine](http://web.archive.org/web/20100922060921/http://www.dotnetopenauth.net/developers/quickstart-environment/) and follow the instructions to get DotNetOpenAuth building

This page is for developers of DotNetOpenAuth itself.  If you are a developer that is consuming DotNetOpenAuth, try here.

This page contains instructions for how to configure your development environment to best work with DotNetOpenAuth so you can author high quality code that conforms to the coding guidelines this library adheres to.

##Prerequisites##

DotNetOpenAuth requires several software packages to build that it does not require at runtime for its users. First make sure you have installed this software.

* Visual Studio 2008 SP1 – Team Suite required for building everything in the v3.3 branch and older, but lesser SKUs can build the core library and samples
* Visual Studio 2010 Ultimate required for building everything in the v3.4 branch and later, but lesser SKUs can build the core library and samples
* Microsoft StyleCop
* Microsoft DevLabs Code Contracts
* Microsoft ASP.NET MVC
* git, or TortoiseGIT and the source code for DotNetOpenAuth
* Microsoft Web Deployment Tool (may be required to build the DotNetOpenAuth.BuildTasks project)
* ILMerge – A utility for merging multiple .NET assemblies into a single .NET assembly ( Download)
* Visual Studio Team System 2008 Database Edition GDR R2 – only required for building the project template for v3.3.  v3.4 and later branches only need Visual Studio 2010 as mentioned above.
* Windows Installer XML (WIX)

In addition to installing the above software, you must configure it with these additional steps. If you’re concerned about affecting other projects you work on, you can export your VS settings before and after these steps and swap them around whenever you work on DotNetOpenAuth. You can also turn off the new StyleCop rules for your other projects using the standard StyleCop UI.

1. Copy lib\NerdBank.StyleCop.Rules.dll from the source code to your %PROGRAMFILES%\Microsoft StyleCop 4.3 directory. This will add some StyleCop rules to every StyleCop run that help your code to adhere to DotNetOpenAuth coding guidelines.
2. Import the src\C# formatting rules.reg file into your registry. This sets the rules for where to place newlines when VS auto-formats your code.
3. In VS, Tools -> Options -> Text Editor -> C# -> Tabs: Keep tabs.

##Building DotNetOpenAuth##

Because of bugs or design limitations of some of the build tools we use, we must always delay sign the build rather than either not signing or fully signing depending on what kind of a build we want. It’s not ideal, but it makes it work. But that does mean a bit more upfront work for you to get it to build on your dev box.

To get the build to work in the IDE without doing any signing changes, you need to register for skip verification on a particular public key so that delay-signing works. Run this command at an elevated Visual Studio command prompt, and restart Visual Studio.

`sn -Vr *,2780ccd10d57b246`

If you want to build the library for use on another computer, when compiling v3.3 of later, you need to generate your own signing key file and build with that. Here is how you can do that:

    # one-time setup`
    sn -k mykeyfile.pfx`
    sn -i mykeyfile.pfx mykeycontainer`
    sn -p mykeyfile.pfx mykeyfile.pub
    sn -q -t mykeyfile.pub   # to print the public key token that you just generated to the console
    sn -Vr *,<YourPublicKeyTokenHere>

    # any time you build at the command line
    msbuild /p:KeyPairContainer=mykeycontainer,PublicKeyFile="<full path to your public key>mykeyfile.pub"`

That’s it. You’re ready to start coding.