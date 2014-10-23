Rebar is a feature rich Erlang **build tool** that makes it easy to compile and test Erlang applications, port drivers/executables and releases.

### Why should I use it?

 * Where possible, rebar uses standard Erlang/OTP conventions for project structures, thus minimizing the amount of the build configuration work necessary
 * Rebar provides versatile [[dependency management|Dependency management]], enabling application writers
to easily re-use common libraries from a variety of locations (git, hg, etc)
 * Being a self-contained Erlang script (escript), rebar makes it easy to distribute or even
embed it directly into a project.

### Documentation

* [[Getting Started]]
* [[Rebar and OTP Conventions|Rebar-and-OTP-conventions]]
* [[Rebar Commands]]
* [[Dependency management]]
* [[Dynamic configuration]]
* [[Template Support]]
* [[Built-in templates|Built-in-templates]]
* [[Release Handling]]
* [[Upgrades]]

### Presentations

 * Dave Smith demonstrates [[conversion of an existing application|http://vimeo.com/8311407]] to a rebar project
 * [[Applied rebar (Common Patterns for Usage)|http://www.erlang-factory.com/conference/ErlangUserConference2012/speakers/DizzySmith]] by Dave Smith

### Getting Help

Feel free to turn to the project's [[mailing list|http://lists.basho.com/pipermail/rebar_lists.basho.com]] or ask questions on #rebar IRC channel at [[irc.freenode.net|http://freenode.net]].

### Extending rebar

* [[Building rebar from sources|Building Rebar]]
* [[Extensions|Extending-rebar]]
* [[Deprecations]]

### How rebar processes files
* [[Processing .app files]]
* [[Processing reltool.config]]
* [[Processing versions in configuration files]]