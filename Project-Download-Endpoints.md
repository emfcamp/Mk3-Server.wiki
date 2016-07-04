# Project Download Endpoints

The download endpoints are planned to be the following:

* `/projects/$username/$project_name/$version_no` Root of project
  * `/get`
    * `/archive/tar` - Download .tar of project (uncompressed)
    * `/archive/tgz` - Download .tar.gz of project
    * `/archive/zip` - Download .zip of project
    * `/manifest` - newline seperated list of all files
    * `/file/$file_path_in_project/$filename` - Download that file