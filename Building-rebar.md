## Dependencies

To build rebar you will need a working installation of [[Erlang R13B03|http://www.erlang.org/download.html]] (or later).

Should you want to clone the [[rebar repository|http://github.com/rebar/rebar/]], you will also
need [[git|http://git-scm.com/]].

## Downloading

Clone the git repository:

```sh
$ git clone git://github.com/rebar/rebar.git
```

## Building

```sh
$ cd rebar/
$ ./bootstrap 
Recompile: src/getopt
...
Recompile: src/rebar_utils
==> rebar (compile)
Congratulations! You now have a self-contained script called "rebar" in
your current working directory. Place this script anywhere in your path
and you can use rebar to build OTP-compliant apps.
```

As the console listing indicates, you now have a `rebar`
[[escript|http://www.erlang.org/doc/man/escript.html]] which you can place into your project's directory or to a directory from the system's executable files search path.