<h2>CEL - Optional Values</h2>

## Summary

Introduce first-class support for optional values within CEL to address the following use cases:



*   Conditionally provided variables to CEL expressions
*   Conditional field selections with support for alternative values upon absence
*   Conditionally set fields based on the presence of an optional value.

<table>
  <tr>
   <td style="background-color: #f3f3f3">Author(s)
   </td>
   <td>
   Tristan Swadell, Matthias Blume 
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Reviewer(s)
   </td>
   <td>
   Justin King, Jonathan Tatum
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Status
   </td>
   <td><strong>Approved</strong>
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Last-Modified
   </td>
   <td>
   2022-09-16
   </td>
  </tr>
</table>



## Overview

Currently, users have to write potentially deeply nested ternary operators using the `has` macro to determine whether a field is set, to obtain the value, and to return an alternative value. 

```
{ "int_value" : has(data.int_value) ? data.int_value : dyn(null) }
```

The expression above then has a further problem in that the 'null' return is intended to indicate an optional return value, but doing so requires the use of 'dyn' which obscures the type information from subsequent checks.

### Goals

*   Introduce a type-safe option for indicating an optional value.
*   Provide a simple UX for selecting among alternative values, including defaults.
*   Simplify the creation of map and message objects with optional field values.
*   Minimize syntactic changes as these are hard to version and flag-guard.


### Non-Goals

*   Provide an exact replica of what is exposed `java.util.Optional` or `absl::optional` implementations.
*   Provide the optimal syntactic experience for working with optional values


## Proposal

Introduce a new opaque type called `optional`, a small set of syntax changes, and namespaced functions for the instantiation of parameterized optional values:


<table>
  <tr>
   <td style="background-color: #f3f3f3" width="200"><strong>Syntax</strong>
   </td>
   <td style="background-color: #f3f3f3"><strong>Semantics</strong>
   </td>
  </tr>
  <tr>
   <td>msg.?field
   </td>
   <td>
Optionally select a field.<p>
<pre><code>// select semantics
has(msg.field) ? optional{msg.field} : optional.none()</code></pre>
   </td>
  </tr>
  <tr>
   <td>map[?key]
   </td>
   <td>
<pre><code>// map key semantics
key in map ? optional{map[key]} : optional.none()</code></pre>
   </td>
  </tr>
  <tr>
   <td>list[?index]
   </td>
   <td>
<pre><code>// list index semantics
index &gt;= 0 && index &lt; list.size() 
    ? optional{list[index]} : optional.none()</code></pre>
   </td>
  </tr>
  <tr>
   <td>Msg{ ?field: &lt;expr&gt; }
   </td>
   <td>
Optionally set a message field. Note, the <code>&lt;expr&gt;</code> must be of type <code>optional(T)</code> where T is the type of the field referenced.
<p>
To support the indication of an optional type on the field, a new boolean flag will be added to the CEL syntax.proto which marks the message entry as optional. 
<p>
<pre><code>// optional field set semantics pseudo-code.
&lt;expr&gt;.hasValue() ? Msg{field: &lt;expr&gt;} : Msg{}</code></pre>
  </td>
  </tr>
  <tr>
   <td>{?key: &lt;expr&gt;}
   </td>
   <td>
Optionally set a map key. The <code>&lt;expr&gt;</code> must be of the same type as the map's value type. If the map is a literal, then the expected value type is expected to be <code>optional(type(&lt;expr&gt;))</code>.
<p>
During literal construction when there are multiple value types, the map entry's value type is deferred to runtime. The mixed value types, even if some of those types are optional and some are not, will have a type of <code>map(&lt;keyType&gt;, dyn)</code> rather than <code>map(&lt;keyType&gt;, optional(dyn))</code>.
<p>
To support the indication of an optional type on the field, a new boolean flag will be added to the CEL syntax.proto which marks the struct (map/message) entry as optional. 
<p>
<pre><code>// optional key set semantics
&lt;expr&gt;.hasValue() ? {key: &lt;expr&gt;} : {}</code></pre>
   </td>
  </tr>
</table>


This proposal also recommends that support be added for chaining optional field selection and indexing where selection / indexing on an optional value produces another optional value. This means that the '?' is a viral choice that causes subsequent lookups to produce optional values as well. The intent here is to ensure that nested optional value checks, the common case, are succinct and easy to read:


<table>
  <tr>
   <td>The following will produce equivalent results:
<p>
<pre><code>msg.?map_field[key][0].subfield
msg.?map_field[?key][0].subfield
msg.?map_field[?key][?0].subfield
</code></pre>
</td>
   <td>Chained semantics:
<p>
<pre><code>has(msg.map_field) 
    && key in msg.map_field  
    && 0 < msg.map_field[key].size()  
    && has(msg.map_field[key].subfield)
    ? optional.of( 
        msg.map_field[key][0].subfield) 
    : optional.none())</code></pre>
   </td>
  </tr>
  <tr>
   <td colspan="2">Example usage<p>
