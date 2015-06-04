Flexiconf configs are used for defining your application's configuration. 

In your config, you define the directives and arguments for each directive. The structure and available directives for your config is derived from the defined schema for your application. Unlike generic formats used for storing configuration details, like JSON or YAML, flexiconf configs are only valid in the context of a provided schema.

The syntax for defining configs is similar to the syntax used for defining schemas. Documentation outlining your application's config structure and available directives can be automatically generated from your schema using the CLI tools.

### Sample configuration

```
server :9000 {
    virtualHost tristan.blea.se {
        alias foo.blea.se;
        root /var/www/se/blea/tristan;
    }

    virtualHost flexiconf.blea.se {
        root /var/www/se/blea/flexiconf;
    }
}
```

### Schemas define your directives

Because flexiconf configs are coupled to their schemas, you'll need to document the schema or use flexiconf's CLI tools for generating documentation to provide to end users. While the flexiconf config syntax may be similar from one config to another, the contents and structure will vary based on the schema definition.

When you use flexiconf to load and parse a config and schema file pair, config files will fail to parse if they do not adhere to the provided schema. The parser can be configured to allow for varying levels of strictness.

### Built-in directives

Built-in directives are available for helping organize your configuration files (`use`, `group`, and `include`) and are documented in more detail below.

##### Groups

The built-ins `group` and `use` let you define groups of directives that can be included in other sections of your config:

```
group foo {
  myDirective foo bar;
}

someDirectiveWithBlock {
  use foo;
  myOtherDirective baz qux;
}

anotherDirectiveWithBlock {
  use foo;
}
```

The configuration will be expanded at run time to look like:

```
someDirectiveWithBlock {
  myDirective foo bar;
  myOtherDirective baz qux;
}

anotherDirectiveWithBlock {
  myDirective foo bar;
}
```

Groups definitions are lexically scoped to their surrounding context.

```
someDirectiveWithBlock {
  group foo {
    myDirective foo bar;
  }
  
  use foo;
  
  myOtherDirective baz qux;
  
  nestedDirectiveBlock {
    use foo;
  }
}

anotherDirectiveWithBlock {
  use foo;  # Will fail with: Unknown group: foo at bad_config.conf:10:2
}
```

In the example above, the configuration will fail to parse due to the group `foo` only being available within the context of `someDirectiveWithBlock`.

##### Includes

As configurations grow larger, it can be easier to manage them by splitting them up across several files. You can use `include` to include contents of another file in the context. 

Given the files:

```
# my_other_config.conf;
myDirective foo bar;
myOtherDirective baz qux;
```

```
# my_config.conf
someDirectiveWithBlock {
  include my_other_config.conf;
}
```

The file will be included at run time and the configuration will look like:

```
someDirectiveWithBlock {
  myDirective foo bar;
  myOtherDirective baz qux;
}
```
