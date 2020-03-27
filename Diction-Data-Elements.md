# Diction Declarative Data Elements
*generated: Fri Mar 27 09:51:22 PDT 2020*

## Document Index

- <a href="#diction_element_data_element">diction-element/data-element</a>
- <a href="#diction_element_meta">diction-element/meta</a>

## Field Index

- <a href="#diction_element_any">diction-element/any</a>
- <a href="#diction_element_description">diction-element/description</a>
- <a href="#diction_element_enum">diction-element/enum</a>
- <a href="#diction_element_field">diction-element/field</a>
- <a href="#diction_element_fields">diction-element/fields</a>
- <a href="#diction_element_id">diction-element/id</a>
- <a href="#diction_element_label">diction-element/label</a>
- <a href="#diction_element_max">diction-element/max</a>
- <a href="#diction_element_min">diction-element/min</a>
- <a href="#diction_element_optional">diction-element/optional</a>
- <a href="#diction_element_optional_un">diction-element/optional-un</a>
- <a href="#diction_element_poly_vector_of">diction-element/poly-vector-of</a>
- <a href="#diction_element_regex">diction-element/regex</a>
- <a href="#diction_element_regex_pattern">diction-element/regex-pattern</a>
- <a href="#diction_element_required">diction-element/required</a>
- <a href="#diction_element_required_un">diction-element/required-un</a>
- <a href="#diction_element_sensible_max">diction-element/sensible-max</a>
- <a href="#diction_element_sensible_min">diction-element/sensible-min</a>
- <a href="#diction_element_sensible_value">diction-element/sensible-value</a>
- <a href="#diction_element_sensible_values">diction-element/sensible-values</a>
- <a href="#diction_element_set_of">diction-element/set-of</a>
- <a href="#diction_element_tag">diction-element/tag</a>
- <a href="#diction_element_tags">diction-element/tags</a>
- <a href="#diction_element_tuple">diction-element/tuple</a>
- <a href="#diction_element_type">diction-element/type</a>
- <a href="#diction_element_vector_of">diction-element/vector-of</a>


## Documents

<a name="diction_element_data_element"></a>

### Diction Element / Data Element

- **Meta**: 
  - **Description**: "The declarative data element map used to register a data element."
- **ID**: <a href="#diction_element_data_element">diction-element/data-element</a>
- **Optional (Unqualified)**: [ <a href="#diction_element_required">diction-element/required</a>, <a href="#diction_element_required_un">diction-element/required-un</a>, <a href="#diction_element_optional">diction-element/optional</a>, <a href="#diction_element_optional_un">diction-element/optional-un</a>, <a href="#diction_element_meta">diction-element/meta</a>, <a href="#diction_element_min">diction-element/min</a>, <a href="#diction_element_max">diction-element/max</a>, <a href="#diction_element_vector_of">diction-element/vector-of</a>, <a href="#diction_element_set_of">diction-element/set-of</a>, <a href="#diction_element_poly_vector_of">diction-element/poly-vector-of</a>, <a href="#diction_element_enum">diction-element/enum</a>, <a href="#diction_element_tuple">diction-element/tuple</a>, <a href="#diction_element_regex_pattern">diction-element/regex-pattern</a>, <a href="#diction_element_regex">diction-element/regex</a> ]
- **Required (Unqualified)**: [ <a href="#diction_element_id">diction-element/id</a>, <a href="#diction_element_type">diction-element/type</a> ]
- **Type**: :document
- **Example**: (required and optional field(s))

  - **JSON**
```json
{
  "enum" : "integer",
  "id" : "element2",
  "max" : 5,
  "meta" : {
    "description" : "description99",
    "label" : "label2",
    "sensible-max" : 5,
    "sensible-min" : 0,
    "sensible-values" : [ false ],
    "tags" : [ "tag1", "tag99" ]
  },
  "min" : 0,
  "optional" : [ "ns/alt-phone", "ns/tags", "ns/twitter", "ns/linkedin" ],
  "optional-un" : [ "email", "alt-email", "address2" ],
  "poly-vector-of" : "double",
  "regex" : "\\d{7}",
  "regex-pattern" : "\\d{7}",
  "required" : [ "ns/id", "ns/name", "ns/dob" ],
  "required-un" : [ "id", "name", "dob" ],
  "set-of" : "date",
  "tuple" : "int",
  "type" : "poly-vector",
  "vector-of" : "float"
}
```
  - **Clojure**
