```
{variables, [{appid, "myapp"}]}.

{template, "simpleapp.app.src", "src/{{appid}}.app.src"}.
{template, "simpleapp_app.erl", "src/{{appid}}_app.erl"}.
{template, "simpleapp_sup.erl", "src/{{appid}}_sup.erl"}.
```

Above is rebar built-in [`simpleapp.template`](https://github.com/rebar/rebar/blob/master/priv/templates/simpleapp.template), As it shows, the template file includes two parts:

  1. Variables definition 
  1. Actions based on instructions, and the actions are executed in the defined order. Meanwhile, the pre-defined variables can be referenced in each action. 

## Instructions

###  `dir`
### `file` 
### `template` 
### `copy` 
### `chmod` 
### `symlink`
### `if`
### `case` 