<pre><code>msg.?map_field[key][0].subfield.orValue("hello world").size()</code></pre>
   </td>
  </tr>
</table>


Since the optional selection behavior should propagate from parent to child select/index expressions, an AST rewrite will be performed to convert from the standard selector/indexer to the optional selector/indexer if the parent expression is of optional type. The runtimes, where needed, will support dynamic dispatch using the appropriate selector/indexer when the object being selected from is optional as well; however, no explicit operator overloads will be added for handling optional values in the standard select (a.b) and index operators (map[value], list[index]).

The following functions are needed to support interoperability with the proposed operators and syntax changes:

<table>
  <tr>
   <td style="background-color: #f3f3f3"><strong>Global Function</strong>
   </td>
   <td style="background-color: #f3f3f3"><strong>Signature</strong>
   </td>
  </tr>
  <tr>
   <td>optional.of
   </td>
   <td>
If the input value is an error or unknown value, the input is returned as-is, otherwise create an optional value which wraps the input. 
<p>
<pre><code>// overload: optional_of_value
optional.of(T) -> optional(T)</code></pre>
   </td>
  </tr>
  <tr>
   <td>optional.ofNonZeroValue
   </td>
   <td>
The semantics of this function are identical to the <code>optional.of()</code>; however, if the input is a zero value or null, the result will be <code>optional.none()</code>.
<p>
The purpose of this function is to assist users who are working with literals where an empty literal value is intended to be treated equivalently to unset. In some instances when working with JSON data, a map key-value may be set to 'null' in order to indicate absence. Under normal circumstances, CEL would treat the zero value or 'null' as a present value rather than an absent one. 
<p>
Zero values include:<ul>
<li>Empty message, map, list, string, and bytes values
<li>Zero values for int, double, uint, duration, and timestamp
<li>The concrete 'null' and boolean 'false'</li></ul>
<p>
<pre><code>// overload: optional_ofNonZeroValue_value
optional.ofNonZeroValue(T) -> optional(T)</code></pre>
   </td>
  </tr>
  <tr>
   <td>optional.none
   </td>
   <td>
<pre><code>// overload: optional_none
optional.none() -> optional(T)</code></pre>
   </td>
  </tr>
  <tr>
   <td>_==_
   </td>
   <td>
The equality operator definition does not change with the introduction of optional, but at runtime the comparison of optional values would require that both optionals have a value and that the contained values are equal.
<p>
Optional values will use the standard definition of runtime heterogeneous equality, and will not automatically dereference when compared with non-optional values. This constraint may be relaxed in future revisions, but the use of optional values should increase the likelihood of a strong type-check signal, and there is presently no way to produce an optional value through an object traversal (unlike producing a dyn-typed float when an int is expected).
<p>
<pre><code>// operator: equals
optional(T) == optional(T) -> bool</code></pre>
   </td>
  </tr>
  <tr>
   <td>_.?_
   </td>
   <td>
It's not possible to represent the type change upon field selection as an operator signature; however, to differentiate between selection and optional field selection a new call will be introduced. The declaration of the signature would be:  <code>_.?_(dyn, string) -> dyn</code>
<p>
The new call makes it simpler to differentiate selection behaviors within parsed-only expressions, and can be handled in the same fashion as existing select expressions within the type-checker implementations.
<p>
<pre><code>// overload: optional_select_optional_field
optional(T).?field -> optional(type(T.field))</code></pre>
<p>
<pre><code>// overload: select_optional_field
T.?field -> optional(type(T.field))</code></pre>
   </td>
  </tr>
  <tr>
   <td>_[?_]
   </td>
   <td>
The new call makes it simpler to differentiate between optional indexing and the standard indexing behaviors. 
<p>
<pre><code>// overload: list_index_optional_int
list(T)[?int] -> optional(T)</code></pre>
<p>
<pre><code>// overload: optional_list_index_optional_int
optional(list(T))[?int] -> optional(T)</code></pre>
<p>
<pre><code>// overload: map_index_optional_value
map(K, V)[?K] -> optional(T)</code></pre>
<p>
<pre><code>// overload: optional_map_index_optional_value
optional(map(K, V))[?K] -> optional(V)</code></pre>
   </td>
  </tr>
</table>


The new `optional` values will also have the following member functions to assist with chained operations and testing whether the optional has a value:


<table>
  <tr>
   <td style="background-color: #f3f3f3"><strong>Member Function</strong>
   </td>
   <td style="background-color: #f3f3f3"><strong>Signature</strong>
   </td>
  </tr>
  <tr>
   <td>or
   </td>
   <td>
If the first optional <code>hasValue() == true</code>, then the second optional expression is not evaluated and the first optional returned. 
<p>
While this operator supports short-circuiting, it is still strict as this function is not commutative like the boolean <code>||</code> operator.
<p>
<pre><code>// overload: optional_or_optional
optional(T).or(optional(T)) -> optional(T)</code></pre>
   </td>
  </tr>
  <tr>
   <td>orValue
   </td>
   <td>
