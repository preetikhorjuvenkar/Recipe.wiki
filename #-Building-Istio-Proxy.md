# Building Istio Proxy

The instructions provided below specify the steps to build [Istio Proxy](https://github.com/istio/proxy) version 0.4.0 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._

  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building Istio Proxy
#### 1.1) Install dependencies
* RHEL (7.1, 7.2, 7.3, 7.4)
   
	```
	sudo yum install -y git java-1.8.0-openjdk-devel zip gcc-c++ unzip python libtool automake cmake golang curl wget gcc vim patch binutils-devel bzip2 make
	```

	* Build GCC  6.3.0:  

		```bash
		cd /<source_root>/
		wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
		tar -xvzf gcc-6.3.0.tar.gz  
		cd gcc-6.3.0/  
		./contrib/download_prerequisites  
		cd /<source_root>/  
		mkdir gcc_build  
		cd gcc_build/  
		../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  
		make  
		sudo make install  
		export PATH=/opt/gcc/bin:$PATH  
		sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
		export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
		export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include
		sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.22 /lib64/libstdc++.so.6
		export LD_LIBRARY_PATH='/opt/gcc/$LIB'
		```	

* SLES (12 SP1, 12 SP2, 12 SP3)
   
	```
	sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel wget git pkg-config zip unzip python libtool automake cmake zlib-devel gcc6 gcc6-c++ binutils-devel patch which
	sudo ln -s /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -s /usr/bin/g++-6 /usr/bin/g++
	sudo ln -s /usr/bin/gcc /usr/bin/cc
	```

	* Install GO:  

		```bash
		cd /<source_root>/
		wget https://storage.googleapis.com/golang/go1.9.2.linux-s390x.tar.gz
		chmod ugo+r go1.9.2.linux-s390x.tar.gz
		sudo tar -C /usr/local -xzf go1.9.2.linux-s390x.tar.gz
		export PATH=$PATH:/usr/local/go/bin
		go version
		cd to the directory where gcc is installed, usually cd /usr/bin, then execute
		sudo ln gcc s390x-linux-gnu-gcc  
		```	

* Ubuntu 16.04
   
	```
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip g++ zlib1g-dev unzip python libtool automake cmake golang-any curl wget build-essential realpath
	```

* Ubuntu 17.10
   
	```
	sudo apt-get update
	sudo apt-get install -y git openjdk-8-jdk pkg-config zip zlib1g-dev unzip python libtool automake cmake golang-any curl wget build-essential realpath  rsync clang g++-6
	sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
	sudo ln -s /usr/bin/gcc-6 /usr/bin/gcc
	sudo ln -s /usr/bin/g++-6 /usr/bin/g++
	sudo ln -s /usr/bin/gcc /usr/bin/cc		
	```

#### 1.2)  Build Bazel version 0.8.0

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.8.0/bazel-0.8.0-dist.zip
   unzip bazel-0.8.0-dist.zip
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  	
  
#### 1.3) Download source code of envoy

```bash
    cd /<source_root>/
    wget https://github.com/envoyproxy/envoy/archive/e593fedc3232fbb694f3ec985567a2c7dff05212.zip
    unzip e593fedc3232fbb694f3ec985567a2c7dff05212.zip
    mv envoy-e593fedc3232fbb694f3ec985567a2c7dff05212/ envoy    
```

* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/backward.sh`:

    ```diff
    @@ -6,4 +6,5 @@ VERSION=1.3

	wget -O backward-cpp-$VERSION.tar.gz https://github.com/bombela/backward-cpp/archive/v$VERSION.tar.gz
	tar xf backward-cpp-$VERSION.tar.gz
	+sed -i '/uctx->uc_mcontext.regs->nip/a \#elif defined(__s390x__)\n\                error_addr = reinterpret_cast<void*>(uctx->uc_mcontext.psw.addr);' backward-cpp-$VERSION/backward.hpp
	cp backward-cpp-$VERSION/backward.hpp $THIRDPARTY_BUILD/include
    ```
	
* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/boringssl.sh`:
	
    ```diff
	@@ -7,6 +7,8 @@ COMMIT=68f84f5c40644e029ed066999448696b01caba7a  # chromium-60.0.3112.78
	 git clone https://boringssl.googlesource.com/boringssl
	 cd boringssl
	 git reset --hard $COMMIT
	+sed -i '/OPENSSL_PNACL/a \#elif defined(__s390x__)\n\#define OPENSSL_64_BIT' include/openssl/base.h
	+sed -i '/set(ARCH "ppc64le")/a \elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")\n\  set(ARCH "s390x")' CMakeLists.txt
	 cmake -DCMAKE_CXX_FLAGS:STRING="${CXXFLAGS} ${CPPFLAGS}" \
	   -DCMAKE_C_FLAGS:STRING="${CFLAGS} ${CPPFLAGS}" \
	   -DCMAKE_BUILD_TYPE=RelWithDebInfo .  
    ```
* Edit file `/<source_root>/envoy/ci/build_container/build_recipes/luajit.sh`:
	
    ```diff 
    @@ -2,11 +2,9 @@

    set -e

    -VERSION=2.0.5
    -
    -wget -O LuaJIT-"$VERSION".tar.gz https://github.com/LuaJIT/LuaJIT/archive/v"$VERSION".tar.gz
    -tar xf LuaJIT-"$VERSION".tar.gz
    -cd LuaJIT-"$VERSION"
    +git clone https://github.com/linux-on-ibm-z/LuaJIT.git
    +cd LuaJIT
    +git checkout v2.1
    
    # Fixup Makefile with things that cannot be set via env var.
    cat > ../luajit_make.diff << EOF

    ```
* Edit file `/<source_root>/envoy/source/exe/signal_action.cc`:

    ```diff    	
	@@ -18,6 +18,8 @@ void SignalAction::sigHandler(int sig, siginfo_t* info, void* context) {
		 error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext.gregs[REG_RIP]);
	 #elif defined(__APPLE__) && defined(__x86_64__)
		 error_pc = reinterpret_cast<void*>(ucontext->uc_mcontext->__ss.__rip);
	+#elif defined(__s390x__)
	+    error_pc =  reinterpret_cast<void*>(ucontext->uc_mcontext.psw.addr);
	 #else
	 #warning "Please enable and test PC retrieval code for your arch in signal_action.cc"
	 // x86 Classic: reinterpret_cast<void*>(ucontext->uc_mcontext.gregs[REG_EIP]);

    ```
* Edit file `/<source_root>/envoy/ci/prebuilt/BUILD`  (Only for SLES and RHEL)

```diff
@@ -37,10 +37,10 @@

 cc_library(
     name = "googletest",
-    srcs = [
-        "thirdparty_build/lib/libgmock.a",
-        "thirdparty_build/lib/libgtest.a",
-    ],
+    srcs = glob([
+        "thirdparty_build/lib*/libgmock.a",
+        "thirdparty_build/lib*/libgtest.a",
+    ]),
     hdrs = glob([
         "thirdparty_build/include/gmock/**/*.h",
         "thirdparty_build/include/gtest/**/*.h",

```
 
#### 1.4) Download source code of bazelbuild/rules_go version 0.8.0
```bash
    cd /<source_root>/
    git clone https://github.com/bazelbuild/rules_go.git
    cd rules_go 
    git checkout 0.8.0
```
* Edit file `/<source_root>/rules_go/go/private/rules/stdlib.bzl`: 

    ```diff
   	@@ -59,7 +59,7 @@ def _stdlib_impl(ctx):
	"GOOS": ctx.attr.goos,
	"GOARCH": ctx.attr.goarch,
	"CGO_ENABLED": "1" if ctx.attr.cgo else "0",
	-"CC": cc_path,
	+"CC": "/usr/bin/gcc",
	"CXX": cc_path,
	"COMPILER_PATH": linker_path
	}
    ```
#### 1.5) Download source code of Istio Proxy version 0.4.0
```bash
    cd /<source_root>/
    git clone https://github.com/istio/proxy.git
    cd proxy && git checkout 0.4.0
```
* Edit file `/<source_root>/proxy/WORKSPACE`:

   _**Note:** Substitute for /<source_root>/ in the below diff._  

    ```diff
	@@ -34,12 +34,17 @@ bind(
        actual = "//external:ssl",
        )
	-ENVOY_SHA = "e593fedc3232fbb694f3ec985567a2c7dff05212"  # Oct 31, 2017
	+#ENVOY_SHA = "e593fedc3232fbb694f3ec985567a2c7dff05212"  # Oct 31, 2017

	-http_archive(
	-    name = "envoy",
	-    strip_prefix = "envoy-" + ENVOY_SHA,
	-    url = "https://github.com/envoyproxy/envoy/archive/" + ENVOY_SHA + ".zip",	
	+local_repository(
	+  name = "envoy",
	+  path = "/<source_root>/envoy",
	 )

	 load("@envoy//bazel:repositories.bzl", "envoy_dependencies")
	@@ -54,10 +59,15 @@ load("@envoy_api//bazel:repositories.bzl", "api_dependencies")

	 api_dependencies()

	-git_repository(
	-    name = "io_bazel_rules_go",
	-    commit = "9cf23e2aab101f86e4f51d8c5e0f14c012c2161c",  # Oct 12, 2017 (Add `build_external` option to `go_repository`)
	-    remote = "https://github.com/bazelbuild/rules_go.git",	
	+
	+local_repository(
	+ name = "io_bazel_rules_go",
	+ path = "/<source_root>/rules_go",
	 ) 
    ```

#### 1.6) Build Istio Proxy
```bash
cd /<source_root>/proxy
make build
```
_**Note:** Build might fail with following error. Rerun the build without doing make clean._  
```bash
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:20:5: Fetching external dependencies...
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:26:5:
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:27:5: Timed out; also encountered an error while attempting to retrieve output.
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:28:5: External dep build exited with return code: 256.
DEBUG: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:30:9:  External dependency build failed, check above log for errors and ensure all prerequisites at https://github.com/envoyproxy/envoy/blob/master/bazel/README.md#quick-start-bazel-build-for-developers are met.
ERROR: /home/test/.cache/bazel/_bazel_test/c6bcd29c0eae8b7d416d5d709f130283/external/envoy/bazel/repositories.bzl:232:13: no such package '@envoy_deps//': External dep build failed and referenced by '//external:tcmalloc_and_profiler'.
ERROR: Analysis of target '//src/envoy/auth:envoy' failed; build aborted: Loading failed.
INFO: Elapsed time: 697.338s
Makefile:25: recipe for target 'build' failed
make: *** [build] Error 1
```

## Step 2:  Execute Test Suite (Optional)
* Edit file `/<source_root>/proxy/Makefile` to run only ipv4 test cases as ipv6 ones are not supported:

    ```diff    	
	@@ -34,7 +34,7 @@ clean:
			@bazel clean

	 test:
	-       @bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //...
	+       @bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //... --test_env=ENVOY_IP_TEST_VERSIONS=v4only

	 test_envoy:
			@bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_TEST_ARGS) //src/envoy/mixer/...

    ```

* Run the test suite
   ```bash
   cd /<source_root>/proxy
   make test
   ```
_**Note:** While running the test suite, some test cases might fail. Rerun them._  

## References:

   https://github.com/istio/proxy

   https://github.com/istio/istio/blob/master/DEV-GUIDE.md
