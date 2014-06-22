As mentioned on the [[Rebar commands]] page, rebar provides possibility to use so called templates to speedup creation of typical modules, applications, tests, etc.

For example, you can run the following command to create a module implementing the `gen_server` OTP behaviour by running the following command:

```sh
$ rebar create template=simplesrv srvid=example
==> exampleapp (create)
Writing src/example.erl
```

The list of built-in templates can be found on the [[Built-in templates]] page.

In addition to the built-in templates, `rebar` users can create their own templates by placing them to the `~/.rebar/templates/` directory. After that the templates can be invoked in the same fashion as the built-in ones:

```sh
$ rebar create template=mytemplate
```

Please note that an up-to-date list of all currently installed templates can be found by running the `rebar list-templates` command:

```sh
$ rebar list-templates
==> exampleapp (list-templates)
  * simplesrv: priv/templates/simplesrv.template (escript) (variables: "srvid")
  * simplenode: priv/templates/simplenode.template (escript) (variables: "nodeid")
...
```