Updating README: 
* `devtools::build_readme()` 
* `pkgdown::build_site()` 
* This may require that images created in root folder be copied to `docs/`

Updating function documents:
* `devtools::document()` 
* `pkgdown::build_site()` 

On Linux, run check on tarball and not directory (tarball can be created in RStudio)
* `R CMD check tukeyedar_0.1.0.tar.gz`

View PDF document from manual pages (this creates a temporary file):
* `R CMD Rd2pdf tukeyedar` (run at folder level above tukeyedar folder)


