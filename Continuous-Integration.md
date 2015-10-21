We use [AppVeyor](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) for continuous integration.  Whenever a commit is made to the [Github repo](https://github.com/richardschneider/net-ipfs-core) the CI is kicked off.  Each build produces an [artifact](https://ci.appveyor.com/project/richardschneider/net-ipfs-core/build/artifacts) the `Ipfs.Core` package containing:

- Ipfs.Core.dll - the assembly
- Ipfs.Core.pdb - debugging info
- Ipfs.Core.xml - programmer level documentation on the assembly

The status of the [latest build](https://ci.appveyor.com/project/richardschneider/net-ipfs-core) is found on the [project readme](https://github.com/richardschneider/net-ipfs-core).  Clicking on the link will bring up the AppVeyor project lastest build details. 

## Quality Assurance

The [unit tests](https://github.com/richardschneider/net-ipfs-core/tree/master/test) and run against the release build to confirm that the shipped package is working (or not). Test details are at https://ci.appveyor.com/project/richardschneider/net-ipfs-core/build/tests.

[OpenCover](https://github.com/OpenCover/opencover/wiki) is used to determine what lines have been executed and [Coveralls](https://github.com/coveralls-net/coveralls.net) is used to produce the [coverage report](https://coveralls.io/github/richardschneider/net-ipfs-core).
 
## NuGet feeds

A [NuGet](https://www.nuget.org) feed for all `IPFS.Core` builds is at `https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff`.  These builds are beta and are considered [prerelease](https://docs.nuget.org/create/versioninghttps://docs.nuget.org/create/versioning) by NuGet.

    nuget list -source https://ci.appveyor.com/nuget/net-ipfs-core-wursx0qon9ff 
               -prerelease -allversions

All the .Net IPFS packages can be found `https://ci.appveyor.com/nuget/richardschneider-ammjr9s00uvm`.

## Releases

Making a release is a as simple as creating a git tag it the correct format.  

    git tag -a v2.1.0 -m "Release v2.1.0" 
    git push --tags origin

Or better yet use Github's [release page](https://github.com/richardschneider/net-ipfs-core/releases).

For a release, the CI also publishes to the [NuGet Gallery](https://www.nuget.org/packages/Ipfs.Core/) as well as the AppVeyor NuGet feeds.