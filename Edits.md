Details of Edits
================
2026-11-06 08:35:37 UTC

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
|  | makefile | adding lines to create this file |

</div>

# Comparison

We show the detailed line by line comparison below

``` diff
< scripts/install_R_source.sh                             
> scripts/install_R_source_edit.sh                        
@@ 139,5 / 139,7 @@                                       
  make                                                    
  make install                                            
> make install-tests                                      
  make clean                                              
> chmod a+w /usr/local/lib/R/tests/                       
                                                          
  ## Add a library directory (for user-installed packages)
< scripts/install_texlive.sh       
> scripts/install_texlive_edit.sh  
@@ 63,4 / 63,9 @@                  
      bitset \                     
      bookmark \                   
>     collection-latex \           
>     collection-fontsrecommended \
>     collection-latexrecommended \
>     collection-fontsextra \      
>     collection-latexextra \      
      context \                    
      ec \                         
< scripts/install_verse.sh  
> scripts/install_verse_ed..
@@ 71,5 / 71,5 @@           
      raptor2-utils         
                            
< apt-get remove -y systemd 
> #apt-get remove -y systemd
  apt-get -y autoremove     
                            
< build/reports/versions-master.Rmd                                             
> build/reports/versions.Rmd                                                    
@@ 1,4 / 1,4 @@                                                                 
  ---                                                                           
< title: R, CRAN, RStudio Server versions correspondance                        
> title: R, CRAN, RStudio Server, cctu package versions correspondance          
  output:                                                                       
    github_document:                                                            
@@ 15,8 / 15,12 @@                                                              
```

\< In order to get coherent versioned Rocker containers, versions of R, R package  
s, RStudio Server, and TeX packages are match on a time scale by
default.\
\> In order to get coherent versioned Rocker containers, versions of R,
R package

s, RStudio Server, cctu, and TeX packages are match on a time scale by
default

.

