# Diction Declarative Data Elements
*generated: Fri Mar 27 09:01:02 PDT 2020*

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

- **ID**: <a href="#diction_element_data_element">diction-element/data-element</a>
- **Optional (Unqualified)**: [ <a href="#diction_element_required">diction-element/required</a>, <a href="#diction_element_required_un">diction-element/required-un</a>, <a href="#diction_element_optional">diction-element/optional</a>, <a href="#diction_element_optional_un">diction-element/optional-un</a>, <a href="#diction_element_meta">diction-element/meta</a>, <a href="#diction_element_min">diction-element/min</a>, <a href="#diction_element_max">diction-element/max</a>, <a href="#diction_element_vector_of">diction-element/vector-of</a>, <a href="#diction_element_set_of">diction-element/set-of</a>, <a href="#diction_element_poly_vector_of">diction-element/poly-vector-of</a>, <a href="#diction_element_enum">diction-element/enum</a>, <a href="#diction_element_tuple">diction-element/tuple</a>, <a href="#diction_element_regex_pattern">diction-element/regex-pattern</a>, <a href="#diction_element_regex">diction-element/regex</a> ]
- **Required (Unqualified)**: [ <a href="#diction_element_id">diction-element/id</a>, <a href="#diction_element_type">diction-element/type</a> ]
- **Type**: :document
- **Example**: (required and optional field(s))
```json
{
  "enum" : "kw",
  "id" : "element2",
  "max" : 5,
  "meta" : {
    "description" : "description99",
    "label" : "label2",
    "sensible-max" : 10,
    "sensible-min" : 10,
    "sensible-values" : [ null, "any-kw", "any" ],
    "tags" : [ "tag2", "tag3", "tag1" ]
  },
  "min" : 50,
  "optional" : "ns/twitter",
  "optional-un" : "linkedin",
  "poly-vector-of" : "string",
  "regex" : "\\d{7}",
  "regex-pattern" : "\\d{7}",
  "required" : "ns/id",
  "required-un" : "name",
  "set-of" : "text",
  "tuple" : "kw",
  "type" : "string",
  "vector-of" : "date"
}
```

<a name="diction_element_meta"></a>

### Diction Element / Meta

- **ID**: <a href="#diction_element_meta">diction-element/meta</a>
- **Optional (Unqualified)**: [ <a href="#diction_element_description">diction-element/description</a>, <a href="#diction_element_label">diction-element/label</a>, <a href="#diction_element_sensible_values">diction-element/sensible-values</a>, <a href="#diction_element_sensible_min">diction-element/sensible-min</a>, <a href="#diction_element_sensible_max">diction-element/sensible-max</a>, <a href="#diction_element_tags">diction-element/tags</a> ]
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :document
- **Example**: (required and optional field(s))
```json
{
  "description" : "description99",
  "label" : "label2",
  "sensible-max" : 5,
  "sensible-min" : 10,
  "sensible-values" : [ "any-kw", false, true ],
  "tags" : [ "tag5" ]
}
```

## Fields

<a name="diction_element_any"></a>

### Diction Element / Any

- **Meta**: 
  - **Sensible Values**: [ , 0, 1.2, "any", true, false, :any-kw ]
- **ID**: <a href="#diction_element_any">diction-element/any</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Type**: :any
- **Example**:
```json
0
```

<a name="diction_element_description"></a>

### Diction Element / Description

- **Meta**: 
  - **Sensible Values**: [ "description1", "description2", "description99" ]
- **ID**: <a href="#diction_element_description">diction-element/description</a>
- **Max**: 100
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :string
- **Example**:
```json
"description1"
```

<a name="diction_element_enum"></a>

### Diction Element / Enum

- **Meta**: 
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_enum">diction-element/enum</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:text
```

<a name="diction_element_field"></a>

### Diction Element / Field

- **Meta**: 
  - **Sensible Values**: [ :element1, :element2, :element99 ]
- **ID**: <a href="#diction_element_field">diction-element/field</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Type**: :keyword
- **Example**:
```json
:element2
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
```json
[:element99]
```

<a name="diction_element_id"></a>

### Diction Element / ID

- **Meta**: 
  - **Sensible Values**: [ :element1, :element2, :element99 ]
- **ID**: <a href="#diction_element_id">diction-element/id</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:element1
```

<a name="diction_element_label"></a>

### Diction Element / Label

- **Meta**: 
  - **Sensible Values**: [ "label1", "label2", "label99" ]
- **ID**: <a href="#diction_element_label">diction-element/label</a>
- **Max**: 100
- **Min**: 1
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :string
- **Example**:
```json
"label99"
```

<a name="diction_element_max"></a>

### Diction Element / Max

- **Meta**: 
  - **Sensible Values**: [ 5, 10, 50 ]
- **ID**: <a href="#diction_element_max">diction-element/max</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :integer
- **Example**:
```json
50
```

<a name="diction_element_min"></a>

### Diction Element / Min

- **Meta**: 
  - **Sensible Values**: [ 0, 1, 10, 50 ]
- **ID**: <a href="#diction_element_min">diction-element/min</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :integer
- **Example**:
```json
0
```

<a name="diction_element_optional"></a>

### Diction Element / Optional

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Sensible Values**: [ :ns/alt-phone, :ns/tags, :ns/twitter, :ns/linkedin ]
- **ID**: <a href="#diction_element_optional">diction-element/optional</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:
```json
:ns/tags
```

<a name="diction_element_optional_un"></a>

### Diction Element / Optional Un

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Sensible Values**: [ :alt-phone, :tags, :twitter, :linkedin ]
- **ID**: <a href="#diction_element_optional_un">diction-element/optional-un</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:
```json
:linkedin
```

<a name="diction_element_poly_vector_of"></a>

### Diction Element / Poly Vector Of

- **Meta**: 
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_poly_vector_of">diction-element/poly-vector-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:datetime
```

