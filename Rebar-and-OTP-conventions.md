### OTP Conventions

Rebar expects projects to follow the OTP conventions as described in the
[[OTP Design Principles|http://www.erlang.org/doc/design_principles/des_princ.html]] document:

#### Applications

An [[application|http://www.erlang.org/doc/design_principles/applications.html]] should consists of the following set of directories:

  * `src`
  * `ebin`
  * `priv`
  * `include`

and have an application resource file: `ebin/example_project.app` or `src/example_project.app.src`. In the later case, the `ebin/example_project.app` file is generated from the `src/example_project.app.src` one automatically during the compilation phase.

### Rebar conventions

In addition to the above, rebar presents the following conventions:

#### Tests

Rebar searches `test` directory for [[EUnit|http://www.erlang.org/doc/man/eunit.html]] test source files.

#### Port drivers

`c_src` directory is expected to contain C source files for building [[port drivers|http://www.erlang.org/doc/reference_manual/ports.html]].

#### Releases

Rebar provides possibility to build Erlang application [[releases|http://www.erlang.org/doc/design_principles/release_structure.html]].
A directory is treated as a source of files pertaining to the release infrastructure if
it contains `reltool.conf` file. Necessary files (including the `reltool.conf` file) can be created with help of the `rebar create-node` [[command|Rebar Commands]]. See [[Release Handling]] page for details.