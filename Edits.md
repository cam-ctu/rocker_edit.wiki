Details of Edits
================
2026-11-09 09:25:34 UTC

# Introduction

This document gives more details of the changes from the original
Rocker.

See the action `repo_update.yml` for an explicit listing of what is
copied and maybe gets modified. If any of the original files get changed
in the original rocker-version2 repo, then you can use these details
here to see if you may need to manually implement changes on the edited
versions.

Apart from github action files, we keep a copy of the original in the
same folder as the revised one, using "-master" or "\_edit" to indicate.
For actions files, this would still run the originals, which we don't
want, hence we use a separate folder to keep the originals
(`.github/workflow_orignals`), and then copy across back into
(`.github/workflow`)

The table gives some comments on why the edits had to happen.

<div class="kable-table">

| original | edited | comments |
|:---|:---|:---|
| scripts/install_R_source.sh | scripts/install_R_source_edit.sh | adding in test files to allow UAT downstream |
| scripts/install_texlive.sh | scripts/install_texlive_edit.sh | adding extra text packages to make the UAT work |
| scripts/install_verse.sh | scripts/install_verse_edit.sh | removing one line 73 as it causes errors for R4.6.2 |
| build/reports/versions-master.Rmd | build/reports/versions.Rmd | adding text on cctu package versions |
| build/scripts/generate-args-master.R | build/scripts/generate-args.R | adding cctu |
| build/scripts/generate-bakefiles-master.R | build/scripts/generate-bakefiles.R | changing the user account for docker and gh image hub |
| build/scripts/generate-dockerfiles-master.R | build/scripts/generate-dockerfiles.R | adding cctu |
| build/scripts/generate-matrix-master.R | build/scripts/generate-matrix.R | creating last two versions of R, as we use the last-but-one as default |
| build/scripts/generate-variables-master.R | build/scripts/generate-variables.R | adding cctu |
| build/templates/bakefiles/main.docker-bake-master.json | build/templates/bakefiles/main.docker-bake.json | restricting to cctu and changing user account |
| .github/workflows_original/devel.yml |  | dropped but may consider rejunvenating to build cctu on cutting edge versions of everything else |
| .github/workflows_original/experimental.yml |  | dropped no need for these images |
| .github/workflows_original/extra.yml |  | dropped no need for these images |
| .github/workflows_original/reports.yml | .github/workflows/reports.yml | removing report items about expiremental images |
| .github/workflows_original/test-experimental.yml |  | dropped no need for these images |
| .github/workflows_original/core.yml | .github/workflows/core.yml | restricting to cctu |
|  | .github/workflows/latest_two.yml | historic action only run manually- use core.yml instead |
|  | .github/workflows/core_old.yml | historic action only run manually. |
| Makefile-master | Makefile | adding lines to create this file |
| build/reports/\_Sidebar-master.md | build/reports/\_Sidebar.md | giving an extra reference to this file |

</div>

# Comparison

We show the detailed line by line comparison below

``` diff
diff --git a/scripts/install_R_source.sh b/scripts/install_R_source_edit.sh
index 4e5a828..8535377 100755
--- a/scripts/install_R_source.sh
+++ b/scripts/install_R_source_edit.sh
@@ -138,7 +138,9 @@ R_PAPERSIZE=letter \
 
 make
 make install
+make install-tests
 make clean
+chmod a+w /usr/local/lib/R/tests/
 
 ## Add a library directory (for user-installed packages)
 mkdir -p "${R_HOME}/site-library"
```

``` diff
diff --git a/scripts/install_texlive.sh b/scripts/install_texlive_edit.sh
index c76b4ac..3a4569a 100755
--- a/scripts/install_texlive.sh
+++ b/scripts/install_texlive_edit.sh
@@ -62,6 +62,11 @@ tlmgr install \
     bigintcalc \
     bitset \
     bookmark \
+    collection-latex \
+    collection-fontsrecommended \
+    collection-latexrecommended \
+    collection-fontsextra \
+    collection-latexextra \
     context \
     ec \
     epstopdf-pkg \
```

