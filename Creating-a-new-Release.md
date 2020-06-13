This page showcases the steps one needs to follow to create a new release for CaPTk. It is done in the form of a final PR before each release (since the master is protected).

## NITRC

Project Page is https://www.nitrc.org/projects/captk/

0. Ensure you have admin or maintainer level access before proceeding.
1. Follow the prompts under "Downloads > Admin" to Create the new release.
2. Add all relevant information (release notes, changelog, so on).
3. Add URLs as download options, i.e., For **Windows x64**, the FTP link will be "ftp://www.nitrc.org/home/groups/captk/downloads/CaPTk_X.Y.Z_Installer.exe"
4. Ensure there are 3 files present in the release, 1 each for Windows, Linux and macOS.
5. Once the release is created, you have the option to keep it hidden (this can be done for testing the downloads)
6. Copy the NITRC-generated links for all 3 platforms. For example, for **Windows x64** on the **1.7.5** release, it is "https://www.nitrc.org/frs/downloadlink.php/11643". This is needed to be put into GitHub's Readme.

## GitHub

1. Ensure all Pull Requests have been merged
2. Change the version to what you need in main CMake file [[ref](https://github.com/CBICA/CaPTk/blob/master/CMakeLists.txt#L14)]
3. Generate the Documentation pages corresponding to the new version [[ref](https://github.com/CBICA/CaPTk/wiki/Updating-Documentation)
4. Update the version number and download links in the main [Readme file](https://github.com/CBICA/CaPTk/blob/master/Readme.md) copied from step 6 earlier.
5. Commit and push these changes to the fork you want to instantiate the final PR from.
6. Create the PR and wait for Azure to finish building it.
7. Create the tag on GitHub:
```powershell
git tag -a X.Y.Z -m "put description of the version here"
git push origin --tags
```
7. The ```CopyFilesOverSSH@0``` tasks in the [Azure Pipeline Config File](https://github.com/CBICA/CaPTk/blob/master/azure-pipelines.yml) should copy the created installer to the NITRC FTP site using the credentials defined on Azure DevOps.
8. Create the CentOS7 installer manually (until https://github.com/CBICA/CaPTk/pull/1083 is merged) and publish that on NITRC.
9. Add a new "GitHub release" on https://github.com/CBICA/CaPTk/releases associating it with the tag created in #7