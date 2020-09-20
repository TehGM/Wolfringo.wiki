## Installing using Package Manager
Default means to install Wolfringo is through NuGet package.

1. Install package in your project
    ```cli
    Install-Package Wolfringo
    ```
2. *(.NET Core Host/ASP.NET Core only)* Install Wolfringo.Hosting package
    ```cli
    Install-Package Wolfringo.Hosting
    ```

### Older versions
If you need to install older version ([0.1.0](https://github.com/TehGM/Wolfringo/releases/tag/0.1.0) - [0.3.4](https://github.com/TehGM/Wolfringo/releases/tag/0.3.4)) of Wolfringo, you need to use GitHub Packages. 

> Note: versions 0.1.X and 0.2.X are unstable and therefore deprecated. Use at own risk.  
> The first version that can be considered safe for use is [0.3.1](https://github.com/TehGM/Wolfringo/releases/tag/0.3.1).

1. Create a GitHub personal access token (PAT): https://github.com/settings/tokens/new. Make sure you check `read:packages` scope.
2. Run following commands to authenticate with GitHub Packages, replacing `<GithubUsername>` and `<GithubToken>` with your github username and generated PAT, respectively:
    ```cli
    dotnet nuget add source https://nuget.pkg.github.com/TehGM/index.json -n "TehGM's GitHub" -u <GithubUsername> -p <GithubToken>
    ```
3. Install package in your project
    ```cli
    Install-Package Wolfringo -Source "TehGM's GitHub"
    ```
4. *(.NET Core Host/ASP.NET Core only)* Install Wolfringo.Hosting package
    ```cli
    Install-Package Wolfringo.Hosting -Source "TehGM's GitHub"
    ```

See [GitHub Packages](https://help.github.com/en/packages/using-github-packages-with-your-projects-ecosystem/configuring-dotnet-cli-for-use-with-github-packages#installing-a-package) for more information about installing GitHub packages.