If the first optional <code>hasValue() == true</code>, then the optional.value() is returned, and the else branch is not evaluated; otherwise, the else value is returned. 
<p>
While this operator supports short-circuiting, it is still strict as this function is not commutative like the boolean || operator.
<p>
<pre><code>// overload: optional_orValue_value
optional(T).orValue(T) -> T</code></pre>
   </td>
  </tr>
  <tr>
   <td>value
   </td>
   <td>
Return the value held within the optional, or error if the optional <code>hasValue() == false</code>.
<p>
<pre><code>// overload: optional_value 
optional(T).value() -> T // error if none()</code></pre>
   </td>
  </tr>
  <tr>
   <td>hasValue
   </td>
   <td>
Return whether the optional has a value. 
<p>
<pre><code>// overload: optional_hasValue
optional(T).hasValue() -> bool</code></pre>
   </td>
  </tr>
</table>


With the methods proposed, the original CEL expression is simplified and provides a clear, strongly-typed `optional(int)` result type which also provides better assurances about the presence of the first UserID mentioned in the original expression:

```
{ ?"int_value" : data.?int_value }
```

The new functions make it possible to express whether a value is optional; however, they pose a different challenge when it comes to consuming optional values within message / map creation statements and in 'let'-style expressions which have been implemented in a few different contexts. The following macros will also be introduced to assist with conditionally adapting optional values:


<table>
  <tr>
   <td style="background-color: #f3f3f3"><strong>Macro</strong>
   </td>
   <td style="background-color: #f3f3f3"><strong>Signature</strong>
   </td>
  </tr>
  <tr>
   <td>optMap
   </td>
   <td>
<pre><code>optional(T).optMap(T var, T -> U) -> optional(U)</code></pre>
<p>
Here's an example of how optMap might be used to transform the value and express complex logic
<p>
<pre><code>optional.of(some.field.path)
    .optMap(value, value == x || value == y)</code></pre>
<p>
This macro is equivalent to the following:
<pre><code>(has(some.field.path)  
    ? [some.field.path].map(value,  
          optional.of(value == x || value == y))[0] 
    : optional.none())</code></pre>
   </td>
  </tr>
  <tr>
   <td>optFlatMap
   </td>
   <td>
<pre><code>optional(T).optFlatMap(T var, T -> optional(U)) -> optional(U)</code></pre>
<p>
As an example, the optFlatMap can be used to implement optional.ofNullable(). It's possible that similar expressions will need to be provided to ensure that derived expressions within pToken which produce optional values can be appropriately inspected and adapted to other optional values.
<p>
<pre><code>optional.of(msg.field[key])
    .optFlatMap(value, value == null
        ? optional.none()  
        : optional.of(value))</code></pre>
<p>
This macro is equivalent to the following: 
<pre><code>(has(msg.field[key])  
    ? [some.field.path].map(value, value == null  
        ? optional.none()  
        : optional.of(value))[0] 
    : optional.none())</code></pre>
   </td>
  </tr>
</table>


### Alternative(s) Considered

A strict implementation of `java.util.Optional` or `absl::optional` is not desired since it ties the CEL implementation to a single particular flavor of optional value. 

Note, if the `has()` macro were updated to expand index calls into 'index' in value, then `has()` would be more broadly useful than it is presently and the semantics more simply expressed as a series of nested has() calls over a field path.

As a potential further improvement in the common case, an operator such as ?? could be considered to simplify expressions such as `a.?b.orValue('hello world')` to `a.b ?? 'hello world'`. While this is more succinct, it's not clear how common users will need to leverage optional values. At present, there are a number of cases where the optional introduces optional field proto semantics where they had otherwise been lacking in CEL. With more experience and knowledge about the kinds of use cases this feature opens up, we will be able to better determine which changes will best serve CEL users.  


## Production Safety

<table>
  <tr>
   <td style="background-color: #f3f3f3">Concerns
   </td>
   <td style="background-color: #f3f3f3">Yes
   </td>
   <td style="background-color: #f3f3f3">No
   </td>
  </tr>
  <tr>
   <td>Alters AST representation
   </td>
   <td><strong>✓</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Alters type-check semantics
   </td>
   <td><strong>✓</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Alters evaluation semantics
   </td>
   <td><strong>✓</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Impacts evaluation performance
   </td>
   <td>
   </td>
   <td><strong>✓</strong>
   </td>
  </tr>
  <tr>
   <td>Introduces new runtime function
   </td>
   <td><strong>✓</strong>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Introduces syntax change
   </td>
   <td><strong>✓</strong>
   </td>
   <td>
   </td>
  </tr>
</table>



### Mitigations / Pre-Mortem

Feature flags will need to be introduced to manage exposing new functions and new syntax to existing CEL applications. However, all changes are forward compatible with previously compiled CEL expressions.

All stacks may initially support this feature by implementing the abstract "optional" type, functions, and macros. The bulk of the risk comes from the syntactic changes as they also have implications for type-checking and introduce new overloads for existing operators.
