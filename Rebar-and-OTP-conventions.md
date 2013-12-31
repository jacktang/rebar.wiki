### OTP Conventions

Rebar expects projects to follow the OTP conventions as described in the
[[OTP Design Principles|http://www.erlang.org/doc/design_principles/]] document:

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