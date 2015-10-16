We use [AppVeyor](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) for continuous integration.  Whenever a commit is made to the [Github repo](https://github.com/richardschneider/net-ipfs-core) the CI is kicked off.  Each build produces two [artifacts](https://ci.appveyor.com/project/richardschneider/net-ipfs-core/build/artifacts) the nuget package and the assembly (DLL).

The status of the [latest build](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) is found on the [project readme](https://github.com/richardschneider/net-ipfs-core).  Clicking on the link will bring up the AppVeyor project lastest build details.

## NuGet

A [NuGet](https://www.nuget.org) feed for all builds is at `https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff`.  These builds are beta and are considered [prerelease](https://docs.nuget.org/create/versioninghttps://docs.nuget.org/create/versioning) by NuGet.

    nuget list -source https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff 
               -prerelease -allversions

When a release is made it also published to NuGet Gallery.
