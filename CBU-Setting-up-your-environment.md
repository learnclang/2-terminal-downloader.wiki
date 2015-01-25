#### 1. Installing libcurl

*A summary steps required to get an installation going*

#### 2. Compiling a simple program with `libcurl`

Here is what compiling with `libcurl` from a terminal may look like.

```bash
$ gcc <inputfile> -o <outputfile> -l curl
```

And here is how it works via CodeBlocks.

1. link library:
  - Project `>` Build Options `>` Linker Settings `>` Add `>` "Path to libcurl.a"
2. link "include" folder:
  - Project `>` Build Options `>` Search Directory `>` Compiler `>` Add `>` "Path to include folder"

#### [`Writing the software ->`](CBU Writing the software)