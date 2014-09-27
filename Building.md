#Instructions for building libjson-c on windows.

download http://oss.metaparadigm.com/json-c/json-c-0.9.tar.gz 

from the directory into which you downloaded the above \:

    tar xvfz json-c-0.9.tar.gz
    cd json-c-0.9
    ## had to compile with -w (disable warnings otherwise it gave errors
    ./configure CFLAGS=-w
    make
    make install

original instructions found at http://trac.osgeo.org/postgis/wiki/DevWikiWinMingWSys_20#a17.CompilingJSON-C