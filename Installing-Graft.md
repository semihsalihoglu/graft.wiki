(TODO) How to get and install Graft and its prerequisites.

## Prerequisites for Building Graft
### Getting Maven
(TODO)

### Getting Protocol Buffers
If your system doesn't have `protoc` command, you need to install [Protocol Buffers](https://code.google.com/p/protobuf/):

    wget https://protobuf.googlecode.com/files/protobuf-2.5.0.tar.gz
    tar xfz protobuf-2.5.0.tar.gz
    cd protobuf-2.5.0
    ./configure
    make
    make check
    make install

## Building Graft
### Getting Giraph Trunk
    git clone https://github.com/apache/giraph.git -b trunk
    cd giraph
    mvn -DskipTests --projects .,giraph-core install

### Getting Graft under Giraph, Building and Installing It
    git clone https://github.com/semihsalihoglu/graft.git giraph-debugger
    cd giraph-debugger
    mvn -DskipTests compile
    
    PATH=$PWD:$PATH  # Add current directory to PATH, so we can easily run giraph-debug later