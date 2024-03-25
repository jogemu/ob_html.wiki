Just as tags are the foundation of HTML, the `function tag($tag, $inner='', ...$attr)` is the foundation of `ob_html`. Tags was used as a synonym for HTML/XML elements, which can be divided as follows:

<table>
<tr><th colspan="7">Element</th></tr>
<tr><th colspan="5">Opening tag</th><th></th><th>Closing tag</th></tr>
<tr><th></th><th>Element name</th><th></th><th>Attributes</th><th></th><th>Element content</th><th></th></tr>
<tr><td>&lt;</td><td>p</td><td> </td><td>id="paragraph"</td><td>&gt;</td><td>Lorem ipsum</td><td>&lt;/p&gt;</td></tr>
</table>

The implementation of `ob_html` [puts all attribute values in double quotes](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/HTML#attributes) and [void elements use self-closing tags](https://developer.mozilla.org/en-US/docs/Glossary/Void_element#self-closing_tags). The element name (`$tag`) and attribute names are not validated. Thus invalid names, HTML injection and JavaScript injection is possible.

Named attributes for the tag are passed via a [variable-length argument list](https://www.php.net/manual/en/functions.arguments.php#functions.variable-arg-list) into `$attr`. Unnamed attributes are not prevented, but are invalid. Because they are interpreted as values of attributes whose names start with a number, which is not a valid HTML attribute name.

The content is provided into `$inner`. It may be a [scalar](https://www.php.net/manual/en/function.is-scalar.php), a function or an array. Functions will be called with no parameters and their output buffer is surrounded by the tags. In PHP some strings and arrays are considered [callable](https://www.php.net/manual/de/function.is-callable.php). This is not the case for `ob_html`. Scalars are equivalent to a function that `echo`s the scalar. These steps will happen to every entry of an array that is not named. Named entries are added to `$attr`.