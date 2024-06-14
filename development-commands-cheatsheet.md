Anytime a change is made to a function, be sure to re-build the package and reload all before updating site pages (You might also want to unload the package in the R session).
* `devtools::build()`
* `devtools::check()`
* `devtools::load_all(".")`

If the package version is to be updated (e.g. ver 0.2.4), make the change in the `DESCRIPTION` file. Note that this can also be done with `usethis::use_version()` (see below)

Updating README.Rmd: 
* `devtools::build_readme()` 
* `pkgdown::build_site()` 
* This may require that images created in root folder be copied to `docs/`

NOTE: for now there is just one image size setting for all readme and reference pages defined in _pkgdown.yml

Updating function documents:
* `devtools::check()` 
* `devtools::document()` 
* `pkgdown::build_reference()` 

Adding vignette
* `pkgdown::build_articles()`

Updating NEWS
* `pkgdown::build_news()`

Updating version (not needed if manually changed in DESCRIPTION)
* `usethis::use_version()`

On Linux, run check on tarball and not directory (tarball can be created in RStudio)
* `R CMD check tukeyedar_0.1.0.tar.gz`

View PDF document from manual pages (this creates a temporary file):
* `R CMD Rd2pdf tukeyedar` (run at folder level above tukeyedar folder)

If doc pages on GitHub don't render properly:
* Check that the doc/ folder was not added to the .gitignore file (happened when running pkgdown commands)