<a name="diction_element_regex"></a>

### Diction Element / Regex

- **Meta**: 
  - **Sensible Values**: [ \d{7} ]
- **ID**: <a href="#diction_element_regex">diction-element/regex</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :any
- **Example**:
```json
"\\d{7}"
```

<a name="diction_element_regex_pattern"></a>

### Diction Element / Regex Pattern

- **Meta**: 
  - **Sensible Values**: [ "\d{7}", "\d\s[abc]" ]
- **ID**: <a href="#diction_element_regex_pattern">diction-element/regex-pattern</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :string
- **Example**:
```json
"\\d{7}"
```

<a name="diction_element_required"></a>

### Diction Element / Required

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Sensible Values**: [ :ns/id, :ns/name, :ns/dob ]
- **ID**: <a href="#diction_element_required">diction-element/required</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:
```json
:ns/name
```

<a name="diction_element_required_un"></a>

### Diction Element / Required Un

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 6
  - **Sensible Values**: [ :id, :name, :dob ]
- **ID**: <a href="#diction_element_required_un">diction-element/required-un</a>
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_field">diction-element/field</a>
- **Example**:
```json
:dob
```

<a name="diction_element_sensible_max"></a>

### Diction Element / Sensible Max

- **Meta**: 
  - **Sensible Values**: [ 5, 10, 50 ]
- **ID**: <a href="#diction_element_sensible_max">diction-element/sensible-max</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :integer
- **Example**:
```json
50
```

<a name="diction_element_sensible_min"></a>

### Diction Element / Sensible Min

- **Meta**: 
  - **Sensible Values**: [ 0, 1, 10, 50 ]
- **ID**: <a href="#diction_element_sensible_min">diction-element/sensible-min</a>
- **Max**: 1000
- **Min**: 0
- **Parent ID**: :diction/string
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :integer
- **Example**:
```json
0
```

<a name="diction_element_sensible_value"></a>

### Diction Element / Sensible Value

- **Meta**: 
  - **Sensible Values**: [ , 0, 1.2, "any", true, false, :any-kw ]
- **ID**: <a href="#diction_element_sensible_value">diction-element/sensible-value</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: :diction/string
- **Type**: :any
- **Example**:
```json
0
```

<a name="diction_element_sensible_values"></a>

### Diction Element / Sensible Values

- **Meta**: 
  - **Sensible Min**: 1
  - **Sensible Max**: 4
- **ID**: <a href="#diction_element_sensible_values">diction-element/sensible-values</a>
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Type**: :vector
- **Vector Of**: <a href="#diction_element_sensible_value">diction-element/sensible-value</a>
- **Example**:
```json
["any" :any-kw true 0]
```

<a name="diction_element_set_of"></a>

### Diction Element / Set Of

- **Meta**: 
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_set_of">diction-element/set-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:double
```

<a name="diction_element_tag"></a>

### Diction Element / Tag

- **Meta**: 
  - **Description**: "Smart tag"
  - **Sensible Values**: [ "tag1", "tag2", "tag3", "tag4", "tag5", "tag6", "tag99" ]
- **ID**: <a href="#diction_element_tag">diction-element/tag</a>
- **Max**: 32
- **Min**: 1
- **Parent ID**: :diction/string
- **Type**: :string
- **Example**:
```json
"tag6"
```

<a name="diction_element_tags"></a>

### Diction Element / Tags

- **Meta**: 
  - **Description**: "Smart tags"
  - **Sensible Min**: 1
  - **Sensible Max**: 4
- **ID**: <a href="#diction_element_tags">diction-element/tags</a>
- **Max**: 100
- **Min**: 1
- **Referenced By**: [ <a href="#diction_element_meta">diction-element/meta</a> ]
- **Set Of**: <a href="#diction_element_tag">diction-element/tag</a>
- **Type**: :set
- **Example**:
```json
[ "tag5", "tag1", "tag6" ]
```

<a name="diction_element_tuple"></a>

### Diction Element / Tuple

- **Meta**: 
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_tuple">diction-element/tuple</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:int
```

<a name="diction_element_type"></a>

### Diction Element / Type

- **Meta**: 
  - **Sensible Values**: [ :double, :document, :map, :entity, :enum, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid, :vector, :list, :tuple, :poly-vector ]
- **ID**: <a href="#diction_element_type">diction-element/type</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:int
```

<a name="diction_element_vector_of"></a>

### Diction Element / Vector Of

- **Meta**: 
  - **Sensible Values**: [ :double, :float, :int, :integer, :joda, :date, :datetime, :keyword, :kw, :long, :text, :string, :uuid ]
- **ID**: <a href="#diction_element_vector_of">diction-element/vector-of</a>
- **Max**: 64
- **Min**: 1
- **Parent ID**: :diction/keyword
- **Referenced By**: [ <a href="#diction_element_data_element">diction-element/data-element</a> ]
- **Type**: :keyword
- **Example**:
```json
:float
```

