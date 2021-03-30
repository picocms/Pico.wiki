Statistics
==========

* **Git Clones & Traffic Statistics:** https://github.com/picocms/Pico/graphs/traffic  
  Unfortunately access is limited to collaborators. Downloads of source code archives aren't counted by GitHub at the moment (see [isaacs/github#593](https://github.com/isaacs/github/issues/593)). Release asset downloads are counted separately (see below).

* **Release Asset Downloads:** https://somsubhra.github.io/github-release-stats/?username=picocms&repository=Pico

* **Packagist Install Statistics:**

  * `picocms/pico`: https://packagist.org/packages/picocms/pico/stats  
    Installations using Packagist are partly covered by the Git Clone Statistics. This depends on whether Composer downloads source code archives (Composer prefers and defaults to this option) or clones the Git repository. If Composer clones the repository, the installation is shown in both the Packagist Install Statistics and Git Clone Statistics (see above).

  * `picocms/pico-composer`: https://packagist.org/packages/picocms/pico-composer/stats  
    All installations of `picocms/pico-composer` are also counted as installations of `picocms/pico`. If `picocms/pico` shows more installations than `picocms/pico-composer`, it is due to people creating their own `composer.json` or adding Pico to an existing project instead of using `picocms/pico-composer`.

* **Pico CMS for Nextcloud Install Statistics:**

  * **Git Clones & Traffic Statistics:** https://github.com/nextcloud/cms_pico/graphs/traffic

  * **Release Asset Downloads:** https://somsubhra.github.io/github-release-stats/?username=nextcloud&repository=cms_pico