``` diff
diff --git a/scripts/install_verse.sh b/scripts/install_verse_edit.sh
index 990d18f..2ff750c 100755
--- a/scripts/install_verse.sh
+++ b/scripts/install_verse_edit.sh
@@ -70,6 +70,7 @@ apt_install \
     rasqal-utils \
     raptor2-utils
 
+#apt-get remove -y systemd
 apt-get -y autoremove
 
 ## Add LaTeX, rticles and bookdown support
```

``` diff
diff --git a/build/reports/versions-master.Rmd b/build/reports/versions.Rmd
index 1fe5feb..8b89d3f 100644
--- a/build/reports/versions-master.Rmd
+++ b/build/reports/versions.Rmd
@@ -1,5 +1,5 @@
 ---
-title: R, CRAN, RStudio Server versions correspondance
+title: R, CRAN, RStudio Server, cctu package versions correspondance
 output:
   github_document:
     toc: false
@@ -14,10 +14,14 @@ knitr::opts_chunk$set(echo = FALSE, message = FALSE, warning = FALSE)
 knitr::opts_knit$set(root.dir = rprojroot::find_root_file(criterion = rprojroot::is_git_root))
```

-In order to get coherent versioned Rocker containers, versions of R, R
packages, RStudio Server, and TeX packages are match on a time scale by
default. +In order to get coherent versioned Rocker containers, versions
of R, R packages, RStudio Server, cctu, and TeX packages are match on a
time scale by default.

