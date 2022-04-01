When the source of the module is set to the following: 

```
module "skg" {
  source              = "volterraedge/secure-k8s-gateway/volterra"
```

It will choose the latest release of this repo and the module found here: https://registry.terraform.io/modules/volterraedge/secure-k8s-gateway/volterra/latest

To update this and get the release to a newer commit version go into releases: https://github.com/volterraedge/terraform-volterra-secure-k8s-gateway/releases

Set the branch to `main` and the release version to a version higher then the current version: 

![image](https://user-images.githubusercontent.com/17516896/161325393-94b747ab-7d3c-4f60-9765-c68d5f8f2926.png)

Create this new tag and then publish the release.  `registry.terraform.io` will then pick up this new version automatically. 