```clojure
{:enum :integer,
 :id :element2,
 :max 5,
 :meta
 {:description "description99",
  :label "label2",
  :sensible-max 5,
  :sensible-min 0,
  :sensible-values [false],
  :tags #{"tag1" "tag99"}},
 :min 0,
 :optional [:ns/alt-phone :ns/tags :ns/twitter :ns/linkedin],
 :optional-un [:email :alt-email :address2],
 :poly-vector-of :double,
 :regex #"\d{7}",
 :regex-pattern "\\d{7}",
 :required [:ns/id :ns/name :ns/dob],
 :required-un [:id :name :dob],
 :set-of :date,
 :tuple :int,
 :type :poly-vector,
 :vector-of :float}

```

<a name="diction_element_meta"></a>

### Diction Element / Meta

- **Meta**: 
  - **Description**: "Metadata of the element with important hints and settings."
- **ID**: <a href="#diction_element_meta">diction-element/meta</a>
- **Optional (Unqualified)**: [ <a href="#diction_element_description">diction-element/description</a>, <a href="#diction_element_label">diction-element/label</a>, <a href="#diction_element_sensible_values">diction-element/sensible-values</a>, <a href="#diction_element_sensible_min">diction-element/sensible-min</a>, <a href="#diction_element_sensible_max">diction-element/sensible-max</a>, <a href="#diction_element_tags">diction-element/tags</a> ]
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :document
- **Example**: (required and optional field(s))

  - **JSON**
```json
{
  "description" : "description99",
  "label" : "label99",
  "sensible-max" : 10,
  "sensible-min" : 50,
  "sensible-values" : [ null, true ],
  "tags" : [ "tag2" ]
}
```
  - **Clojure**
```clojure
{:description "description99",
 :label "label99",
 :sensible-max 10,
 :sensible-min 50,
 :sensible-values [nil true],
 :tags #{"tag2"}}

```

## Fields

<a name="diction_element_any"></a>

### Diction Element / Any

- **Meta**: 
  - **Description**: "Any element type.  Used for supporting unknown types."
  - **Sensible Values**: [ , 0, 1.2, "any", true, false, :any-kw ]
- **ID**: <a href="#diction_element_any">diction-element/any</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Type**: :any
- **Example**:

  - **JSON**
```json
null
```
  - **Clojure**
```clojure
nil

```

<a name="diction_element_description"></a>

### Diction Element / Description

- **Meta**: 
  - **Description**: "Description of element."
  - **Sensible Values**: [ "description1", "description2", "description99" ]
- **ID**: <a href="#diction_element_description">diction-element/description</a>
- **Max**: 100
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :string
- **Example**:

  - **JSON**
```json
"description2"
```
  - **Clojure**
```clojure
"description2"

```

<a name="diction_element_enum"></a>

### Diction Element / Enum

- **Meta**: 
  - **Description**: "An enumerated data element, meaning only explicit list of values allowed."
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_enum">diction-element/enum</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"uuid"
```
  - **Clojure**
```clojure
:uuid

```

<a name="diction_element_field"></a>

### Diction Element / Field

- **Meta**: 
  - **Description**: "The data element id."
  - **Sensible Values**: [ :element1, :element2, :element99 ]
- **ID**: <a href="#diction_element_field">diction-element/field</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"element1"
```
  - **Clojure**
```clojure
:element1

```

<a name="diction_element_fields"></a>

### Diction Element / Fields

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
- **ID**: <a href="#diction_element_fields">diction-element/fields</a>
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:

  - **JSON**
```json
[ "element2", "element1", "element2" ]
```
  - **Clojure**
```clojure
[:element2 :element1 :element2]

```

<a name="diction_element_id"></a>

### Diction Element / ID

- **Meta**: 
  - **Description**: "The data element id."
  - **Sensible Values**: [ :element1, :element2, :element99 ]
- **ID**: <a href="#diction_element_id">diction-element/id</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"element1"
```
  - **Clojure**
```clojure
:element1

