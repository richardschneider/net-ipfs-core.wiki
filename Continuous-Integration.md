We use [AppVeyor](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) for continuous integration.  Whenever a commit is made to the [Github repo](https://github.com/richardschneider/net-ipfs-core) the CI is kicked off.  Each build produces an [artifact](https://ci.appveyor.com/project/richardschneider/net-ipfs-core/build/artifacts) the `Ipfs.Core` package containing:

- Ipfs.Core.dll - the assembly
- Ipfs.Core.pdb - debugging info
- Ipfs.Core.xml - programmer level documentation on the assembly

The status of the [latest build](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) is found on the [project readme](https://github.com/richardschneider/net-ipfs-core).  Clicking on the link will bring up the AppVeyor project lastest build details.

## NuGet feeds

A [NuGet](https://www.nuget.org) feed for all `IPFS.Core` builds is at `https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff`.  These builds are beta and are considered [prerelease](https://docs.nuget.org/create/versioninghttps://docs.nuget.org/create/versioning) by NuGet.

    nuget list -source https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff 
               -prerelease -allversions

When a CI is also a release it also published to the [NuGet Gallery](https://www.nuget.org/packages/Ipfs.Core/).