For information about old images with 3.X.X tags, please check [the
`rocker-org/rocker-versioned`
repository](https://github.com/rocker-org/rocker-versioned/blob/master/VERSIONS.md).

+For cctu image pre 4.4.1 please see the [archived old
repo](https://github.com/shug0131/rocker-versioned2) + +The images are
stored in [docker](https://registry.hub.docker.com/r/shug0131/cctu) and
[github](https://github.com/cam-ctu/rocker_edit/pkgs/container/cctu) +
\## Rules

- For the base image, select the latest Ubuntu LTS version that is more
  than 90 days old at the release date of that R version. @@ -44,7 +48,8
  @@ readr::read_tsv( `R release date` = r_release_date,
  `Ubuntu version` = ubuntu_version, `CRAN date` = r_freeze_date,
- `RStudio version` = rstudio_version
- `RStudio version` = rstudio_version,
- `cctu package version`= cctu_version )

<!-- -->

``` diff
diff --git a/build/scripts/generate-args-master.R b/build/scripts/generate-args.R
index 2e7fccf..e039577 100644
--- a/build/scripts/generate-args-master.R
+++ b/build/scripts/generate-args.R
@@ -169,6 +169,7 @@ rocker_versioned_args <- function(
     r_versions_file = "build/variables/r-versions.tsv",
     ubuntu_lts_versions_file = "build/variables/ubuntu-lts-versions.tsv",
     rstudio_versions_file = "build/variables/rstudio-versions.tsv",
+     cctu_versions_file="build/variables/cctu-versions.tsv",
     n_r_versions = 6,
     check_rstudio = is_rstudio_deb_available,
     cran_url = latest_p3m_cran_url_linux) {
@@ -198,7 +199,16 @@ rocker_versioned_args <- function(
       )
     ) |>
     dplyr::filter(r_release_date >= ubuntu_release_date + 90) |>
-    dplyr::slice_max(ubuntu_release_date, with_ties = FALSE, by = r_version)
+    dplyr::slice_max(ubuntu_release_date, with_ties = FALSE, by = r_version) |> 
+    tidyr::expand_grid(
+      readr::read_tsv(
+        cctu_versions_file,
+        show_col_types = FALSE,
+        col_types = list(cctu_version = readr::col_character())
+      )
+    ) |>
+    dplyr::filter(r_freeze_date > cctu_commit_date | is.na(r_freeze_date)) |>
+    dplyr::slice_max(cctu_commit_date, with_ties = FALSE, by = r_version) 
 
   df_all <- df_base |>
     tidyr::expand_grid(
@@ -264,7 +274,8 @@ rocker_versioned_args <- function(
       rstudio_version,
       ctan,
       r_major_latest,
-      r_minor_latest
+      r_minor_latest,
+      cctu_version
     )
 }
 
```

``` diff
diff --git a/build/scripts/generate-bakefiles-master.R b/build/scripts/generate-bakefiles.R
index 3739001..6f83ac5 100644
--- a/build/scripts/generate-bakefiles-master.R
+++ b/build/scripts/generate-bakefiles.R
@@ -50,7 +50,7 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$`r-ver`$labels,
     default_labels
   )
-  bake_json_content$target$`r-ver`$tags <- c("docker.io/rocker/r-ver", "ghcr.io/rocker-org/r-ver") |>
+  bake_json_content$target$`r-ver`$tags <- c("docker.io/shug0131/r-ver", "ghcr.io/cam-ctu/r-ver") |>
     generate_versioned_tags()
 
   ## rstudio
@@ -58,7 +58,7 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$rstudio$labels,
     default_labels
   )
-  bake_json_content$target$rstudio$tags <- c("docker.io/rocker/rstudio", "ghcr.io/rocker-org/rstudio") |>
+  bake_json_content$target$rstudio$tags <- c("docker.io/shug0131/rstudio", "ghcr.io/cam-ctu/rstudio") |>
     generate_versioned_tags(rstudio = TRUE)
 
   ## tidyverse
@@ -66,7 +66,7 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$tidyverse$labels,
     default_labels
   )
-  bake_json_content$target$tidyverse$tags <- c("docker.io/rocker/tidyverse", "ghcr.io/rocker-org/tidyverse") |>
+  bake_json_content$target$tidyverse$tags <- c("docker.io/shug0131/tidyverse", "ghcr.io/cam-ctu/tidyverse") |>
     generate_versioned_tags(rstudio = TRUE)
 
   ## verse
@@ -74,15 +74,24 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$verse$labels,
     default_labels
   )
-  bake_json_content$target$verse$tags <- c("docker.io/rocker/verse", "ghcr.io/rocker-org/verse") |>
+  bake_json_content$target$verse$tags <- c("docker.io/shug0131/verse", "ghcr.io/cam-ctu/verse") |>
     generate_versioned_tags(rstudio = TRUE)
 
+  ## cctu
+
+  bake_json_content$target$cctu$labels <- c(
+    bake_json_content$target$cctu$labels,
+    default_labels
+  )
+  bake_json_content$target$cctu$tags <- c("docker.io/shug0131/cctu", "ghcr.io/cam-ctu/cctu") |>
+    generate_versioned_tags()
+
   ## geospatial
   bake_json_content$target$geospatial$labels <- c(
     bake_json_content$target$geospatial$labels,
     default_labels
   )
-  bake_json_content$target$geospatial$tags <- c("docker.io/rocker/geospatial", "ghcr.io/rocker-org/geospatial") |>
+  bake_json_content$target$geospatial$tags <- c("docker.io/shug0131/geospatial", "ghcr.io/cam-ctu/geospatial") |>
     generate_versioned_tags(rstudio = TRUE)
 
   ## shiny
@@ -90,7 +99,7 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$shiny$labels,
     default_labels
   )
-  bake_json_content$target$shiny$tags <- c("docker.io/rocker/shiny", "ghcr.io/rocker-org/shiny") |>
+  bake_json_content$target$shiny$tags <- c("docker.io/shug0131/shiny", "ghcr.io/cam-ctu/shiny") |>
     generate_versioned_tags()
 
   ## shiny-verse
@@ -98,7 +107,7 @@ write_main_bakefile <- function(..., bakefile_template, path_template) {
     bake_json_content$target$`shiny-verse`$labels,
     default_labels
   )
-  bake_json_content$target$`shiny-verse`$tags <- c("docker.io/rocker/shiny-verse", "ghcr.io/rocker-org/shiny-verse") |>
+  bake_json_content$target$`shiny-verse`$tags <- c("docker.io/shug0131/shiny-verse", "ghcr.io/cam-ctu/shiny-verse") |>
     generate_versioned_tags()
 
   # Update cache-from
```

``` diff
diff --git a/build/scripts/generate-dockerfiles-master.R b/build/scripts/generate-dockerfiles.R
index 90d5922..21b3874 100644
--- a/build/scripts/generate-dockerfiles-master.R
+++ b/build/scripts/generate-dockerfiles.R
@@ -62,7 +62,8 @@ tibble::tibble(
     "verse",
     "geospatial",
     "shiny",
-    "shiny-verse"
+    "shiny-verse",
+    "cctu"
   )
 ) |>
   dplyr::mutate(
```

``` diff
diff --git a/build/scripts/generate-matrix-master.R b/build/scripts/generate-matrix.R
index 8a7ea02..0d7ec8c 100644
--- a/build/scripts/generate-matrix-master.R
+++ b/build/scripts/generate-matrix.R
@@ -35,3 +35,7 @@ supported_versions |>
 supported_versions |>
   utils::tail(1) |>
   write_matrix("build/matrix/latest.json")
+
+supported_versions |>
+  utils::tail(2) |>
+  write_matrix("build/matrix/latest-two.json")
```

``` diff
diff --git a/build/scripts/generate-variables-master.R b/build/scripts/generate-variables.R
index 06d38c5..6a73b18 100644
--- a/build/scripts/generate-variables-master.R
+++ b/build/scripts/generate-variables.R
@@ -123,6 +123,28 @@ latest_version_of_git_repo <- function(remote_repo) {
 }
 
 
+cctu_versions <-function(..., .n = 10){
+  gert::git_remote_ls(remote = "https://github.com/cam-ctu/cctu.git")|>
+    dplyr::filter(stringr::str_detect(ref, "^refs/tags/[vV]?")) |>
+    dplyr::mutate(
+      cctu_version = stringr::str_extract(ref, r"([vV]?\d+\.\d+\.\d+.{0,1}\d*.*)"),
+      commit_url = glue::glue("https://api.github.com/repos/cam-ctu/cctu/commits/{oid}"),
+      .keep = "none"
+    ) |>
+    dplyr::slice_head(n = .n) |>
+    dplyr::rowwise()|>
+    dplyr::mutate(cctu_commit_date = get_github_commit_date(commit_url)) |>
+    dplyr::ungroup() |>
+    tidyr::drop_na() |>
+    dplyr::select(
+      cctu_version,
+      cctu_commit_date
+    ) |>
+    dplyr::arrange(cctu_commit_date)
+}
+
+
+
 r_versions_with_freeze_dates() |>
   readr::write_tsv("build/variables/r-versions.tsv", na = "")
 
@@ -152,3 +174,8 @@ tibble::tibble(
   geos_version = latest_version_of_git_repo("https://github.com/libgeos/geos.git")
 ) |>
   readr::write_tsv("build/variables/geos-versions.tsv", na = "")
+
+
+cctu_versions() |>
+  readr::write_tsv("build/variables/cctu-versions.tsv", na = "")
+
```

``` diff
diff --git a/build/templates/bakefiles/main.docker-bake-master.json b/build/templates/bakefiles/main.docker-bake.json
index c023ce1..7497077 100644
--- a/build/templates/bakefiles/main.docker-bake-master.json
+++ b/build/templates/bakefiles/main.docker-bake.json
@@ -4,13 +4,7 @@
       "default": [
         {
           "targets": [
-            "r-ver",
-            "rstudio",
-            "tidyverse",
-            "shiny",
-            "shiny-verse",
-            "verse",
-            "geospatial"
+            "cctu"
           ]
         }
       ]
@@ -20,7 +14,7 @@
     "r-ver": {
       "dockerfile": "dockerfiles/r-ver_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/r-ver",
+        "org.opencontainers.image.title": "shug0131/r-ver",
         "org.opencontainers.image.description": "Reproducible builds to fixed version of R",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
@@ -31,7 +25,7 @@
     "rstudio": {
       "dockerfile": "dockerfiles/rstudio_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/rstudio",
+        "org.opencontainers.image.title": "shug0131/rstudio",
         "org.opencontainers.image.description": "RStudio Server with fixed version of R",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
@@ -42,18 +36,18 @@
     "tidyverse": {
       "dockerfile": "dockerfiles/tidyverse_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/tidyverse",
+        "org.opencontainers.image.title": "shug0131/tidyverse",
         "org.opencontainers.image.description": "Version-stable build of R, RStudio Server, and R packages.",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
       },
-      "platforms": ["linux/amd64", "linux/arm64"],
+      "platforms": ["linux/amd64"],
       "cache-to": ["type=inline"]
     },
     "verse": {
       "dockerfile": "dockerfiles/verse_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/verse",
+        "org.opencontainers.image.title": "shug0131/verse",
         "org.opencontainers.image.description": "Adds tex & related publishing packages to version-locked tidyverse image.",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
@@ -61,21 +55,32 @@
       "platforms": ["linux/amd64"],
       "cache-to": ["type=inline"]
     },
+    "cctu": {
+      "dockerfile": "dockerfiles/cctu_{{r_version}}.Dockerfile",
+      "labels": {
+        "org.opencontainers.image.title": "shug0131/cctu",
+        "org.opencontainers.image.description": "Adds CCTU packages to version-locked verse image.",
+        "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
+        "org.opencontainers.image.version": "R-{{r_version}}"
+      },
+      "platforms": ["linux/amd64"],
+      "cache-to": ["type=inline"]
+    },
     "geospatial": {
       "dockerfile": "dockerfiles/geospatial_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/geospatial",
+        "org.opencontainers.image.title": "shug0131/geospatial",
         "org.opencontainers.image.description": "Docker-based Geospatial toolkit for R, built on versioned Rocker image.",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
       },
-      "platforms": ["linux/amd64", "linux/arm64"],
+      "platforms": ["linux/amd64"],
       "cache-to": ["type=inline"]
     },
     "shiny": {
       "dockerfile": "dockerfiles/shiny_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/shiny",
+        "org.opencontainers.image.title": "shug0131/shiny",
         "org.opencontainers.image.description": "Shiny Server on versioned Rocker image.",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
@@ -86,7 +91,7 @@
     "shiny-verse": {
       "dockerfile": "dockerfiles/shiny-verse_{{r_version}}.Dockerfile",
       "labels": {
-        "org.opencontainers.image.title": "rocker/shiny-verse",
+        "org.opencontainers.image.title": "shug0131/shiny-verse",
         "org.opencontainers.image.description": "Rocker Shiny image + Tidyverse R packages. Uses version-stable image.",
         "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubuntu_series}}",
         "org.opencontainers.image.version": "R-{{r_version}}"
```

``` diff
diff --git a/.github/workflows_original/reports.yml b/.github/workflows/reports.yml
index a113f2e..f5f08dc 100644
--- a/.github/workflows_original/reports.yml
+++ b/.github/workflows/reports.yml
@@ -14,7 +14,6 @@ on:
   workflow_run:
     workflows:
       - "Build & Push Core images"
-      - "Build & Push experimental images"
     branches:
       - "master"
     types:
@@ -64,33 +63,11 @@ jobs:
           name: tmp-${{ matrix.r_version }}-${{ matrix.group }}
           path: tmp
 
-  inspect-experimental:
-    runs-on: ubuntu-latest
-    steps:
-      - uses: actions/checkout@v7
-      - name: Clean up
-        run: |
-          docker image prune --all --force
-      - name: Pull images
-        run: |
-          BAKE_JSON="bakefiles/experimental.docker-bake.json" \
-          BAKE_GROUP="default" \
-          make pull-image-group
-      - name: Inspect built image
-        run: |
-          IMAGELIST_NAME="experimental.tsv" \
-          make inspect-image-all
-      - name: Upload artifacts
-        uses: actions/upload-artifact@v7
-        with:
-          name: tmp-experimental
-          path: tmp
 
   publish_reports:
     if: always()
     needs:
       - inspect-main
-      - inspect-experimental
     runs-on: ubuntu-latest
     container:
       image: rocker/tidyverse:latest
```

``` diff
diff --git a/.github/workflows_original/core.yml b/.github/workflows/core.yml
index e0983c6..9fa5535 100644
--- a/.github/workflows_original/core.yml
+++ b/.github/workflows/core.yml
@@ -48,7 +48,7 @@ jobs:
       - name: Select version matrix
         id: matrix
         run: |
-          JSON=build/matrix/latest.json
+          JSON=build/matrix/latest-two.json
           if [[ "${{ github.event_name }}" == "workflow_run" ]]; then
             JSON=build/matrix/all.json
           fi
@@ -74,34 +74,12 @@ jobs:
           RSTUDIO=$(jq -cn --argjson normal "${RSTUDIO}" --argjson recovered "${RECOVERED}" '$normal + $recovered | unique')
           echo "rstudio-versions=${RSTUDIO}" >>"${GITHUB_OUTPUT}"
           echo "smoke-versions=$(jq -cn --argjson normal "${VERSIONS}" --argjson rstudio "${RSTUDIO}" '$normal + $rstudio | unique')" >>"${GITHUB_OUTPUT}"
-
-  r-ver:
-    if: needs.prepare.outputs.versions != '[]'
-    needs: prepare
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: r-ver
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  rstudio:
+      
+  cctu:
     needs:
       - prepare
-      - r-ver
     if: >-
-      !cancelled() && needs.prepare.result == 'success' &&
-      (needs.r-ver.result == 'success' || needs.r-ver.result == 'skipped') &&
-      needs.prepare.outputs.rstudio-versions != '[]'
+      !cancelled() && needs.prepare.outputs.rstudio-versions != '[]'
     strategy:
       fail-fast: false
       matrix:
@@ -112,171 +90,27 @@ jobs:
     uses: ./.github/workflows/core-target.yml
     with:
       version: ${{ matrix.version }}
-      target: rstudio
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  tidyverse:
-    needs:
-      - prepare
-      - rstudio
-    if: >-
-      !cancelled() && needs.rstudio.result == 'success' &&
-      needs.prepare.outputs.rstudio-versions != '[]'
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: tidyverse
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  shiny:
-    needs:
-      - prepare
-      - r-ver
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: shiny
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  shiny-verse:
-    needs:
-      - prepare
-      - shiny
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: shiny-verse
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  verse:
-    needs:
-      - prepare
-      - tidyverse
-    if: >-
-      !cancelled() && needs.tidyverse.result == 'success' &&
-      needs.prepare.outputs.rstudio-versions != '[]'
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: verse
-      revision: ${{ needs.prepare.outputs.revision }}
-    secrets:
-      DOCKER_USER: ${{ secrets.DOCKER_USER }}
-      DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
-
-  geospatial:
-    needs:
-      - prepare
-      - verse
-    if: >-
-      !cancelled() && needs.verse.result == 'success' &&
-      needs.prepare.outputs.rstudio-versions != '[]'
-    strategy:
-      fail-fast: false
-      matrix:
-        version: ${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}
-    permissions:
-      contents: read
-      packages: write
-    uses: ./.github/workflows/core-target.yml
-    with:
-      version: ${{ matrix.version }}
-      target: geospatial
+      target: cctu
       revision: ${{ needs.prepare.outputs.revision }}
     secrets:
       DOCKER_USER: ${{ secrets.DOCKER_USER }}
       DOCKER_PASSWORD: ${{ secrets.DOCKER_PASSWORD }}
 
+  
   smoke-test:
     if: always() && needs.prepare.result == 'success' && needs.prepare.outputs.smoke-versions != '[]'
     needs:
       - prepare
-      - r-ver
-      - rstudio
-      - tidyverse
-      - shiny
-      - shiny-verse
-      - verse
-      - geospatial
+      - cctu
     name: Smoke ${{ matrix.image.target }} ${{ matrix.image.platform }} R ${{ matrix.version }}
     strategy:
       fail-fast: false
       matrix:
         version: ${{ fromJSON(needs.prepare.outputs.smoke-versions) }}
         image:
-          - target: r-ver
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: r-ver
-            platform: linux/arm64
-            runner: ubuntu-24.04-arm
-          - target: rstudio
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: rstudio
-            platform: linux/arm64
-            runner: ubuntu-24.04-arm
-          - target: tidyverse
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: tidyverse
-            platform: linux/arm64
-            runner: ubuntu-24.04-arm
-          - target: shiny
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: shiny-verse
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: verse
-            platform: linux/amd64
-            runner: ubuntu-24.04
-          - target: geospatial
+          - target: cctu
             platform: linux/amd64
             runner: ubuntu-24.04
-          - target: geospatial
-            platform: linux/arm64
-            runner: ubuntu-24.04-arm
     runs-on: ${{ matrix.image.runner }}
     steps:
       - uses: actions/checkout@v7
@@ -294,7 +128,7 @@ jobs:
           fi
       - name: Login to Docker Hub
         if: steps.available.outputs.available == 'true'
-        uses: docker/login-action@v4.8.0
+        uses: docker/login-action@v4.7.0
         with:
           username: ${{ secrets.DOCKER_USER }}
           password: ${{ secrets.DOCKER_PASSWORD }}
```

``` diff
diff --git a/Makefile-master b/Makefile
index 415f6af..33021ce 100755
--- a/Makefile-master
+++ b/Makefile
@@ -87,13 +87,17 @@ report-all: $(foreach I, $(wildcard $(REPORT_SOURCE_ROOT)/*), report/$(I))
 
 
 # Move image list to wiki and update Home.md
-wiki-home: $(REPORT_DIR)/Versions.md $(REPORT_DIR)/_Sidebar.md
+wiki-home: $(REPORT_DIR)/Versions.md $(REPORT_DIR)/_Sidebar.md $(REPORT_DIR)/Edits.md
    cp -r $(IMAGELIST_DIR) $(REPORT_DIR)
    Rscript -e 'rmarkdown::render(input = "build/reports/wiki_home.Rmd", output_dir = "$(REPORT_DIR)", output_file = "Home.md")'
 $(REPORT_DIR)/_Sidebar.md: build/reports/_Sidebar.md
    cp $< $@
 $(REPORT_DIR)/Versions.md: build/reports/versions.Rmd build/args/history.tsv
    -Rscript -e 'rmarkdown::render(input = "$<", output_dir = "$(@D)", output_file = "$(@F)")'
+$(REPORT_DIR)/Edits.md: build/reports/edits.Rmd build/reports/edits.tsv
+   -Rscript -e 'rmarkdown::render(input = "$<", output_dir = "$(@D)", output_file = "$(@F)")'
+edits-page: build/reports/edits.Rmd build/reports/edits.tsv
+   -Rscript -e 'rmarkdown::render(input = "build/reports/edits.Rmd", output_dir = "$(REPORT_DIR)", output_file = "Edits.md")'
 
 clean:
    rm -r -f tmp/*
```

``` diff
diff --git a/build/reports/_Sidebar-master.md b/build/reports/_Sidebar.md
index 3c4723d..c9263a5 100644
--- a/build/reports/_Sidebar-master.md
+++ b/build/reports/_Sidebar.md
@@ -5,3 +5,4 @@ A list of the latest images and links to each reports can be found at Home.
 ## Docs
 
 - [[Versions]]: Description of some variables determined by the version of R.
+- [[Edits]]: Listing with comments of the edited files, and side-by-side comparions to the original.
```
