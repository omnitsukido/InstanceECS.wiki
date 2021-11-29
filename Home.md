### Unity Addressables
https://docs.unity3d.com/Packages/com.unity.addressables@1.17/manual/index.html
***
### Zula Addressables

### Group variants

 **1. Local groups** 
  * groups is part of the build
  * located in StreamingAssets
  * must have _no dependencies_ in other groups
  * config: LocalBuildPath, LocalLoadPath

 **2. Downloadable groups**
  * located on server (RemoteLoadPath)
  * loaded from start (ResourceView layout)
  * can have _dependencies_ in Local groups
  * config: RemoteBuildPath, RemoteLoadPath
  * labels: downloadable

 **3. Remote groups** 
  * located on server (RemoteLoadPath)
  * loaded on demand
  * can have _dependencies_ in other groups
  * config: RemoteBuildPath, RemoteLoadPath
  * bundle mode: pack separately (recommended optional)

> easy way to manage groups is creating groups from folders (asset automatic adds to group when it added to folder)

### Project build options
 * Full Project build
   1. Create NetworkResource asset
   2. Build addressable groups
   3. Upload bundle to CDN
   4. Regular Project build
 * Only project build
   1. Do not required addressables build step
   2. Regular Project build
 * Addressables update
   1. Create NetworkResource asset
   2. Build addressable groups
   3. Upload bundle to CDN
   4. Do not required Regular Project build
> In `AddressableAssetSettings` need to select checkbox option `Build Remote Catalog` and write `Player Version Override`, 
     it's always will created same _catalog.json_ name for future update. On every game start, 
     addressable will download this _catalog.json_ and update asset bundles information.


 

