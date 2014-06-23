You can use Zim to create a web site. Here is one simple way to do it:

1. Create a new folder for the project. We'll call it `foo`.
2. Under `foo` create two folders `scripts` and `src`.
3. Open `foo/src` as a Zim notebook. Make the `Home Page` of your notebook a page called `index`.
4. Create a file in `scripts` called `build.sh`:

    #!/bin/bash
    cd "`dirname "$0"`"
    cd ..
    
    mkdir -p build
    cd build
    [ -e index.html ] && rm -rf *
    cd ..
    zim --export \
      --format=html --template=Print \
      --output=./build --index-page=sitemap \
      src
