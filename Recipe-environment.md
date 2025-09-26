---
title: Recipe: environment
last_updated: 2017-03-06T19:28:13+00:00
---
module load tool/idl-8.1

limit stacksize unlimited

limit vmemoryuse unlimited

setenv IDL_PATH /discover/nobackup/dqduffy/geos5/IDL3:/discover/nobackup/projects/gmao/osse2/IDL3:+{\$IDL_DIR}/lib
