Flexiconf schemas are used for defining your application's configuration format. A schema must be provided to flexiconf for it to be able to parse a configuration.
 
The syntax for defining schemas is similar to the syntax used for defining configurations. You define the directives, parameters each directive accepts, any flags for a directive, and, optionally, add documentation for end users of your configuration format. 

All built-ins available for defining configurations (`use`, `group`, and `include`) are available and for defining schemas, allowing you to better organize your schemas and reduce duplication where possible.

### Sample schema

```
## ## Servers
##
## Defines a server and the interface this server should listen on
## - <pre>server :9000 { ... }</pre>
## - <pre>server 127.0.0.1:8080 { ... }</pre>
##
server listenInterface:String {

    ## ### Virtual hosts
    ## Defines a virtual host for this server
    ## - <pre>virtualHost tristan.blea.se { ... }</pre>
    ##
    virtualHost name:String {

        ## Defines additional aliases to use for this virtual host
        ## - <pre>alias foo.blea.se;</pre>
        ##
        alias name:String;

        ## Defines the path on the filesystem to serve for this virtual host's root
        root path:String [once];

    }
}
```

### Defining directives

Some examples of directives:

**Directive with no parameters:**

```
directiveName;
```

This defines a directive named `directiveName/0`.

**Directive with one parameters:**

```
directiveName param:String;
```

This defines a directive named `directiveName/1`.

**Directive with multiple parameters:**

```
directiveName param:String anotherParam:Int;
```

This defines a directive named `directiveName/2`.

**Directive that allows child directives:**

Directives may allow child directives within a provided block. Blocks define a new context. If you have multiple child directives shared across blocks, consider using `group` and `use` to reduce duplication.

```
bar { 
  baz param:String;
  qux {
    foo param:Int;
  }
}
```

This defines a directive named `bar/0*` that accepts a block containing `baz/1` and `qux/0*`, which in turn may contain `foo/1`.

**Directive with one flag:**

```
foo [once];
```

This defines a directive named `foo/0` that may only be used once within it's context.

**Directive with multiple flag:**

Multiple flags can be defined for a directive by specifying them in a comma-separated list. See below for a list of flags.  

```
anotherConfigDirective [once, require];
```

This defines a directive named `anotherConfigDirective/0` that must be used once within it's context.


**Directive taking advantage of params, flags, and blocks:**

```
directiveName param:String [once, require] {
  childDirectiveA ...;
}
```

This defines a directive named `directiveName/1*` that requires a block and must be used once within it's context.

### Allowed Types

- `Bool` - boolean value: accepts `on|y|true` as truthy and `off|n|false` as falsy
- `Decimal` - decimal value with double precision
- `Duration` - time value in milliseconds - may append a unit suffix to specify durations in other units (supports `s|m|h|d|w|M|y`)
- `Int` - integer value
- `Percentage` - decimal value with double precision - scales values  0%-100% to a range of 0 to 1
- `String` - string value - quoting is not required unless the value contains whitespace

### Allowed Flags

- `once` - allow a directive to only be used once in a given context
- `require` - requires a directive to be used at least once within the given context

### Built-in Documentation

Specify documentation for your directives by prefixing lines with `##` and using MarkDown to describe the usage and intent for the directives you define. These notes can be used to generate full documentation using the flexiconf CLI tools.

See CLI.md for more information on using the CLI tools.

### Directive uniqueness 

Name, arity, and whether a directive accepts a block determine the uniqueness of a directive; you may define multiple directives with the same name in a context as long as they accept a different number of arguments and/or differ in their block usage:

```
## Directive for defining the port we should listen on
listen port:Int;

## Directive for defining the interface and port we should listen on
listen interface:String port:Int;
```

The example above is legal because `listen/1` and `listen/2` accept a different number of arguments

```
## Directive for defining the port we should listen on
listen port:Int;

## Directive for defining the port we should listen on and override default settings
listen port:Int {
  ## Enable SO_REUSEADDR
  socketReuse enabled:Bool;
}
```

Even though both directives in the example above accept the same number of arguments, the example is legal because `listen/1` and `listen/1*` differ in that the second directive accepts a block and the first does not.

```
## Directive for defining the port we should listen on
listen port:Int;

## Directive for defining the interface we should listen on
listen interface:String;
```

The example above is NOT legal because `listen/1` and `listen/1` accept the same number of arguments and exist within the same context.

```
## Directive for defining the port we should listen on
listen port:Int;

## Define a server with a given name
server name:String {
  ## Directive for defining the interface we should listen on
  listen interface:String;
}
```

The example above is legal because `listen/1` and `listen/1` exist in different contexts.
