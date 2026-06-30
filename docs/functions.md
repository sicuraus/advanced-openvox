# Functions

OpenVox has a number of built-in functions for loading external data, iteration,
logging, manipulating data, and more. This chapter covers the most important
ones; the full list is in the
[built-in function reference](https://docs.openvoxproject.org/openvox/latest/function.html).

## Template and file functions

### `epp`

The `epp` function loads and evaluates an EPP template from a module's
`templates` directory:

```text
epp('module_name/filename', { parameter => value, })
```

[`epp`](https://docs.openvoxproject.org/openvox/latest/function.html#epp)

### `inline_epp`

The `inline_epp` function evaluates a string containing an EPP template:

```text
inline_epp('template string', { parameter => value, })
```

[`inline_epp`](https://docs.openvoxproject.org/openvox/latest/function.html#inlineepp)

### `template`

The `template` function loads and evaluates an ERB template from a module's
`templates` directory:

```text
template('module_name/filename')
```

[`template`](https://docs.openvoxproject.org/openvox/latest/function.html#template)

### `inline_template`

The `inline_template` function evaluates a string containing an ERB template:

```text
inline_template('template string')
```

[`inline_template`](https://docs.openvoxproject.org/openvox/latest/function.html#inlinetemplate)

### `file`

The `file` function loads a file from a module's `files` directory:

```text
file('module_name/filename')
```

[`file`](https://docs.openvoxproject.org/openvox/latest/function.html#file)

## Logging and failure

### Logging

OpenVox supports a number of functions for logging on the server evaluating
Puppet code. Each takes a string argument that is logged at an escalating log
level:

* [`debug`](https://docs.openvoxproject.org/openvox/latest/function.html#debug)
* [`info`](https://docs.openvoxproject.org/openvox/latest/function.html#info)
* [`notice`](https://docs.openvoxproject.org/openvox/latest/function.html#notice)
* [`warning`](https://docs.openvoxproject.org/openvox/latest/function.html#warning)
* [`err`](https://docs.openvoxproject.org/openvox/latest/function.html#err)
* [`alert`](https://docs.openvoxproject.org/openvox/latest/function.html#alert)
* [`crit`](https://docs.openvoxproject.org/openvox/latest/function.html#crit)
* [`emerg`](https://docs.openvoxproject.org/openvox/latest/function.html#emerg)

### `fail`

The `fail` function causes an immediate catalog compilation failure. Any
parameters passed to the function appear in the resulting stack trace.

[`fail`](https://docs.openvoxproject.org/openvox/latest/function.html#fail)

## Iteration

### `each`

`each` is the most common native iteration function. Given an `Iterable` data
type (such as `Array` or `Hash`), `each` loops over each value and runs a
*lambda* against it:

```puppet
$array.each |$value| { # Code block }
$hash.each |$key, $value| { # Code block }
```

[`each`](https://docs.openvoxproject.org/openvox/latest/function.html#each) ·
[Iterative functions](https://docs.openvoxproject.org/openvox/latest/functions_iterative.html) ·
[Lambdas](https://docs.openvoxproject.org/openvox/latest/lang_lambdas.html)

### `create_resources`

In older versions of Puppet (pre-Puppet 4) that lacked native iteration, the
`create_resources` function was used to create resources from a hash:

```puppet
$pkg = {
  'vim' => {
    'ensure' => 'installed',
  },
  'emacs' => {
    'ensure' => 'absent',
  },
}

create_resources('package', $pkg)
```

With native iteration, the following replaces the `create_resources` call:

```puppet
$pkg.each |$key, $value| {
  package { $key:
    * => $value,
  }
}
```

### Flow control

OpenVox supports the following functions for exiting a loop:

* [`break`](https://docs.openvoxproject.org/openvox/latest/function.html#break)
* [`next`](https://docs.openvoxproject.org/openvox/latest/function.html#next)
* [`return`](https://docs.openvoxproject.org/openvox/latest/function.html#return)

### Functions that take a lambda

* [`all`](https://docs.openvoxproject.org/openvox/latest/function.html#all)
* [`any`](https://docs.openvoxproject.org/openvox/latest/function.html#any)
* [`filter`](https://docs.openvoxproject.org/openvox/latest/function.html#filter)
* [`map`](https://docs.openvoxproject.org/openvox/latest/function.html#map)
* [`reduce`](https://docs.openvoxproject.org/openvox/latest/function.html#reduce)
* [`reverse_each`](https://docs.openvoxproject.org/openvox/latest/function.html#reverseeach)
* [`sort`](https://docs.openvoxproject.org/openvox/latest/function.html#sort)
* [`with`](https://docs.openvoxproject.org/openvox/latest/function.html#with)

## Declaring classes

* [`include`](https://docs.openvoxproject.org/openvox/latest/function.html#include)
  adds a class and its resources to a catalog.
* [`require`](https://docs.openvoxproject.org/openvox/latest/function.html#require)
  declares a class, but also adds a dependency on the required class.
* [`contain`](https://docs.openvoxproject.org/openvox/latest/function.html#contain)
  declares a class, including all of its resources as if they were defined in
  the current class.

!!! warning
    `include` is the only completely safe way to declare a class from multiple
    different classes.

Another way to declare a class is with a *resource-like `class` declaration*,
which is useful for explicitly specifying class parameters as resource
attributes:

```puppet
class { 'classname':
  parameter => 'value',
}
```

Like any normal resource, duplicate `class` declarations cause a catalog
compilation failure.

[Declaring classes](https://docs.openvoxproject.org/openvox/latest/lang_classes.html)

### `defined`

`defined` determines whether a class, resource type, or variable is available,
or whether a resource is declared in a catalog:

```text
defined('typename')
defined('classname')
defined('$variable')
defined(Resource['name'])
```

[`defined`](https://docs.openvoxproject.org/openvox/latest/function.html#defined)

## Other functions

There are many more built-in functions. A selection:

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| [`annotate`](https://docs.openvoxproject.org/openvox/latest/function.html#annotate) | [`empty`](https://docs.openvoxproject.org/openvox/latest/function.html#empty) | [`hocon_data`](https://docs.openvoxproject.org/openvox/latest/function.html#hocondata) | [`new`](https://docs.openvoxproject.org/openvox/latest/function.html#new) | [`step`](https://docs.openvoxproject.org/openvox/latest/function.html#step) |
| [`assert_type`](https://docs.openvoxproject.org/openvox/latest/function.html#asserttype) | [`eyaml_lookup_key`](https://docs.openvoxproject.org/openvox/latest/function.html#eyamllookupkey) | [`import`](https://docs.openvoxproject.org/openvox/latest/function.html#import) | [`partition`](https://docs.openvoxproject.org/openvox/latest/function.html#partition) | [`strftime`](https://docs.openvoxproject.org/openvox/latest/function.html#strftime) |
| [`binary_file`](https://docs.openvoxproject.org/openvox/latest/function.html#binaryfile) | [`find_file`](https://docs.openvoxproject.org/openvox/latest/function.html#findfile) | [`index`](https://docs.openvoxproject.org/openvox/latest/function.html#index) | [`realize`](https://docs.openvoxproject.org/openvox/latest/function.html#realize) | [`strip`](https://docs.openvoxproject.org/openvox/latest/function.html#strip) |
| [`call`](https://docs.openvoxproject.org/openvox/latest/function.html#call) | [`flatten`](https://docs.openvoxproject.org/openvox/latest/function.html#flatten) | [`join`](https://docs.openvoxproject.org/openvox/latest/function.html#join) | [`regsubst`](https://docs.openvoxproject.org/openvox/latest/function.html#regsubst) | [`tag`](https://docs.openvoxproject.org/openvox/latest/function.html#tag) |
| [`camelcase`](https://docs.openvoxproject.org/openvox/latest/function.html#camelcase) | [`floor`](https://docs.openvoxproject.org/openvox/latest/function.html#floor) | [`json_data`](https://docs.openvoxproject.org/openvox/latest/function.html#jsondata) | [`round`](https://docs.openvoxproject.org/openvox/latest/function.html#round) | [`tagged`](https://docs.openvoxproject.org/openvox/latest/function.html#tagged) |
| [`capitalize`](https://docs.openvoxproject.org/openvox/latest/function.html#capitalize) | [`fqdn_rand`](https://docs.openvoxproject.org/openvox/latest/function.html#fqdnrand) | [`keys`](https://docs.openvoxproject.org/openvox/latest/function.html#keys) | [`rstrip`](https://docs.openvoxproject.org/openvox/latest/function.html#rstrip) | [`then`](https://docs.openvoxproject.org/openvox/latest/function.html#then) |
| [`ceiling`](https://docs.openvoxproject.org/openvox/latest/function.html#ceiling) | [`generate`](https://docs.openvoxproject.org/openvox/latest/function.html#generate) | [`length`](https://docs.openvoxproject.org/openvox/latest/function.html#length) | [`scanf`](https://docs.openvoxproject.org/openvox/latest/function.html#scanf) | [`tree_each`](https://docs.openvoxproject.org/openvox/latest/function.html#treeeach) |
| [`chomp`](https://docs.openvoxproject.org/openvox/latest/function.html#chomp) | [`get`](https://docs.openvoxproject.org/openvox/latest/function.html#get) | [`lest`](https://docs.openvoxproject.org/openvox/latest/function.html#lest) | [`sha1`](https://docs.openvoxproject.org/openvox/latest/function.html#sha1) | [`type`](https://docs.openvoxproject.org/openvox/latest/function.html#type) |
| [`chop`](https://docs.openvoxproject.org/openvox/latest/function.html#chop) | [`getvar`](https://docs.openvoxproject.org/openvox/latest/function.html#getvar) | [`lstrip`](https://docs.openvoxproject.org/openvox/latest/function.html#lstrip) | [`sha256`](https://docs.openvoxproject.org/openvox/latest/function.html#sha256) | [`unique`](https://docs.openvoxproject.org/openvox/latest/function.html#unique) |
| [`compare`](https://docs.openvoxproject.org/openvox/latest/function.html#compare) | [`group_by`](https://docs.openvoxproject.org/openvox/latest/function.html#groupby) | [`match`](https://docs.openvoxproject.org/openvox/latest/function.html#match) | [`shellquote`](https://docs.openvoxproject.org/openvox/latest/function.html#shellquote) | [`unwrap`](https://docs.openvoxproject.org/openvox/latest/function.html#unwrap) |
| [`convert_to`](https://docs.openvoxproject.org/openvox/latest/function.html#convertto) | [`hiera`](https://docs.openvoxproject.org/openvox/latest/function.html#hiera) | [`max`](https://docs.openvoxproject.org/openvox/latest/function.html#max) | [`size`](https://docs.openvoxproject.org/openvox/latest/function.html#size) | [`upcase`](https://docs.openvoxproject.org/openvox/latest/function.html#upcase) |
| [`dig`](https://docs.openvoxproject.org/openvox/latest/function.html#dig) | [`hiera_array`](https://docs.openvoxproject.org/openvox/latest/function.html#hieraarray) | [`md5`](https://docs.openvoxproject.org/openvox/latest/function.html#md5) | [`slice`](https://docs.openvoxproject.org/openvox/latest/function.html#slice) | [`values`](https://docs.openvoxproject.org/openvox/latest/function.html#values) |
| [`digest`](https://docs.openvoxproject.org/openvox/latest/function.html#digest) | [`hiera_hash`](https://docs.openvoxproject.org/openvox/latest/function.html#hierahash) | [`min`](https://docs.openvoxproject.org/openvox/latest/function.html#min) | [`split`](https://docs.openvoxproject.org/openvox/latest/function.html#split) | [`versioncmp`](https://docs.openvoxproject.org/openvox/latest/function.html#versioncmp) |
| [`downcase`](https://docs.openvoxproject.org/openvox/latest/function.html#downcase) | [`hiera_include`](https://docs.openvoxproject.org/openvox/latest/function.html#hierainclude) | [`module_directory`](https://docs.openvoxproject.org/openvox/latest/function.html#moduledirectory) | [`sprintf`](https://docs.openvoxproject.org/openvox/latest/function.html#sprintf) | [`yaml_data`](https://docs.openvoxproject.org/openvox/latest/function.html#yamldata) |
