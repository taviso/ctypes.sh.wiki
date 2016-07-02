
> THIS DOCUMENT DESCRIBES AN UPCOMING FEATURE OF CTYPES.SH VERSION 1.1


Bash doesn't provide any way to interact with native data structures, so ctypes.sh will translate native structures into bash format and back again. This process is called packing and unpacking.

In most cases, working with structures in `ctypes.sh` is quite simple.

## Working with Structures

In many cases, `ctypes.sh` can automatically import structures from the libraries you want to use. This makes working with structures in bash simple and easy. If automatic structure definition doesn't work, don't worry, there are troubleshooting steps below.

### Automatic Structure Definition

To define a structure in bash, use the `struct` command. The format is the name of a structure defined a library you have previously loaded via `dlopen`, followed by the name of the variable to contain the structure.

```
$ struct stat s
```

This creates an empty bash version of the standard `stat` structure in the variable `s`. To access the members of the structure, specify the member name in brackets, like `${s[st_size]}`. If you need to access the member of a nested structure, use `.` between member names. For example, `${s[st_atim.tv_sec]}`.

Let's look at a complete example.

```bash
$ dlcall -n statbuf -r pointer malloc $(sizeof stat)
pointer:0x734608
$ struct stat passwd
$ dlcall -r int __xstat 0 "/etc/passwd" $statbuf
int:0
$ unpack $statbuf passwd
$ echo ${passwd[st_mtim.tv_sec]}
long:1446019680
$ date --date=@1446019680
Wed Oct 28 01:08:00 PDT 2015
$ stat -c %y /etc/passwd
2015-10-28 01:08:00.843728968 -0700
```

In this example we use the `sizeof` command to allocate memory with malloc, call `stat()` on `/etc/passwd` (note that on Linux, `__xstat` is used instead of `stat`) and translate the result into a bash structure. From here we can access members and verify that we got the data we expected.

#### Unions

Most structures can be imported automatically, but structures containing unions are ambiguous. That is, they could be imported in one of many different ways.

By default, the first member of a union is always selected. If that is not what you want, you need to override the parsing with the `-u` option.

Consider a structure like this:

```c
struct whatever {
 union {
  int a;
  float b;
 } blah;
};
```

If you want `${whatever[blah.b]}` rather than `${whatever[blah.a]}`, you need to override the parsing like this:

```bash
$ struct -u blah:b whatever whatever
```

Separate more unions with commas, for example `struct -u blah:b,foo:x,bar.baz:y whatever foo`

##### Anonymous Unions

It is common for programmers to use anonymous unions in C. This is only legal when the result is unambiguous, so you can just omit the union name. For example, the following structure could be addressed like `${whatever[.a]}`

```c
struct {
 union { int a };
 union { long b };
}
```

#### Troubleshooting Automatic Structures

Automatic structure definition works by parsing the DWARF debugging data in libraries. `ctypes.sh` includes data for many standard UNIX types already, but if you are using another library you may need to install the debugging data.

* On Fedora, RedHat or CentOS, try `debuginfo-install <library>`
* On Debian or Ubuntu, try `apt-get install <library>-dbg`
* On FreeBSD, enable `WITH_DEBUG_FILES` in `src.conf` and recompile
* If this is your own library, don't use `strip` or `gcc -s`

If none of these are possible, you can either define the structure manually, or build a small shared object.

##### Creating a shared object

If you do not have debugging data for your library, but you do have the header files for it, you can build a small shared object and `ctypes.sh` can import the structures from it.

Create a .c file that just creates the structure you are using.

```
$ cat example.c
#include <yourlibrary.h>

struct yourstruct test;
```

Compile that c file with debugging data.

```
$ cc -g -shared -o example.so example.c
```

Now load that file into bash so that `ctypes.sh` knows to search it.

```
$ dlopen ./example.so
0x234180
```

Your structure should now be available.

#### Caveats

Some less-common features like bitfields and complex multi-dimensional arrays can be difficult to parse, if the result is incorrect or `ctypes.sh` cannot parse your structure correctly, please file a bug.

#### Technical Notes

The `struct` command creates an unusual bash data structure. You're probably familiar with indexed arrays (`declare -a`) and associative arrays (`declare -A`). Internally, bash stores associative arrays as hash tables, which means the order of elements is discarded.

You can check this yourself:

```bash
$ declare -A hello
$ hello[st_blksize]=9 hello[st_size]=8 hello[st_rdev]=7 hello[st_gid]=6 hello[st_uid]=5 hello[st_mode]=4 hello[st_nlink]=3 hello[st_ino]=2 hello[st_dev]=1
$ echo ${hello[@]}
1 2 9 3 5 7 6 4 8
```

However, bash's internal API allows you to create associative arrays with an arbitrary bucket size. `ctypes.sh` abuses this feature to create associative arrays that maintain their order, by setting the bucket size to 1. This means the arrays created by `struct` are effectively linked lists.

Please note that because of this, arrays created by the `struct` command may act differently than the arrays created with `declare -A`. `ctypes.sh` does this so that the more natural associative array syntax can be used with structures.

### Manual Structure Definition

If you cannot use automatic structure definition, you can define your structure manually in an indexed array.

```bash
    $ data=(int int long pointer)
    $ unpack pointer:0x9e2d90 data
    $ echo ${data[@]}
    int:1460145432 int:32586 long:10350560 pointer:(nil)
```

## Packing and Unpacking

`ctypes.sh` provides two commands for interacting with structs, `pack` and `unpack`.

* `pack` converts from an array of prefixed types to native format.
* `unpack` converts a pointer to an array of prefixed types.

In its simplest form, you specify the types and a pointer to fetch them from

```bash
    $ data=(int int long pointer)
    $ unpack pointer:0x9e2d90 data
    $ echo ${data[@]}
    int:1460145432 int:32586 long:10350560 pointer:(nil)
```