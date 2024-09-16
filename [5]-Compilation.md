implemented using open source : 
https://github.com/sejoonkimmm/Car-instrument/wiki/How-Configure-Cross-compile-on-Github-action---Docker%3F

## broad logic (diagram)
    

## Explanation about Compiling(Native & Cross)
- There are 2 methods of compiling: one is the ‘native compile’, and the other is the ‘cross compile’.
    
## Github & Github Action
- Made a workflow that runs on the GitHub by using ‘GitHub action’
- It builds an artifact when we push the code on the GitHub. This artifact is an executive file made by Qt.
- Install QEMU and docker Buildx on the Docker image and compile it using CMake.