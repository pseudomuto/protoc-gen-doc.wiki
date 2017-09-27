The tool supports fully custom output formats through user-provided [Mustache](http://mustache.github.io/) templates.

* [Basic Example](#basic-example)
* [Template Input Data Format](#template-input-data-format)
* [Available Mustache Lambdas](#available-mustache-lambdas)

## Basic Example

Generating documentation from

<table>
  <tr><td><b>Person.proto</b></td><td><b>Pet.proto</b></td></tr>
  <tr>
    <td valign="top">
<pre lang="protobuf">
/// Describes a person.
message Person {
  /// Name of person.
  required string name = 1;

  /// Age of person.
  required int32 age = 2;
}
</pre>
    </td>
    <td valign="top">
<pre lang="protobuf">
import "Person.proto";

/// Describes a pet.
message Pet {
    /// Type of animal.
    required string animal = 1;

    /// Owner of the pet.
    optional Person owner = 2;
}
</pre>
    </td>
  </tr>
</table>

using the custom Mustache template

<table>
  <tr><td><b>example.mustache</b></td></tr>
  <tr>
    <td>
<pre>
{{#files}}
File: {{file_name}}
{{#file_messages}}
  Message: {{message_name}}
  Description: {{message_description}}
  Fields:
  {{#message_fields}}
    {{field_name}}
      {{field_description}}
  {{/message_fields}}
{{/file_messages}}
{{/files}}
</pre>
    </td>
  </tr>
</table>

by running

    protoc --doc_out=example.mustache,example.txt:. Person.proto Pet.proto

will produce

<table>
<tr><td><b>example.txt</b></td></tr>
<tr>
<td>
<pre>
File: Person.proto
  Message: Person
  Description: Describes a person.
  Fields:
    name
      Name of person.
    age
      Age of person.
File: Pet.proto
  Message: Pet
  Description: Describes a pet.
  Fields:
    animal
      Type of animal.
    owner
      Owner of the pet.
</pre>
</td>
</tr>
</table>

in the current working directory.

See [examples/templates](https://github.com/estan/protoc-gen-doc/tree/master/examples/templates) for some user-contributed example templates, or have a look at the built-in templates in [templates](https://github.com/estan/protoc-gen-doc/tree/master/templates) for even bigger examples.

## Template Input Data Format

The custom Mustache template is instantiated with data having the following structure:

* `files`: Array of objects, each with the structure:
  * `file_name`: Name of processed file.
  * `file_description`: Description of processed file. <sup>[1](#descriptions)</sup>
  * `file_package`: Package of processed file, or an empty string.
  * `file_messages`: Array of objects, each with the structure:
    * `message_name`: Name of message.
    * `message_full_name`: Full name of message. <sup>[2](#full-long-name)</sup>
    * `message_long_name`: Long name of message. <sup>[2](#full-long-name)</sup>
    * `message_description`: Description of message. <sup>[1](#descriptions)</sup>
    * `message_fields`: Array of objects, each with the structure:
      * `field_name`: Name of field.
      * `field_description`: Description of field. <sup>[1](#descriptions)</sup>
      * `field_label`: Field label ("required", "optional" or "repeated").
      * `field_type`: Name of field type.
      * `field_full_type`: Full name of field type. <sup>[2](#full-long-name)</sup>
      * `field_long_type`: Long name of field type. <sup>[2](#full-long-name)</sup>
      * `field_default_value`: Default value of field, or an empty string. <sup>[3](#default-values)</sup>
    * `message_has_fields`: `true` if the message has 1 or more fields defined.
    * `message_has_extensions`: `true` if message has any nested extensions.
    * `message_extensions`: Array of objects, each with the structure:
      * `extension_name`: Name of extension.
      * `extension_full_name`: Full name of extension. <sup>[2](#full-long-name)</sup>
      * `extension_long_name`: Long name of extension. <sup>[2](#full-long-name)</sup>
      * `extension_description`: Description of extension. <sup>[1](#descriptions)</sup>
      * `extension_label`: Extension label ("optional" or "repeated").
      * `extension_type`: Name of extension type.
      * `extension_full_type`: Full name of extension type. <sup>[2](#full-long-name)</sup>
      * `extension_long_type`: Long name of extension type. <sup>[2](#full-long-name)</sup>
      * `extension_number`: Extension number.
      * `extension_default_value`: Default value of extension, or an empty string. <sup>[3](#default-values)</sup>
      * `extension_containing_type`: Name of extended type.
      * `extension_containing_full_type`: Full name of extended type. <sup>[2](#full-long-name)</sup>
      * `extension_containing_long_type`: Long name of extended type. <sup>[2](#full-long-name)</sup>
      * `extension_scope_type`: Name of extension scope type.
      * `extension_scope_full_type`: Full name of extension scope type. <sup>[2](#full-long-name)</sup>
      * `extension_scope_long_type`: Long name of extension scope type. <sup>[2](#full-long-name)</sup>
  * `file_enums`: Array of objects, each with the structure:
    * `enum_name`: Name of enumeration.
    * `enum_full_name`: Full name of enumeration. <sup>[2](#full-long-name)</sup>
    * `enum_long_name`: Long name of enumeration. <sup>[2](#full-long-name)</sup>
    * `enum_description`: Description of enumeration. <sup>[1](#descriptions)</sup>
    * `enum_values`: Array of objects, each with the structure:
      * `value_name`: Name of enumeration value.
      * `value_number`: Number of enumeration value.
      * `value_description`: Description of enumeration value. <sup>[1](#descriptions)</sup>
  * `file_has_extensions`: `true` if any extensions are defined at file scope.
  * `file_extensions`: Same as `message_extensions`, but no `extension_scope_*` fields.
  * `file_has_services`: `true` if any services are defined in the file.
  * `file_services`: Array of objects, each with the structure:
    * `service_name`: Name of service.
    * `service_full_name`: Full name of service. <sup>[2](#full-long-name)</sup>
    * `service_long_name`: Long name of service. <sup>[2](#full-long-name)</sup>
    * `service_description`: Description of service. <sup>[1](#descriptions)</sup>
    * `service_methods`: Array of objects, each with the structure:
      * `method_name`: Name of method.
      * `method_description`: Description of method. <sup>[1](#descriptions)</sup>
      * `method_request_type`: Name of method input type.
      * `method_request_full_type`: Full name of method input type. <sup>[2](#full-long-name)</sup>
      * `method_request_long_type`: Long name of method input type. <sup>[2](#full-long-name)</sup>
      * `method_response_type`: Name of method output type.
      * `method_response_full_type`: Full name of method output type. <sup>[2](#full-long-name)</sup>
      * `method_response_long_type`: Long name of method output type. <sup>[2](#full-long-name)</sup>
* `scalar_value_types`: Array of objects, each with the structure: <sup>[4](#scalar-value-types)</sup>
  * `scalar_value_proto_type`: Google Protocol Buffers type name (e.g. "sfixed64").
  * `scalar_value_cpp_type`: C++ type name (e.g. "int64").
  * `scalar_value_cs_type`: C# type name (e.g. "long").
  * `scalar_value_go_type`: Go type name (e.g. "int64").
  * `scalar_value_java_type`: Java type name (e.g. "long").
  * `scalar_value_php_type`: PHP type name (e.g. "integer/string").
  * `scalar_value_python_type`: Python type name (e.g. "int/long").
  * `scalar_value_ruby_type`: Ruby type name (e.g. "Bignum").
  * `scalar_value_notes`: Notes about this scalar value type.

<a name="descriptions"><sup>1</sup></a> Taken from the corresponding documentation comment. If the item is undocumented, the description is an empty string.

<a name="full-long-name"><sup>2</sup></a> `*_full_*` fields hold the dot separated full name, e.g. "baz.Bar.Foo" if `Foo` is nested in `Bar` in package `baz`. `*_long_*` fields hold the same, but with the package part omitted. If a type is scalar, the name, full name and long name are always the same (e.g. "int32").

<a name="default-values"><sup>3</sup></a> If of type `string`, the `*_default_value` field includes surrounding double quotes. If of type `bytes`, the default value is `0x` followed by a hex representation of the value. Only non-empty if a default value was explicitly specified in the `.proto` file.

<a name="scalar-value-types"><sup>4</sup></a> The `scalar_value_types` array is always the same and included for the convenience of template authors who may wish to present the available scalar value types as part of their documentation. Its content is taken from the table in the Google Protocol Buffers documentation.

### Array Order Guarantees

The `file_messages`, `file_enums`, `file_extensions` and `file_services` arrays are ordered alphabetically by `message_long_name`, `enum_long_name`, `extension_long_name` and `service_long_name`, respectively, while `message_fields`, `message_extensions`, `enum_values` and `service_methods` are in the same order as in the `.proto` file. No guarantee is given about the order of elements in other arrays.

## Available Mustache Lambdas

The tool also provides a couple of Mustache lambdas that can be useful if you're generating Markdown, HTML or DocBook:

| Lambda                  | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `{{#nobr}}...{{/nobr}}` | Strips LF and CRLF sequences.                                |
| `{{#p}}...{{/p}}`       | Wraps blank-line separated paragraphs in `<p>...</p>`.       |
| `{{#para}}...{{/para}}` | Wraps blank-line separated paragraphs in `<para>...</para>`. |