For information about old images with 3.X.X tags, please check [the
`rocker-or g/rocker-versioned`
repository](https://github.com/rocker-org/rocker-versioned%20/blob/master/VERSIONS.md).

\> For cctu image pre 4.4.1 please see the \[archived old repo\](<https://github.co>  
m/shug0131/rocker-versioned2)\
\>\
\> The images are stored in
\[docker\](<https://registry.hub.docker.com/r/shug0131/c>

ctu) and
[github](https://github.com/cam-ctu/rocker_edit/pkgs/container/cctu) \>\
\## Rules

@@ 45,5 / 49,6 @@\
`Ubuntu version` = ubuntu_version,\
`CRAN date` = r_freeze_date,\
\< `RStudio version` = rstudio_version\
\> `RStudio version` = rstudio_version,\
\> `cctu package version`= cctu_version\
)\
\`\`\`\
\< build/scripts/generate-args-master.R\
\> build/scripts/generate-args.R\
@@ 170,4 / 170,5 @@\
ubuntu_lts_versions_file = "build/variables/ubuntu-lts-versions.tsv",\
rstudio_versions_file = "build/variables/rstudio-versions.tsv",\
\> cctu_versions_file="build/variables/cctu-versions.tsv",\
n_r_versions = 6,\
check_rstudio = is_rstudio_deb_available,\
@@ 199,5 / 200,14 @@\
) \|\>\
dplyr::filter(r_release_date \>= ubuntu_release_date + 90) \|\>\
\< dplyr::slice_max(ubuntu_release_date, with_ties = FALSE, by =
r_version)\
\> dplyr::slice_max(ubuntu_release_date, with_ties = FALSE, by =
r_version) \| : \>\
\> tidyr::expand_grid(\
\> readr::read_tsv(\
\> cctu_versions_file,\
\> show_col_types = FALSE,\
\> col_types = list(cctu_version = readr::col_character())\
\> )\
\> ) \|\>\
\> dplyr::filter(r_freeze_date \> cctu_commit_date \|
is.na(r_freeze_date)) \|\> \> dplyr::slice_max(cctu_commit_date,
with_ties = FALSE, by = r_version)

    df_all <- df_base |>                                                        

@@ 265,5 / 275,6 @@\
ctan,\
r_major_latest,\
\< r_minor_latest\
\> r_minor_latest,\
\> cctu_version\
)\
}\
\< build/scripts/generate-bakefiles-master.R\
\> build/scripts/generate-bakefiles.R\
@@ 51,5 / 51,5 @@\
default_labels\
)\
\<
bake_json_content$target$`r-ver`$tags <- c("docker.io/rocker/r-ver", "ghcr.i
: o/rocker-org/r-ver") |>                                                       
>   bake_json_content$target$`r-ver`$tags \<-
c("docker.io/shug0131/r-ver", "ghcr : .io/cam-ctu/r-ver") \|\>\
generate_versioned_tags()

@@ 59,5 / 59,5 @@\
default_labels\
)\
\<
bake_json_content$target$rstudio$tags <- c("docker.io/rocker/rstudio", "ghcr
: .io/rocker-org/rstudio") |>                                                   
>   bake_json_content$target$rstudio$tags \<-
c("docker.io/shug0131/rstudio", "gh : cr.io/cam-ctu/rstudio") \|\>\
generate_versioned_tags(rstudio = TRUE)

@@ 67,5 / 67,5 @@\
default_labels\
)\
\<
bake_json_content$target$tidyverse$tags <- c("docker.io/rocker/tidyverse", "
: ghcr.io/rocker-org/tidyverse") |>                                             
>   bake_json_content$target$tidyverse$tags \<-
c("docker.io/shug0131/tidyverse", : "ghcr.io/cam-ctu/tidyverse") \|\>\
generate_versioned_tags(rstudio = TRUE)

@@ 75,7 / 75,16 @@\
default_labels\
)\
\<
bake_json_content$target$verse$tags <- c("docker.io/rocker/verse", "ghcr.io/
: rocker-org/verse") |>                                                         
>   bake_json_content$target$verse$tags \<-
c("docker.io/shug0131/verse", "ghcr.i : o/cam-ctu/verse") \|\>\
generate_versioned_tags(rstudio = TRUE)\
\>\
\> \## cctu

> bake_json_content$target$cctu$labels <- c(                                  
>     bake_json_content$target$cctu$labels,\
> default_labels\
> )\
> bake_json_content$target$cctu\$tags \<- c("docker.io/shug0131/cctu",
> "ghcr.io/ : cam-ctu/cctu") \|\>\
> generate_versioned_tags()
>
> ## geospatial
>
> bake_json_content$target$geospatial$labels <- c(                            
> @@ 83,5 / 92,5 @@                                                               
> default_labels                                                            
> )                                                                           
> <   bake_json_content$target$geospatial$tags \<-
> c("docker.io/rocker/geospatial", : "ghcr.io/rocker-org/geospatial")
> \|\>\
> bake_json_content$target$geospatial\$tags \<-
> c("docker.io/shug0131/geospatial : ", "ghcr.io/cam-ctu/geospatial")
> \|\>\
> generate_versioned_tags(rstudio = TRUE)

@@ 91,5 / 100,5 @@\
default_labels\
)\
\<
bake_json_content$target$shiny$tags <- c("docker.io/rocker/shiny", "ghcr.io/
: rocker-org/shiny") |>                                                         
>   bake_json_content$target$shiny$tags \<-
c("docker.io/shug0131/shiny", "ghcr.i : o/cam-ctu/shiny") \|\>\
generate_versioned_tags()

@@ 99,5 / 108,5 @@\
default_labels\
)\
\<
bake_json_content$target$`shiny-verse`$tags <- c("docker.io/rocker/shiny-ver
: se", "ghcr.io/rocker-org/shiny-verse") |>                                     
>   bake_json_content$target$`shiny-verse`$tags \<-
c("docker.io/shug0131/shiny-v : erse", "ghcr.io/cam-ctu/shiny-verse")
\|\>\
generate_versioned_tags()

\< build/scripts/ge.. \> build/scripts/ge.. @@ 63,5 / 63,6 @@\
"geospatial", "shiny",\
\< "shiny-verse" \> "shiny-verse", \> "cctu"\
)\
) \|\>\
\< build/scripts/generate-matrix-master.R\
\> build/scripts/generate-matrix.R\
@@ 36,2 / 36,6 @@\
utils::tail(1) \|\>\
write_matrix("build/matrix/latest.json")\
\>\
\> supported_versions \|\>\
\> utils::tail(2) \|\>\
\> write_matrix("build/matrix/latest-two.json") \<
build/scripts/generate-variables-master.R\
\> build/scripts/generate-variables.R\
@@ 124,4 / 124,26 @@

> cctu_versions \<-function(..., .n = 10){\
> gert::git_remote_ls(remote =
> "<https://github.com/cam-ctu/cctu.git>")\|\>\
> dplyr::filter(stringr::str_detect(ref, "^refs/tags/\[vV\]?")) \|\>\
> dplyr::mutate(\
> cctu_version = stringr::str_extract(ref, r"(\[vV\]?...{0,1} : \*)"),\
> commit_url =
> glue::glue("<https://api.github.com/repos/cam-ctu/cctu/commi> :
> ts/{oid}"),\
> .keep = "none"\
> ) \|\>\
> dplyr::slice_head(n = .n) \|\>\
> dplyr::rowwise()\|\>\
> dplyr::mutate(cctu_commit_date = get_github_commit_date(commit_url))
> \|\>\
> dplyr::ungroup() \|\>\
> tidyr::drop_na() \|\>\
> dplyr::select(\
> cctu_version,\
> cctu_commit_date\
> ) \|\>\
> dplyr::arrange(cctu_commit_date)\
> }
>
> r_versions_with_freeze_dates() \|\>\
> readr::write_tsv("build/variables/r-versions.tsv", na = "")\
> @@ 153,2 / 175,7 @@\
> ) \|\>\
> readr::write_tsv("build/variables/geos-versions.tsv", na = "")
>
> cctu_versions() \|\>\
> readr::write_tsv("build/variables/cctu-versions.tsv", na = "")
>
> \< build/templates/bakefiles/main.docker-bake-master.json\
> build/templates/bakefiles/main.docker-bake.json\
> @@ 5,11 / 5,5 @@\
> {\
> "targets": \[\
> \< "r-ver",\
> \< "rstudio",\
> \< "tidyverse",\
> \< "shiny",\
> \< "shiny-verse",\
> \< "verse",\
> \< "geospatial"\
> "cctu"\
> \]\
> }\
> @@ 21,5 / 15,5 @@\
> "dockerfile": "dockerfiles/r-ver\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/r-ver",\
> "org.opencontainers.image.title": "shug0131/r-ver",\
> "org.opencontainers.image.description": "Reproducible builds to fixed
> version of R",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> @@ 32,5 / 26,5 @@\
> "dockerfile": "dockerfiles/rstudio\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/rstudio",\
> "org.opencontainers.image.title": "shug0131/rstudio",\
> "org.opencontainers.image.description": "RStudio Server with fixed ver
> sion of R",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> @@ 43,10 / 37,10 @@\
> "dockerfile": "dockerfiles/tidyverse\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/tidyverse",\
> "org.opencontainers.image.title": "shug0131/tidyverse",\
> "org.opencontainers.image.description": "Version-stable build of R, RS
> tudio Server, and R packages.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> "org.opencontainers.image.version": "R-{{r_version}}"\
> },\
> \< "platforms": \["linux/amd64", "linux/arm64"\],\
> "platforms": \["linux/amd64"\],\
> "cache-to": \["type=inline"\]\
> },\
> @@ 54,5 / 48,5 @@\
> "dockerfile": "dockerfiles/verse\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/verse",\
> "org.opencontainers.image.title": "shug0131/verse",\
> "org.opencontainers.image.description": "Adds tex & related publishing
> packages to version-locked tidyverse image.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> @@ 62,13 / 56,24 @@\
> "cache-to": \["type=inline"\]\
> },\
> "cctu": {\
> "dockerfile": "dockerfiles/cctu\_{{r_version}}.Dockerfile",\
> "labels": {\
> "org.opencontainers.image.title": "shug0131/cctu",\
> "org.opencontainers.image.description": "Adds CCTU packages to version
> : -locked verse image.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> : tu_series}}",\
> "org.opencontainers.image.version": "R-{{r_version}}"\
> },\
> "platforms": \["linux/amd64"\],\
> "cache-to": \["type=inline"\]\
> },\
> "geospatial": {\
> "dockerfile": "dockerfiles/geospatial\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/geospatial",\
> "org.opencontainers.image.title": "shug0131/geospatial",\
> "org.opencontainers.image.description": "Docker-based Geospatial toolk
> it for R, built on versioned Rocker image.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> "org.opencontainers.image.version": "R-{{r_version}}"\
> },\
> \< "platforms": \["linux/amd64", "linux/arm64"\],\
> "platforms": \["linux/amd64"\],\
> "cache-to": \["type=inline"\]\
> },\
> @@ 76,5 / 81,5 @@\
> "dockerfile": "dockerfiles/shiny\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/shiny",\
> "org.opencontainers.image.title": "shug0131/shiny",\
> "org.opencontainers.image.description": "Shiny Server on versioned Roc
> ker image.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> @@ 87,5 / 92,5 @@\
> "dockerfile": "dockerfiles/shiny-verse\_{{r_version}}.Dockerfile",\
> "labels": {\
> \< "org.opencontainers.image.title": "rocker/shiny-verse",\
> "org.opencontainers.image.title": "shug0131/shiny-verse",\
> "org.opencontainers.image.description": "Rocker Shiny image + Tidyvers
> e R packages. Uses version-stable image.",\
> "org.opencontainers.image.base.name": "docker.io/library/ubuntu:{{ubun
> tu_series}}",\
> \< .github/workflows_original/reports.yml\
> .github/workflows/reports.yml\
> @@ 15,5 / 15,4 @@\
> workflows:\
> \- "Build & Push Core images"\
> \< - "Build & Push experimental images"\
> branches:\
> \- "master"\
> @@ 65,25 / 64,4 @@\
> path: tmp

\< inspect-experimental:\
\< runs-on: ubuntu-latest\
\< steps:\
\< - uses: <actions/checkout@v7>\
\< - name: Clean up\
\< run: \|\
\< docker image prune --all --force\
\< - name: Pull images\
\< run: \|\
\< BAKE_JSON="bakefiles/experimental.docker-bake.json"\
\< BAKE_GROUP="default"  \
\< make pull-image-group\
\< - name: Inspect built image\
\< run: \|\
\< IMAGELIST_NAME="experimental.tsv"  \
\< make inspect-image-all\
\< - name: Upload artifacts\
\< uses: <actions/upload-artifact@v7>\
\< with:\
\< name: tmp-experimental\
\< path: tmp

    publish_reports:                                             

@@ 91,5 / 69,4 @@\
needs:\
\- inspect-main\
\< - inspect-experimental\
runs-on: ubuntu-latest\
container:\
\< .github/workflows_original/core.yml\
\> .github/workflows/core.yml\
@@ 49,5 / 49,5 @@\
id: matrix\
run: \|\
\< JSON=build/matrix/latest.json\
\> JSON=build/matrix/latest-two.json\
if \[\[ "${{ github.event_name }}" == "workflow_run" ]]; then         
              JSON=build/matrix/all.json                                        
@@ 75,118 / 75,10 @@                                                            
            echo "rstudio-versions=${RSTUDIO}"
\>\>"${GITHUB_OUTPUT}"             
            echo "smoke-versions=$(jq -cn --argjson normal
"${VERSIONS}" --argjs
  on rstudio "${RSTUDIO}" '\$normal +
$rstudio | unique')" >>"${GITHUB_OUTPUT}"\
\<\
\< r-ver:\
\< if: needs.prepare.outputs.versions != '\[\]'\
\< needs: prepare\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: r-ver\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}\
\<\
\< rstudio:\
\< needs:\
\< - prepare\
\< - r-ver\
\< if: \>-\
\< !cancelled() && needs.prepare.result == 'success' &&\
\< (needs.r-ver.result == 'success' \|\| needs.r-ver.result ==
'skipped') && \< needs.prepare.outputs.rstudio-versions != '\[\]'\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: rstudio\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}\
\<\
\< tidyverse:\
\< needs:\
\< - prepare\
\< - rstudio\
\< if: \>-\
\< !cancelled() && needs.rstudio.result == 'success' &&\
\< needs.prepare.outputs.rstudio-versions != '\[\]'\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: tidyverse\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}\
\<\
\< shiny:\
\< needs:\
\< - prepare\
\< - r-ver\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: shiny\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}\
\<\
\< shiny-verse:\
\< needs:\
\< - prepare\
\< - shiny\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: shiny-verse\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}

\< verse:\
\> cctu:\
needs:\
\- prepare\
\< - tidyverse\
if: \>-\
\< !cancelled() && needs.tidyverse.result == 'success' &&\
\< needs.prepare.outputs.rstudio-versions != '\[\]'\
\> !cancelled() && needs.prepare.outputs.rstudio-versions != '\[\]'\
strategy:\
fail-fast: false\
@@ 199,5 / 91,5 @@\
with:\
version: \${{ matrix.version }}\
\< target: verse\
\> target: cctu\
revision: \${{ needs.prepare.outputs.revision }}\
secrets:\
@@ 205,26 / 97,4 @@\
DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}

\< geospatial:\
\< needs:\
\< - prepare\
\< - verse\
\< if: \>-\
\< !cancelled() && needs.verse.result == 'success' &&\
\< needs.prepare.outputs.rstudio-versions != '\[\]'\
\< strategy:\
\< fail-fast: false\
\< matrix:\
\< version: \${{ fromJSON(needs.prepare.outputs.rstudio-versions) }}\
\< permissions:\
\< contents: read\
\< packages: write\
\< uses: ./.github/workflows/core-target.yml\
\< with:\
\< version: \${{ matrix.version }}\
\< target: geospatial\
\< revision: \${{ needs.prepare.outputs.revision }}\
\< secrets:\
\< DOCKER_USER: \${{ secrets.DOCKER_USER }}\
\< DOCKER_PASSWORD: \${{ secrets.DOCKER_PASSWORD }}

    smoke-test:                                                                 

@@ 232,11 / 102,5 @@\
needs:\
\- prepare\
\< - r-ver\
\< - rstudio\
\< - tidyverse\
\< - shiny\
\< - shiny-verse\
\< - verse\
\< - geospatial\
\> - cctu\
name: Smoke \${{ matrix.image.target }} \${{ matrix.image.platform }} R
\${{ matrix.version }}\
strategy:\
@@ 245,37 / 109,7 @@\
version: \${{ fromJSON(needs.prepare.outputs.smoke-versions) }}\
image:\
\< - target: r-ver\
\> - target: cctu\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: r-ver\
\< platform: linux/arm64\
\< runner: ubuntu-24.04-arm\
\< - target: rstudio\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: rstudio\
\< platform: linux/arm64\
\< runner: ubuntu-24.04-arm\
\< - target: tidyverse\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: tidyverse\
\< platform: linux/arm64\
\< runner: ubuntu-24.04-arm\
\< - target: shiny\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: shiny-verse\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: verse\
\< platform: linux/amd64\
\< runner: ubuntu-24.04\
\< - target: geospatial\
platform: linux/amd64\
runner: ubuntu-24.04\
\< - target: geospatial\
\< platform: linux/arm64\
\< runner: ubuntu-24.04-arm\
runs-on: \${{ matrix.image.runner }}\
steps:

\`\`\`
