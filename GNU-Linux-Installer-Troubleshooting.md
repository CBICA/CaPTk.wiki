# GNU/Linux Installer Troubleshooting

Here are some of the problems we've come across when using the GNU/Linux installer with CaPTk. If your problem isn't listed here, please [raise an issue](https://github.com/CBICA/CaPTk/issues) in our GitHub issue tracker.

## MD5 Checksums do not Match

If your installer is warning you that the MD5 checksums do not match, this means the content that was originally in the installer and the content you are trying to install are not the same. This could be either because:

  1) The installer did not download properly
  2) Part of the installer is corrupted
  3) Part of the installer was modified

In all of the above cases, the best solution is to delete the installer and download a new copy.