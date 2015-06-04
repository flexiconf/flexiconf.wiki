# CLI Tools

Flexiconf includes a CLI tool for inspecting and validating configurations and schemas. Common usages are listed below, but for all usage options, run `flexiconf -h`.


### Inspect

Parse config, print configuration tree and warnings to stdout:

```
flexiconf inspect <configPath> <schemaPath>
```

Sample output:

```
$ flexiconf inspect sample_config.conf sample_schema.conf
> defaults (sample_config.conf:1:0)
  > compression off (sample_config.conf:2:4)
  > connectTimeout 200 (sample_config.conf:3:4)
  > requestTimeout 10000 (sample_config.conf:4:4)
> destination my_blog (sample_config.conf:11:0)
  > requestTimeout 1000 (sample_config.conf:12:4)
  > server tristan.blea.se:80 (sample_config.conf:13:4)
  > connectTimeout 400 (sample_config.conf:8:4)
> destination private_app (sample_config.conf:19:0)
  > server my.private.app.colo:8080 (sample_config.conf:20:4)
> destination foo_bar (sample_config.conf:34:0)
> server :9000 (sample_config.conf:37:0)
  > host www.blea.se (sample_config.conf:38:4)
    > alias origin.www.blea.se (sample_config.conf:39:8)
    > root /var/blease/www (sample_config.conf:41:8)
    > filter bot on (sample_config.conf:43:8)
    > filter cors off (sample_config.conf:44:8)
    > filter userAgentDetection off (sample_config.conf:45:8)
    > route /blog my_blog (sample_config.conf:47:8)
    > route /blog-assets my_blog (sample_config.conf:48:8)
> server 127.0.0.1:9001 (sample_config.conf:51:0)
  > host * (sample_config.conf:52:4)
    > route / admin_interface (sample_config.conf:53:8)
    > route /blog my_blog (sample_config.conf:24:4)
    > route /blog-assets my_blog (sample_config.conf:25:4)
```

### Validate

Validate a configuration against a schema. Will exit zero for valid configuration, and non-zero for invalid configuration.

```
flexiconf validate <configPath> <schemaPath>
```

Sample output:

```
$ flexiconf validate good_config.conf sample_schema.conf
OK
```

```
$ flexiconf validate bad_config.conf sample_schema.conf
Failed:
- File 'bad_include.conf' does not exist at bad_config.conf:14:4
- Unknown group: bad_group at bad_config.conf:16:4
```

### Generate Docs

Generate schema documentation, outputs to stdout if target is not given:

```
flexiconf generate-docs [-t|--template templatePath] <schemaPath> [target]
```

Sample usage:

```
$ flexiconf generate-docs sample_schema.conf /tmp/docs.html
```

Currently, the documentation generator has limited functionality. It generates HTML using mustache templates and it will automatically parse any Markdown in your schema's doc comments. Refer to the [default theme](https://github.com/flexiconf/flexiconf/blob/master/flexiconf-docgen/src/main/resources/themes/default/layout.mustache) if you need to create your own templates.