```

<a name="diction_element_label"></a>

### Diction Element / Label

- **Meta**: 
  - **Description**: "Label of an element."
  - **Sensible Values**: [ "label1", "label2", "label99" ]
- **ID**: <a href="#diction_element_label">diction-element/label</a>
- **Max**: 100
- **Min**: 1
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :string
- **Example**:

  - **JSON**
```json
"label99"
```
  - **Clojure**
```clojure
"label99"

```

<a name="diction_element_max"></a>

### Diction Element / Max

- **Meta**: 
  - **Description**: "The maximum length or value of a field."
  - **Sensible Values**: [ 5, 10, 50 ]
- **ID**: <a href="#diction_element_max">diction-element/max</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :integer
- **Example**:

  - **JSON**
```json
50
```
  - **Clojure**
```clojure
50

```

<a name="diction_element_min"></a>

### Diction Element / Min

- **Meta**: 
  - **Description**: "The minimum length or value of a field."
  - **Sensible Values**: [ 0, 1, 10, 50 ]
- **ID**: <a href="#diction_element_min">diction-element/min</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :integer
- **Example**:

  - **JSON**
```json
1
```
  - **Clojure**
```clojure
1

```

<a name="diction_element_optional"></a>

### Diction Element / Optional

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Description**: "Optional qualified elements (namespaced ids) for a document/entity."
  - **Sensible Values**: [ [:ns/alt-phone :ns/tags :ns/twitter :ns/linkedin], [:ns/email :ns/alt-email :ns/address2] ]
- **ID**: <a href="#diction_element_optional">diction-element/optional</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:

  - **JSON**
```json
[ "ns/alt-phone", "ns/tags", "ns/twitter", "ns/linkedin" ]
```
  - **Clojure**
```clojure
[:ns/alt-phone :ns/tags :ns/twitter :ns/linkedin]

```

<a name="diction_element_optional_un"></a>

### Diction Element / Optional Un

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Description**: "Optional unqualified elements (un-dnamespaced ids) for a document/entity."
  - **Sensible Values**: [ [:alt-phone :tags :twitter :linkedin], [:email :alt-email :address2] ]
- **ID**: <a href="#diction_element_optional_un">diction-element/optional-un</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:

  - **JSON**
```json
[ "email", "alt-email", "address2" ]
```
  - **Clojure**
```clojure
[:email :alt-email :address2]

```

<a name="diction_element_poly_vector_of"></a>

### Diction Element / Poly Vector Of

- **Meta**: 
  - **Description**: "A vector/list data element of one or more types."
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_poly_vector_of">diction-element/poly-vector-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"text"
```
  - **Clojure**
```clojure
:text

```

<a name="diction_element_regex"></a>

### Diction Element / Regex

- **Meta**: 
  - **Description**: "Regular expression as a Pattern object."
  - **Sensible Values**: [ \d{7} ]
- **ID**: <a href="#diction_element_regex">diction-element/regex</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :any
- **Example**:

  - **JSON**
```json
"\\d{7}"
```
  - **Clojure**
```clojure
#"\d{7}"

```

<a name="diction_element_regex_pattern"></a>

### Diction Element / Regex Pattern

- **Meta**: 
  - **Description**: "Regular expression pattern as a string."
  - **Sensible Values**: [ "\d{7}", "\d\s[abc]" ]
- **ID**: <a href="#diction_element_regex_pattern">diction-element/regex-pattern</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :string
- **Example**:

  - **JSON**
```json
"\\d\\s[abc]"
```
  - **Clojure**
```clojure
"\\d\\s[abc]"

```

<a name="diction_element_required"></a>

### Diction Element / Required

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Description**: "Required qualified elements (namespaced ids) for a document/entity."
  - **Sensible Values**: [ [:ns/id :ns/name :ns/dob], [:ns/id :ns/label :ns/active] ]
- **ID**: <a href="#diction_element_required">diction-element/required</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:

  - **JSON**
```json
[ "ns/id", "ns/name", "ns/dob" ]
```
  - **Clojure**
```clojure
[:ns/id :ns/name :ns/dob]

```

<a name="diction_element_required_un"></a>

### Diction Element / Required Un

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Description**: "Required unqualified elements (un-namespaced ids) for a document/entity."
  - **Sensible Values**: [ [:id :name :dob], [:id :label :active] ]
- **ID**: <a href="#diction_element_required_un">diction-element/required-un</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:

  - **JSON**
```json
[ "id", "name", "dob" ]
```
  - **Clojure**
```clojure
[:id :name :dob]

```

