# CEL - Numeric Comparisons and Null Equality

# Summary

Introduce support for numeric comparisons as though on a continuous number line like Zeta SQL, and improve the type-inferences when working with JSON data.

Fix for [#210](https://github.com/google/cel-spec/issues/210) and [#211](https://github.com/google/cel-spec/issues/211)

<table>
  <tr>
   <td style="background-color: #f3f3f3">Author(s)
   </td>
   <td>Tristan Swadell
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Reviewer(s)
   </td>
   <td>Alfred Fuller, Matthais Blume 
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Status
   </td>
   <td>Draft | Ready for Review | <strong>Approved</strong>
   </td>
  </tr>
  <tr>
   <td style="background-color: #f3f3f3">Last-Modified
   </td>
   <td>2021-10-21
   </td>
  </tr>
</table>

## Overview

In CEL, equality (`_==_`) is declared as a parameterized function where the types from both sides must agree, e.g. `T == T → bool` for all types T. CEL forbids type-coercion as this is a common source of bugs where expressions such as `json.value == 1` might be trivially false or prone to type-coercion failures at runtime. Similarly mismatched expectations may also occur for numeric comparisons (&lt;, &lt;=, >=, >).

The strict type-signature ensures that most problematic expressions are caught during static analysis. The CEL runtimes enforce the same behavior as the type-checker, where comparing two values of differing types will result in a `no_matching_overload` error; thus, ensuring that parse-only expressions and type-checked expressions produce a consistent set of errors. However, when a type is dynamic the type-checker cannot infer whether the comparison is valid. In these cases the type-check is deferred until evaluation. Writing valid runtime expressions using dynamically typed and nullable typed data has proven to be a pain point.


### Goals

Provide equality and ordering comparisons aligned with the behavior of other C-like languages and Zeta SQL. Such improvements will ensure that operations on JSON and Protobuf wrapper values better match user expectations at runtime.

*   Ensure dynamically typed and nullable values are easy to use correctly with equality and comparison operations
*   Improve the semantic consistency between CEL and Zeta SQL
*   Propose solutions which minimize breaking changes to stored expressions

### Non-Goals

The following issues are out of scope for this proposal:

*   Standardize NaN handling
*   Address semantic inconsistencies between CEL and Proto equality
*   Ensure CEL's 64-bit float literals compare as expected to 32-bit float protobuf fields

## Proposal

### Numeric Comparison and Equality

1. Introduce comparison overloads (&lt;, &lt;=, >=, >) for all permutations of int, uint, and double.
2. Support numeric equality tests (==, !=) between all numeric types at runtime. 
3. Equality across types should be consistent with the expression !(x &lt; y || x > y). 

In Zeta SQL, numeric values are treated as though they exist on a continuous number line. This aligns nicely with user expectations where 1 &lt; 1.5 and 1 >= 1.0. Adding comparison overloads to CEL for these cases is trivial and requires no changes to the existing CEL type-checking behavior.

For better or worse, CEL's equality function is expressed as a parametric operation, meaning the types on both sides must agree. This catches a lot of potential errors, but means that custom overloads for numeric equality cannot be expressed without overhauling CEL's concept of equality as the custom definitions would collide with the parametric definition. At runtime, however, dynamic dispatch can be used to address this case correctly.

#### Test Cases

<table>
  <tr>
   <td style="background-color: #f3f3f3">CEL Expression
   </td>
   <td style="background-color: #f3f3f3">SQL
   </td>
   <td style="background-color: #f3f3f3">Current 
Eval
   </td>
   <td style="background-color: #f3f3f3">SQL
<p>
Eval
   </td>
   <td style="background-color: #f3f3f3">Proposed 
Eval
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Comparisons
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1.0 == 1</code>
   </td>
   <td style="background-color: null"><code>SELECT 1.0 == 1;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-1 != 1u</code>
   </td>
   <td style="background-color: null"><code>SELECT -1 != CAST(1 AS UINT64);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-1 != uint(-1)</code>
   </td>
   <td style="background-color: null"><code>SELECT -1 != CAST(-1 AS UINT64);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-1 != 18446744073709551615u</code>
   </td>
   <td style="background-color: null"><code>SELECT -1 != 18446744073709551615;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1 != 1u</code>
   </td>
   <td style="background-color: null"><code>SELECT 1 != CAST(1 AS UINT64);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1u > -2</code>
   </td>
   <td style="background-color: null"><code>SELECT CAST(1 AS UINT64) > -2</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>uint64max > -2</code>
   </td>
   <td style="background-color: null"><code>SELECT 18446744073709551615 > -2</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>int64Min &lt; 42u</code>
   </td>
   <td style="background-color: null"><code>SELECT -9223372036854775808 &lt; CAST(42 AS UINT64);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-0.0 == +0.0</code>
   </td>
   <td style="background-color: null">
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-0.0 > 0</code>
   </td>
   <td style="background-color: null"><code>SELECT -0.0 > 0;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-0.0 >= 0</code>
   </td>
   <td style="background-color: null"><code>SELECT -0.0 >= 0;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>-0.0 &lt; 0</code>
   </td>
   <td style="background-color: null"><code>SELECT -0.0 &lt; 0;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1u >= 0.5</code>
   </td>
   <td style="background-color: null"><code>SELECT CAST(1 AS UINT64) >= 0.5;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1.0 &lt;= 1</code>
   </td>
   <td style="background-color: null"><code>SELECT 1.0 &lt;= 1;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1.0 &lt; 1</code>
   </td>
   <td style="background-color: null"><code>SELECT 1.0 &lt; 1;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>pb.Any{payload: pb.FloatValue{value: 1.0}} == 1</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>pb.FloatValue{value: 1.33} == 1.33</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Set Membership
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1 in [1.0, 2.1]</code>
   </td>
   <td style="background-color: null"><code>SELECT 1 IN UNNEST([1.0, 2.1]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1.0 in [1, 2, 3.1]</code>
   </td>
   <td style="background-color: null"><code>SELECT 1.0 IN UNNEST([1, 2, 3.1]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1.0 in [1, 2, 3]</code>
   </td>
   <td style="background-color: null"><code>SELECT 1.0 IN UNNEST([1, 2, 3]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1 in [1.1, -2, 3.2]</code>
   </td>
   <td style="background-color: null"><code>SELECT 1 IN UNNEST([1.1, -2, -4.2]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>1 in [-4.2, "42"]</code>
   </td>
   <td style="background-color: null"><code>SELECT 1 IN UNNEST([-4.2, "42"]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>2u in {</code>
<p>
<code>  1:'hello', </code>
<p>
<code>  2:'world', </code>
<p>
<code>  3u:'!'</code>
<p>
<code>}</code>
   </td>
   <td style="background-color: null"><code>SELECT CAST(2 AS UINT64) IN (</code>
<p>
<code>SELECT key FROM UNNEST([</code>
<p>
<code>STRUCT(1 AS key, "hello" AS val),</code>
<p>
<code>STRUCT(2 AS key, "world" AS val),</code>
<p>
<code>STRUCT(CAST(3 AS UINT64) AS key, "!" AS val)</code>
<p>
<code>]));</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Access
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>{1: 'hello', 2: 'world'}[1.0]</code>
   </td>
   <td style="background-color: null"><code>SELECT val</code>
<p>
<code>FROM UNNEST([</code>
<p>
<code>STRUCT(1 AS key, "hello" AS val),</code>
<p>
<code>STRUCT(2 AS key, "world" AS val)</code>
<p>
<code>]) AS mapvals</code>
<p>
<code>WHERE mapvals.key = 1.0;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>hello</code>
   </td>
   <td style="background-color: null"><code>hello</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>{1: 'hello', 2: 'world'}[1.1]</code>
   </td>
   <td style="background-color: null"><code>SELECT val</code>
<p>
<code>FROM UNNEST([</code>
<p>
<code>STRUCT(1 AS key, "hello" AS val),</code>
<p>
<code>STRUCT(2 AS key, "world" AS val)</code>
<p>
<code>]) AS mapvals</code>
<p>
<code>WHERE mapvals.key = 1.1;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code><empty></code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>{1:'hello', </code>
<p>
<code> 2:'world', </code>
<p>
<code> 3:'!'}[3u]</code>
   </td>
   <td style="background-color: null"><code>SELECT val FROM UNNEST([</code>
<p>
<code>STRUCT(1 AS key, "hello" AS val),</code>
<p>
<code>STRUCT(2 AS key, "world" AS val),</code>
<p>
<code>STRUCT(3 AS key, "!" AS val)</code>
<p>
<code>]) AS mapvals</code>
<p>
<code>WHERE mapvals.key = CAST(3 AS UINT64);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>!</code>
   </td>
   <td style="background-color: null"><code>!</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>{1u: true, 2: false}[1.0]</code>
   </td>
   <td style="background-color: null"><code>SELECT val</code>
<p>
<code>FROM UNNEST([</code>
<p>
<code>STRUCT(CAST(1 AS UINT64) AS key, True AS val),</code>
<p>
<code>STRUCT(2 AS key, False AS val)</code>
<p>
<code>]) AS mapvals</code>
<p>
<code>WHERE mapvals.key = 1.0;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
</table>

### Heterogeneous Null

1. Permit the comparison of null to any other value at runtime.
2. Express equality as `type(a) == null_type && type(b) == null_type`
3. Express inequality as `type(a) != null_type || type(b) != null_type`

The expression `json.value != null` should also work as the user expects, meaning that the homogeneous equality constraint for CEL should be relaxed at runtime for numeric values and null values. This will also align with SQL's treatment of NULL as well, while also solving a usability issue for wrapper type values.

#### Test Cases

<table>
  <tr>
   <td style="background-color: #f3f3f3">CEL Expression
   </td>
   <td style="background-color: #f3f3f3">SQL
   </td>
   <td style="background-color: #f3f3f3">Current 
Eval
   </td>
   <td style="background-color: #f3f3f3">SQL
<p>
Eval
   </td>
   <td style="background-color: #f3f3f3">Proposed 
Eval
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Comparisons
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>0 == null</code>
   </td>
   <td style="background-color: null"><code>SELECT 0 IS NULL;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>"" == null</code>
   </td>
   <td style="background-color: null"><code>SELECT "" IS NULL;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>[] != null</code>
   </td>
   <td style="background-color: null"><code>SELECT [] IS NOT NULL;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>{} != null</code>
   </td>
   <td style="background-color: null"><code>SELECT STRUCT() IS NOT NULL;</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>Msg{}.string_value == null</code>
   </td>
   <td style="background-color: null"><code>SELECT string_value IS NULL FROM UNNEST([NEW Msg()]);</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>Msg{string_value: pb.StringValue{}} == null</code>
   </td>
   <td style="background-color: null"><code>SELECT string_value IS NULL FROM UNNEST([</code>
<p>
<code>NEW Msg(NEW google.protobuf.StringValue() as string_value)</code>
<p>
<code>]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>Msg{string_value: pb.StringValue{}} != null</code>
   </td>
   <td style="background-color: null"><code>SELECT string_value IS NOT NULL FROM UNNEST([</code>
<p>
<code>NEW Msg(NEW google.protobuf.StringValue() as string_value)</code>
<p>
<code>]);</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
   <td style="background-color: null"><code>TRUE</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Set Membership
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>null in [1, 2, 3]</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>???</code>
   </td>
   <td style="background-color: null"><code>FALSE</code>
   </td>
  </tr>
</table>

### JSON Type

1. Introduce a JSON type, as it is not accurate to refer to it as a DYN type.
2. The JSON type will decay to map&lt;string, JSON>, list&lt;JSON>, string, double, bool, and null.

Introducing a JSON type would provide higher fidelity type-inferences when working with dynamic data. Meaning that `json.value == 1` would rightly be flagged as an error prompting the user to more accurately write `json.value == 1.0` instead.  

Another caveat to consider is that not all JSON values will be provided via protobuf.Struct values, and so there are no guarantees that the parser used to generate the input will parse numeric values as floating point values. Some parsers treat a {"field": 1} on the wire as a request to generate a map(string, int). Having flexibility in the runtime to make comparisons and equality checks between all numeric types is important for papering over minor semantic differences of the libraries that CEL depends upon.

Support for a JSON type requires an update to the builtin union types supported by CEL's type-checkers. Currently, wrapper types are the only union type (primitive | null) supported by CEL. The mechanism exists, but needs to be generalized.  

**Note:** JSON comparisons will be both safer and easier to use correctly, but comparison of JSON values will not mirror user expectations for comparison of JSON values in JavaScript unless heterogeneous equality is supported at runtime.

#### Test Cases

<table>
  <tr>
   <td style="background-color: #f3f3f3">CEL Expression
   </td>
   <td style="background-color: #f3f3f3">Current 
Check
   </td>
   <td style="background-color: #f3f3f3">Proposed 
Check
   </td>
   <td style="background-color: #f3f3f3">Current Eval
   </td>
   <td style="background-color: #f3f3f3">Proposed Eval
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Comparisons
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value == 1</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(float|null)</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value != null</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(if null)</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(always)</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value == protobuf.Msg{}</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value &lt; 20</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(float)</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value >= "string"</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(string)</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(string)</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Set Membership
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>json.value in [1, 2, 3]</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(float|null)</code>
   </td>
  </tr>
  <tr>
   <td style="background-color: #cfe2f3">Access
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
   <td style="background-color: #cfe2f3">
   </td>
  </tr>
  <tr>
   <td style="background-color: null"><code>[1, 2, 3][json.value]</code>
   </td>
   <td style="background-color: null"><code>OK</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Error</code>
   </td>
   <td style="background-color: null"><code>Boolean 
(float)</code>
   </td>
  </tr>
</table>

### Alternative(s) Considered

#### Numeric Coercion

Zeta SQL may [coerce literals](https://g3doc.corp.google.com/storage/googlesql/g3doc/conversion_rules.md#literal-coercion) during static analysis time if it assists with overload resolution. Comparisons and equality checks between uint64 and int64 values are special-cased to ensure values are compared as if on a continuous number line. Signed and unsigned integers are promoted to doubles at analysis time if they are used in a comparison with a double value. 

Coercion improves type-agreement automatically. It is unlikely that someone will compare a floating point value with an integer literal, but if they do, the right thing just happens.  This is a great user experience and it optimizes some of the checks and conversions which might otherwise happen at runtime. That said, coercion is more of an optimization in the sense that the same behaviors could be achieved by other means. The complexity of type coercion and the possible bugs that could be introduced through it are riskier than the language council is willing to consider at this time.  

**Note:** Zeta SQL supports other literal coercions which are out of scope for this discussion, though notably coercion from STRING value to Duration or Timestamp would improve ease of use and static validation: request.time < "2021-01-01T12:34:56Z", request.time + "1h".

#### Heterogeneous Equality

Logically AND type equality with value equality at runtime: type(a) == type(b) && a == b. This is the simplest definition of equality and most consistently lines up with Leibnitz rule equality. However, maps and protobuf.Any values break this rule already as they require special equality treatment to meet user expectations. Considering special treatment for numeric values then is not so much of a stretch. 

At a future juncture we may consider heterogeneous equality, but the equality test will be significantly more complex than the simple rule stated above:

	is_numeric(a) && is_numeric(b) ? numeric_equals(a, b)  
        : is_proto(a) && is_proto(b) ? proto_equals(a, b) 
        : type(a) == type(b) && a == b

At present, the changes for numeric and null equality are compatible with the more complex heterogeneous equality rule stated above. 

**Note**: Given the nature of the changes under consideration, if the more complex form of heterogeneous equality were accepted, it would be reasonable to introduce this sooner rather than later in the runtimes. The only consideration is that proto_equals has not yet been consistently defined for CEL or Zeta SQL yet.

#### Remove Wrapper Type Support

There is a fair amount of complexity dedicated to the handling of protobuf wrapper types in the CEL type-checker, and they are part of the motivation for better runtime support of null. The Java-like unboxing to a scalar value or null also promotes the use of null within CEL outside of the context of JSON which is the only null that CEL understands.

However, for the following reasons removing wrapper type support is not under consideration at this time:

*   Does not remove the need for comparing JSON-values to null.
*   Breaking change for stored type-checked expressions and would require coordination to fix end-user expressions. 
*   Complicates the user experience slightly:  

	wrapper == "value" v. has(wrapper.value) && wrapper.value == &lt;scalar&gt;

Removing special handling for wrapper types may be a good idea, but its removal is orthogonal to fixing the JSON user experience.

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
   <td>
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>Alters type-check semantics
   </td>
   <td>✓
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Alters evaluation semantics
   </td>
   <td>✓
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Impacts evaluation performance
   </td>
   <td>
   </td>
   <td>✓
   </td>
  </tr>
  <tr>
   <td>Introduces new runtime function
   </td>
   <td>✓
   </td>
   <td>
   </td>
  </tr>
</table>

### Mitigations / Pre-Mortem

Heterogeneous null and numeric equality changes will change runtime semantics; however, they will convert error states to non-error states. This is generally regarded as safe. This feature will be introduced with a flag, and can be default enabled within a month.

Numeric comparisons will require additional runtime functions to be implemented in all stacks, followed by the addition of new function declarations in the CEL standard environment. The addition of the runtime functions should happen before the exposure of new function declarations in the type-checkers. The function declarations should be flag guarded with a long opt-in period before they are default enabled since many applications use different implementations of CEL in their data plane and control plane binaries.

JSON as a type will turn some successfully type-checked expressions into errors. This will surprise users even if their expressions are currently broken at runtime; however, if those errors are detected it means that the expressions are likely broken at runtime. Rollout of this as a standard may take a lot of customer interaction to fix broken expressions. Note, the expressions which are currently broken at runtime, may be fixed by the introduction of heterogeneous null and numeric equality changes. 