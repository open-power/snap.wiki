# Welcome to the donut wiki !
![Donut Logo](http://openpowerfoundation.org/wp-content/uploads/2016/03/black-background-2-150x150.jpg)

## Using Git

Make sure to add "Signed-off-by: <...>" to your commit messages via

* using "git commit -s"

or
 
* enabling "prepare-commit-msg" by renaming the file .git/hooks/prepare-commit-msg.sample to .git/hooks/prepare-commit-msg and removing the two "#" at the end of this file.

>    SOB=$(git var GIT_AUTHOR_IDENT | sed -n 's/^\(.*>\).*$/Signed-off-by: \1/p')
     <br>
     grep -qs "^$SOB" "$1" || echo "$SOB" >> "$1"

By adding the Signed-off-by message you declare that you have read, understood and accept our contribution rules outlined in the following document: https://github.com/open-power/donut/blob/OpenCL/CONTRIBUTING.md

## Flashing new Bitstreams

To update the bitstream/images (bin) files on your FPGA accelerator card, please use the capi-flash-schript utility. The last version of this tool can be downloaded from the following location:

* [capi-utils](https://github.com/ibm-capi/capi-utils)