<a name="diction_element_sensible_max"></a>

### Diction Element / Sensible Max

- **Meta**: 
  - **Description**: "The maximum length or value of a sensible field."
  - **Sensible Values**: [ 5, 10, 50 ]
- **ID**: <a href="#diction_element_sensible_max">diction-element/sensible-max</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :integer
- **Example**:

  - **JSON**
```json
10
```
  - **Clojure**
```clojure
10

```

<a name="diction_element_sensible_min"></a>

### Diction Element / Sensible Min

- **Meta**: 
  - **Description**: "The minimum length or value of a sensible field."
  - **Sensible Values**: [ 0, 1, 10, 50 ]
- **ID**: <a href="#diction_element_sensible_min">diction-element/sensible-min</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :integer
- **Example**:

  - **JSON**
```json
1
```
  - **Clojure**
```clojure
1

```

<a name="diction_element_sensible_value"></a>

### Diction Element / Sensible Value

- **Meta**: 
  - **Description**: "Sensible value used for generated, human-readable documentation of the element."
  - **Sensible Values**: [ , 0, 1.2, "any", true, false, :any-kw ]
- **ID**: <a href="#diction_element_sensible_value">diction-element/sensible-value</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Type**: :any
- **Example**:

  - **JSON**
```json
1.2
```
  - **Clojure**
```clojure
1.2

```

<a name="diction_element_sensible_values"></a>

### Diction Element / Sensible Values

- **Meta**: 
  - **Description**: "Sensible values of the data element for generated, human-readable documentation."
  - **Sensible Min**: 1
  - **Sensible Max**: 4
- **ID**: <a href="#diction_element_sensible_values">diction-element/sensible-values</a>
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_sensible_value">diction-element/sensible-value</a>
- **Example**:

  - **JSON**
```json
[ "any-kw", false, true ]
```
  - **Clojure**
```clojure
[:any-kw false true]

```

<a name="diction_element_set_of"></a>

### Diction Element / Set Of

- **Meta**: 
  - **Description**: "A set data element (with no duplicated) of a single type."
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_set_of">diction-element/set-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"text"
```
  - **Clojure**
```clojure
:text

```

<a name="diction_element_tag"></a>

### Diction Element / Tag

- **Meta**: 
  - **Description**: "A textual tag element."
  - **Sensible Values**: [ "tag1", "tag2", "tag3", "tag4", "tag5", "tag6", "tag99" ]
- **ID**: <a href="#diction_element_tag">diction-element/tag</a>
- **Max**: 32
- **Min**: 1
- **Parent ID**: :diction/string
- **Type**: :string
- **Example**:

  - **JSON**
```json
"tag5"
```
  - **Clojure**
```clojure
"tag5"

```

<a name="diction_element_tags"></a>

### Diction Element / Tags

- **Meta**: 
  - **Description**: "A list of tags element."
  - **Sensible Min**: 1
  - **Sensible Max**: 4
- **ID**: <a href="#diction_element_tags">diction-element/tags</a>
- **Max**: 100
- **Min**: 1
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Set Of**: <a href="#diction_element_tag">diction-element/tag</a>
- **Type**: :set
- **Example**:

  - **JSON**
```json
[ "tag2", "tag6", "tag99" ]
```
  - **Clojure**
```clojure
#{"tag2" "tag6" "tag99"}

```

<a name="diction_element_tuple"></a>

### Diction Element / Tuple

- **Meta**: 
  - **Description**: "A tuple (list) of a single type."
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_tuple">diction-element/tuple</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"date"
```
  - **Clojure**
```clojure
:date

```

<a name="diction_element_type"></a>

### Diction Element / Type

- **Meta**: 
  - **Description**: "The data element type (e.g. `:string` or `:double`)."
  - **Sensible Values**: [ :double, :document, :map, :entity, :enum, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid, :vector, :list, :tuple, :poly-vector ]
- **ID**: <a href="#diction_element_type">diction-element/type</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"double"
```
  - **Clojure**
```clojure
:double

```

<a name="diction_element_vector_of"></a>

### Diction Element / Vector Of

- **Meta**: 
  - **Description**: "A vector/list data element of single type."
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_vector_of">diction-element/vector-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:

  - **JSON**
```json
"text"
```
  - **Clojure**
```clojure
:text

```

