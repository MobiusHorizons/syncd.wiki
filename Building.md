#Instructions for building libjson-c in mingw

1. download the latest source form github: https://github.com/json-c/json-c

2. set the following environment variables:
    
    export ac_cv_func_realloc_0_nonnull=yes
    export ac_cv_func_malloc_0_nonnull=yes

3. run mingw-configure && make && make install