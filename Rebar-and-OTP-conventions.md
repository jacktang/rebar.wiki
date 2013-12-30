Rebar expects projects to follow the OTP conventions as described in the
[[OTP Design Principles|http://www.erlang.org/doc/design_principles/applications.html]]:

 * application directory with the following sub-directories
  * `src`
  * `ebin`
  * `priv`
  * `include`
 * application resource file: `ebin/project.app` or `src/project.app.src`

In addition to the above, rebar presents the following conventions:

* `test` directory containing Erlang [[EUnit|http://www.erlang.org/doc/man/eunit.html]] test source files
* `c_src` directory containing C source files for building [[port drivers|http://www.erlang.org/doc/reference_manual/ports.html]]