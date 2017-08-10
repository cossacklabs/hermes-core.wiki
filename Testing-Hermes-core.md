# Testing the performance of Hermes-core

We thoroughly tested Hermes-core to ensure it is bug-free.  
The testing process was subdivided into the following stages:
- Module testing,
- Static code analysis,
- Dynamic code analysis.

Here's what we did and here's how it worked:

## Module testing

Unit testing involves writing several test procedure calls and verifying the correctness of the returned values.    
The majority of the interface functions of Hermes-core demands backends (for Data/Credential/Keystore) and transport to be implemented beforehand.   
To simplify the testing and eliminate the influence of additional factors, simplified in-memory backends have been implemented for Stores (Data store, Credential store, Keystore) and transport using _pipes_. 

The implementation and tests of backend and transport can be found in the corresponding folder of the [`tests` folder in Hermes-core repository](https://github.com/cossacklabs/hermes-core/tree/master/tests). The [`tests/rpc`](https://github.com/cossacklabs/hermes-core/tree/master/tests/rpc) folder contains unit tests of the RPC implemented with the help of the transport mentioned above. 

A standard target test was also added to the main Makefile for building tests. This means that you need to type the following command into the command line to build the tests:
```console
make test
```
To generate DEBUG information, all the `make` targets support the `DEBUG=yes` flag.   
To launch all the unit tests, a standard target check was added to Makefile. To launch all the tests, type the following into the terminal:
```console
make check
```
It's worth mentioning that the check target does not build the project.

In addition to unit testing, Hermes-core was also tested using static and dynamic code analysers. 

## Static code analysis

For static code analysis we used cppcheck and clang static analysis tools.

```console
$ cppcheck .
Checking docs/examples/c/key<sub>gen</sub>/key<sub>gen</sub>.c …
1/59 files checked 1% done
Checking docs/examples/c/mid<sub>hermes</sub>/client/hermes<sub>client</sub>.c …
2/59 files checked 3% done
Checking docs/examples/c/mid<sub>hermes</sub>/common/transport.c …
3/59 files checked 5% done
Checking docs/examples/c/mid<sub>hermes</sub>/credential<sub>store</sub><sub>service</sub>/db.c …
4/59 files checked 6% done
Checking docs/examples/c/mid<sub>hermes</sub>/credential<sub>store</sub><sub>service</sub>/main.c …
5/59 files checked 8% done
Checking docs/examples/c/mid<sub>hermes</sub>/data<sub>store</sub><sub>service</sub>/db.c …
6/59 files checked 10% done
Checking docs/examples/c/mid<sub>hermes</sub>/data<sub>store</sub><sub>service</sub>/main.c …
7/59 files checked 11% done
Checking docs/examples/c/mid<sub>hermes</sub>/key<sub>store</sub><sub>service</sub>/db.c …
8/59 files checked 13% done
Checking docs/examples/c/mid<sub>hermes</sub>/key<sub>store</sub><sub>service</sub>/main.c …
9/59 files checked 15% done
Checking docs/examples/c/mid<sub>hermes</sub><sub>low</sub><sub>level</sub>/commands.c …
10/59 files checked 16% done
Checking docs/examples/c/mid<sub>hermes</sub><sub>low</sub><sub>level</sub>/credential<sub>store</sub>.c …
11/59 files checked 18% done
Checking docs/examples/c/mid<sub>hermes</sub><sub>low</sub><sub>level</sub>/data<sub>store</sub>.c …
12/59 files checked 20% done
Checking docs/examples/c/mid<sub>hermes</sub><sub>low</sub><sub>level</sub>/key<sub>store</sub>.c …
13/59 files checked 22% done
Checking docs/examples/c/mid<sub>hermes</sub><sub>low</sub><sub>level</sub>/main.c …
14/59 files checked 23% done
Checking docs/examples/c/utils/base64.c …
15/59 files checked 25% done
Checking docs/examples/c/utils/utils.c …
16/59 files checked 27% done
Checking gohermes/transport.c …
17/59 files checked 28% done
Checking pyhermes/pyhermes.c …
18/59 files checked 30% done
Checking pyhermes/transport.c …
19/59 files checked 32% done
Checking src/common/buffer.c …
20/59 files checked 33% done
Checking src/common/hm<sub>hash</sub><sub>table</sub>.c …
21/59 files checked 35% done
Checking src/credential<sub>store</sub>/client.c …
22/59 files checked 37% done
Checking src/credential<sub>store</sub>/functions.c …
23/59 files checked 38% done
Checking src/credential<sub>store</sub>/server.c …
24/59 files checked 40% done
Checking src/credential<sub>store</sub>/service.c …
25/59 files checked 42% done
Checking src/data<sub>store</sub>/client.c …
26/59 files checked 44% done
Checking src/data<sub>store</sub>/functions.c …
27/59 files checked 45% done
Checking src/data<sub>store</sub>/server.c …
28/59 files checked 47% done
Checking src/data<sub>store</sub>/service.c …
29/59 files checked 49% done
Checking src/key<sub>store</sub>/client.c …
30/59 files checked 50% done
Checking src/key<sub>store</sub>/functions.c …
31/59 files checked 52% done
Checking src/key<sub>store</sub>/server.c …
32/59 files checked 54% done
Checking src/key<sub>store</sub>/service.c …
33/59 files checked 55% done
Checking src/mid<sub>hermes</sub>/credential<sub>store</sub><sub>impl</sub>.c …
34/59 files checked 57% done
Checking src/mid<sub>hermes</sub>/data<sub>store</sub><sub>impl</sub>.c …
35/59 files checked 59% done
Checking src/mid<sub>hermes</sub>/key<sub>store</sub><sub>impl</sub>.c …
36/59 files checked 61% done
Checking src/mid<sub>hermes</sub>/mid<sub>hermes</sub>.c …
37/59 files checked 62% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/mid<sub>hermes</sub><sub>ll</sub><sub>block</sub>.c …
38/59 files checked 64% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/mid<sub>hermes</sub><sub>ll</sub><sub>buffer</sub>.c …
39/59 files checked 66% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/mid<sub>hermes</sub><sub>ll</sub><sub>rights</sub><sub>list</sub>.c …
40/59 files checked 67% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/mid<sub>hermes</sub><sub>ll</sub><sub>token</sub>.c …
41/59 files checked 69% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/mid<sub>hermes</sub><sub>ll</sub><sub>user</sub>.c …
42/59 files checked 71% done
Checking src/mid<sub>hermes</sub><sub>ll</sub>/utils.c …
43/59 files checked 72% done
Checking src/rpc/buffers<sub>list</sub>.c …
44/59 files checked 74% done
Checking src/rpc/client.c …
45/59 files checked 76% done
Checking src/rpc/param<sub>pack</sub>.c …
46/59 files checked 77% done
Checking src/rpc/server.c …
Checking src/rpc/server.c: DEBUG…
47/59 files checked 79% done
Checking tests/common/test<sub>credential</sub><sub>store</sub><sub>db</sub>.c …
48/59 files checked 81% done
Checking tests/common/test<sub>data</sub><sub>store</sub><sub>db</sub>.c …
49/59 files checked 83% done
Checking tests/common/test<sub>key</sub><sub>store</sub><sub>db</sub>.c …
50/59 files checked 84% done
Checking tests/common/test<sub>transport</sub>.c …
51/59 files checked 86% done
Checking tests/common/test<sub>utils</sub>.c …
52/59 files checked 88% done
Checking tests/credential<sub>store</sub>/credential<sub>store</sub><sub>tests</sub>.c …
53/59 files checked 89% done
Checking tests/data<sub>store</sub>/data<sub>store</sub><sub>tests</sub>.c …
54/59 files checked 91% done
Checking tests/key<sub>store</sub>/key<sub>store</sub><sub>tests</sub>.c …
55/59 files checked 93% done
Checking tests/mid<sub>hermes</sub>/mid<sub>hermes</sub>.c …
56/59 files checked 94% done
Checking tests/rpc/param<sub>pack</sub><sub>test</sub>.c …
57/59 files checked 96% done
Checking tests/rpc/rpc<sub>test</sub>.c …
58/59 files checked 98% done
Checking tests/rpc/server<sub>test</sub>.c …
59/59 files checked 100% done
```

## Dynamic code analysis
While the static code analysis is performed without executing the code (i.e. on the compilation stage), the dynamic analysis is performed during the code execution. 
When analyzing the compiled code from a security perspective, dynamic analysis often means "fuzzing".
The advantage of fuzzing is that it is almost fully devoid of false positives (which quite often takes place then static analisers are used). 
Usually a fuzzer feeds the tst data into the STDIN of the app through using a temporary file. If the process crashes - the fuzzer will notice it and will write the data into the `crashes` directory.
An important moment for a successful fuzzing is the compilation of the app while using Address Sanitizer - thi way the app is guaranteed to crash when even one byte of the dynamic mempory is owerwritten.

There are two approaches to fuzzing:
- fuzzing separate functions that look suspicious,
- fuzzing the whole app.

The libfuzzer library was used for fuzzing. 
For implementing the first approach, a minimal wrapper needs to be written for the application:
```(fuzz.c)
int LLVMFuzzerTestOneInput(const uint8<sub>t</sub> \*Data, size<sub>t</sub> Size) {
  functionForTest(Data, Size);
  return 0;
}
```

Compiling the wrapper with the addition of libFuzzer library:
```
clang++ -g -fsanitize=address -fsanitize-coverage=trace-pc-guard FTS/tutorial/fuzz.c libFuzzer.a
```

In constrast to AFL, the libFuzzer.a library provides the `main` function (which simplifies the process as we don't need to implement it ourselves).

After compiling the test, let's launch:
```
$ ./a.out
```

If you've read this far into the documentation, congratulations! Contact us via info@cossacklabs.com - we have a nice surprise for you :)
For all the testem Hermes-core functions, the result is the same - error-free:

```console
INFO: Seed: 3918206239
INFO: Loaded 1 modules (14 guards): [0x73be00, 0x73be38),
INFO: -max<sub>len</sub> is not provided, using 64
INFO: A corpus is not provided, starting from an empty corpus
\\#0      READ units: 1
\\#1      INITED cov: 3 ft: 3 corp: 1/1b exec/s: 0 rss: 26Mb
\\#8      NEW    cov: 4 ft: 4 corp: 2/29b exec/s: 0 rss: 26Mb L: 28 MS: 2 InsertByte-InsertRepeatedBytes-
\\#3405   NEW    cov: 5 ft: 5 corp: 3/82b exec/s: 0 rss: 27Mb L: 53 MS: 4 InsertByte-EraseBytes-&#x2026;
\\#8664   NEW    cov: 6 ft: 6 corp: 4/141b exec/s: 0 rss: 27Mb L: 59 MS: 3 CrossOver-EraseBytes-&#x2026;
\\#272167 NEW    cov: 7 ft: 7 corp: 5/201b exec/s: 0 rss: 51Mb L: 60 MS: 1 InsertByte-
```
