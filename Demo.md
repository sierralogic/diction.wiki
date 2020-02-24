# Cylophones
*generated: Mon Feb 24 15:51:58 PST 2020*

## Document Index

- <a href="#additional_charge">additional_charge</a>
- <a href="#area">area</a>
- <a href="#item">item</a>
- <a href="#region">region</a>
- <a href="#service_area">service_area</a>
- <a href="#vendor">vendor</a>
- <a href="#item_vendor">item/vendor</a> (Vendor (internal to Item))

## Field Index

- <a href="#_id">_id</a>
- <a href="#active">active</a>
- <a href="#additional_charges">additional_charges</a>
- <a href="#address">address</a>
- <a href="#address2">address2</a>
- <a href="#amount">amount</a>
- <a href="#categories">categories</a>
- <a href="#category">category</a>
- <a href="#charge_id">charge_id</a>
- <a href="#charge_type">charge_type</a>
- <a href="#charge_unit">charge_unit</a>
- <a href="#city">city</a>
- <a href="#contact">contact</a>
- <a href="#country">country</a>
- <a href="#description">description</a>
- <a href="#ein">ein</a>
- <a href="#email">email</a>
- <a href="#image_id">image_id</a>
- <a href="#image_ids">image_ids</a>
- <a href="#label">label</a>
- <a href="#latitude">latitude</a>
- <a href="#long_lat">long-lat</a>
- <a href="#long_lats">long-lats</a>
- <a href="#longitude">longitude</a>
- <a href="#metro">metro</a>
- <a href="#metros">metros</a>
- <a href="#moid">moid</a>
- <a href="#phone">phone</a>
- <a href="#state">state</a>
- <a href="#subcategory">subcategory</a>
- <a href="#tag">tag</a>
- <a href="#tags">tags</a>
- <a href="#tax_id">tax_id</a>
- <a href="#unit_cost">unit_cost</a>
- <a href="#unit_cost_basis">unit_cost_basis</a>
- <a href="#use_type">use_type</a>
- <a href="#visible_on_listing">visible_on_listing</a>
- <a href="#zip">zip</a>
- <a href="#geo_coordinates">geo/coordinates</a>
- <a href="#geo_polygon">geo/polygon</a>
- <a href="#geo_type">geo/type</a>
- <a href="#item_vendors">item/vendors</a>
- <a href="#ref_region">ref/region</a>
- <a href="#ref_regions">ref/regions</a>
- <a href="#ref_vendor">ref/vendor</a>
- <a href="#ref_vendors">ref/vendors</a>
- <a href="#vendor_name">vendor/name</a>


## Documents

<a name="additional_charge"></a>

### Additional Charge

- **Meta**: 
  - **Description**: "Additional charge"
- **ID**: <a href="#additional_charge">additional_charge</a>
- **Required (Unqualified)**: [ <a href="#label">label</a>, <a href="#amount">amount</a>, <a href="#charge_type">charge_type</a>, <a href="#charge_unit">charge_unit</a>, <a href="#charge_id">charge_id</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "amount" : 99.32,
  "charge_id" : "01cab4f6cb832bc999937d4e",
  "charge_type" : "fee",
  "charge_unit" : "$",
  "label" : "Label1"
}
```

<a name="area"></a>

### Area

- **Meta**: 
  - **Description**: "Geo JSON area"
- **ID**: <a href="#area">area</a>
- **Referenced By**: [ <a href="#region">region</a> ]
- **Required (Unqualified)**: [ <a href="#geo_type">geo/type</a>, <a href="#geo_coordinates">geo/coordinates</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "coordinates" : [ [ [ [ 156.419868920127, 66.72679675364486 ] ] ] ],
  "type" : "Multipolygon"
}
```

<a name="item"></a>

### Item

- **Meta**: 
  - **Description**: "Inventory item"
- **ID**: <a href="#item">item</a>
- **Optional (Unqualified)**: [ <a href="#categories">categories</a>, <a href="#image_ids">image_ids</a>, <a href="#additional_charges">additional_charges</a>, <a href="#metro">metro</a>, <a href="#use_type">use_type</a>, <a href="#tags">tags</a>, <a href="#ref_regions">ref/regions</a>, <a href="#item_vendors">item/vendors</a> ]
- **Required (Unqualified)**: [ <a href="#_id">_id</a>, <a href="#label">label</a>, <a href="#category">category</a>, <a href="#subcategory">subcategory</a>, <a href="#active">active</a>, <a href="#visible_on_listing">visible_on_listing</a>, <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "_id" : "83822a6363a9591fbe0e3dbf",
  "active" : false,
  "additional_charges" : [ {
    "amount" : 43.23,
    "charge_id" : "7256ac46b0cd9e8282f7a0c6",
    "charge_type" : "tax",
    "charge_unit" : "%",
    "label" : "Label2"
  }, {
    "amount" : 99.32,
    "charge_id" : "14674021534131762a043810",
    "charge_type" : "fee",
    "charge_unit" : "%",
    "label" : "Label 99"
  }, {
    "amount" : 1.23,
    "charge_id" : "7f292b6d5ce52ba33902a7ea",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label1"
  } ],
  "categories" : [ "Lunch", "Breakfast", "Lunch" ],
  "category" : "Dinner",
  "image_ids" : [ "g_RaF", "EfyjSEkI", "L5qM", "KAjnZ", "MviFv", "AmtO+", "R cB-do", "zRTM", "A4tz1V1I", "wbRQ", "-ujY", "TVoyfHz", "P-lEY5_" ],
  "label" : "Label 99",
  "metro" : "LAMetro",
  "regions" : [ "af416a26ffc97095ae0ac2ee" ],
  "subcategory" : "Subcat2",
  "tags" : [ "tag2", "tag4" ],
  "unit_cost" : 32.32,
  "unit_cost_basis" : "per_person",
  "use_type" : "Event",
  "vendors" : [ {
    "additional_charges" : [ {
      "amount" : 1.23,
      "charge_id" : "c2ac7909d37f70af307b23de",
      "charge_type" : "tax",
      "charge_unit" : "$",
      "label" : "Label 99"
    }, {
      "amount" : 99.32,
      "charge_id" : "486148e21d274f704e635196",
      "charge_type" : "fee",
      "charge_unit" : "$",
      "label" : "Label 99"
    } ],
    "region" : "454320b58a481dac08179b3e",
    "unit_cost" : 32.32,
    "unit_cost_basis" : "per_person",
    "vendor" : "45a642e61ef1f0e5d4e38c92"
  }, {
    "additional_charges" : [ {
      "amount" : 43.23,
      "charge_id" : "7a8bb275cada2d003cca78e1",
      "charge_type" : "fee",
      "charge_unit" : "%",
      "label" : "Label2"
    }, {
      "amount" : 43.23,
      "charge_id" : "2aa788117b0848bbbefe9a03",
      "charge_type" : "fee",
      "charge_unit" : "%",
      "label" : "Label1"
    } ],
    "region" : "a2bc1aa028a494784d818f13",
    "unit_cost" : 1.23,
    "unit_cost_basis" : "per_person",
    "vendor" : "2f67a5b5025f2eaa780a90b4"
  } ],
  "visible_on_listing" : false
}
```

<a name="region"></a>

### Region

- **Meta**: 
  - **Description**: "Region with geo JSON polygon"
- **ID**: <a href="#region">region</a>
- **Optional (Unqualified)**: [ <a href="#tags">tags</a> ]
- **Required (Unqualified)**: [ <a href="#_id">_id</a>, <a href="#label">label</a>, <a href="#active">active</a>, <a href="#area">area</a>, <a href="#metro">metro</a>, <a href="#description">description</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "_id" : "9502c6ee8dcbb6398747454a",
  "active" : false,
  "area" : {
    "coordinates" : [ [ [ [ -36.86707875471174, -24.271183768636334 ] ], [ [ 11.769876874825627, 69.52675212307241 ] ], [ [ -99.55487586163758, -81.88310180304629 ] ] ] ],
    "type" : "Multipolygon"
  },
  "description" : "Another description",
  "label" : "Label1",
  "metro" : "LAMetro",
  "tags" : [ "tag2" ]
}
```

<a name="service_area"></a>

### Service Area

- **Meta**: 
  - **Description**: "Service area as geo JSON polygon"
- **ID**: <a href="#service_area">service_area</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Required (Unqualified)**: [ <a href="#geo_type">geo/type</a>, <a href="#geo_coordinates">geo/coordinates</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "coordinates" : [ [ [ [ 38.219100914484784, 15.42099457931235 ] ], [ [ -46.41128473416964, -25.395030069007518 ] ] ] ],
  "type" : "Multipolygon"
}
```

<a name="vendor"></a>

### Vendor

- **Meta**: 
  - **Description**: "Vendors information"
- **ID**: <a href="#vendor">vendor</a>
- **Optional (Unqualified)**: [ <a href="#address2">address2</a>, <a href="#service_area">service_area</a>, <a href="#country">country</a>, <a href="#metros">metros</a>, <a href="#tax_id">tax_id</a> ]
- **Required (Unqualified)**: [ <a href="#_id">_id</a>, <a href="#vendor_name">vendor/name</a>, <a href="#active">active</a>, <a href="#description">description</a>, <a href="#contact">contact</a>, <a href="#address">address</a>, <a href="#city">city</a>, <a href="#state">state</a>, <a href="#zip">zip</a>, <a href="#email">email</a>, <a href="#phone">phone</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "_id" : "abd888fbdc7780b43cbd5ada",
  "active" : false,
  "address" : "245 West 52nd",
  "address2" : "Unit 101",
  "city" : "San Francisco",
  "contact" : "Jane Doe",
  "country" : "MX",
  "description" : "This is descriptive",
  "email" : "jane@acme.org",
  "metros" : [ "LAMetro" ],
  "name" : "Acme Hospitality",
  "phone" : "(555) 555-1212",
  "service_area" : {
    "coordinates" : [ [ [ [ 6.97510445016664, 35.88294800494087 ] ] ] ],
    "type" : "Multipolygon"
  },
  "state" : "TX",
  "tax_id" : "81-5836038",
  "zip" : "49372"
}
```

<a name="item_vendor"></a>

### Item/vendor

- **Meta**: 
  - **Label**: "Vendor (internal to Item)"
  - **Description**: "Vendor ID"
- **ID**: <a href="#item_vendor">item/vendor</a>
- **Optional (Unqualified)**: [ <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a>, <a href="#additional_charges">additional_charges</a> ]
- **Required (Unqualified)**: [ <a href="#ref_vendor">ref/vendor</a>, <a href="#ref_region">ref/region</a> ]
- **Type**: document
- **Example**: (required and optional field(s))
```json
{
  "additional_charges" : [ {
    "amount" : 43.23,
    "charge_id" : "42544c43efdcc0ef69366376",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label1"
  }, {
    "amount" : 99.32,
    "charge_id" : "f4df12f48f690346abb1cc8d",
    "charge_type" : "fee",
    "charge_unit" : "$",
    "label" : "Label2"
  } ],
  "region" : "d54f736e513a79ba26aaf0ce",
  "unit_cost" : 1.23,
  "unit_cost_basis" : "per_unit",
  "vendor" : "c0e04ddc0b68f0f0cd80d406"
}
```

## Fields

<a name="_id"></a>

### ID

- **Meta**: 
  - **Description**: "MongoDB identifier"
- **Chars**: "abcdef0123456789"
- **ID**: <a href="#_id">_id</a>
- **Max**: 24
- **Min**: 24
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: string
- **Example**:
```json
"c0aa2deb4252042e26293234"
```

<a name="active"></a>

### Active

- **Meta**: 
  - **Description**: "Active flag (true/false)"
- **ID**: <a href="#active">active</a>
- **Parent ID**: diction/boolean
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: boolean
- **Example**:
```json
false
```

<a name="additional_charges"></a>

### Additional Charges

- **Meta**: 
  - **Description**: "Additional charges"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#additional_charges">additional_charges</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: vector
- **Vector Of**: <a href="#additional_charge">additional_charge</a>
- **Example**:
```json
[ {
  "amount" : 99.32,
  "charge_id" : "d9c60df58d91f6e8c8cc03a9",
  "charge_type" : "tax",
  "charge_unit" : "%",
  "label" : "Label 99"
} ]
```

<a name="address"></a>

### Address

- **Meta**: 
  - **Description**: "Street address"
  - **Sensible Values**: [ "123 Main Street", "245 West 52nd", "1A Unicorn Way" ]
- **ID**: <a href="#address">address</a>
- **Max**: 64
- **Min**: 5
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"245 West 52nd"
```

<a name="address2"></a>

### Address2

- **Meta**: 
  - **Description**: "Optional address line (used for units/numbers)"
  - **Sensible Values**: [ "Unit 101", "Suite 2A", "#42" ]
- **ID**: <a href="#address2">address2</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"Suite 2A"
```

<a name="amount"></a>

### Amount

- **Meta**: 
  - **Description**: "Amount in currency"
  - **Sensible Values**: [ 1.23, 43.23, 99.32 ]
- **ID**: <a href="#amount">amount</a>
- **Parent ID**: diction/double
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: double
- **Example**:
```json
43.23
```

<a name="categories"></a>

### Categories

- **Meta**: 
  - **Description**: "Categories"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#categories">categories</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector
- **Vector Of**: <a href="#category">category</a>
- **Example**:
```json
[ "Photography" ]
```

<a name="category"></a>

### Category

- **Meta**: 
  - **Description**: "Category"
  - **Sensible Values**: [ "Photography", "Lunch", "Dinner", "Snack", "Breakfast" ]
- **ID**: <a href="#category">category</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: string
- **Example**:
```json
"Lunch"
```

<a name="charge_id"></a>

### Charge ID

- **Meta**: 
  - **Description**: "Charge Identifier"
- **Chars**: "abcdef0123456789"
- **ID**: <a href="#charge_id">charge_id</a>
- **Max**: 24
- **Min**: 24
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: string
- **Example**:
```json
"7e2404a3f99ccd981ae1502a"
```

<a name="charge_type"></a>

### Charge Type

- **Meta**: 
  - **Description**: "Charge Type"
- **Enum**: [ "fee", "tax" ]
- **ID**: <a href="#charge_type">charge_type</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: enum
- **Example**:
```json
"fee"
```

<a name="charge_unit"></a>

### Charge Unit

- **Meta**: 
  - **Description**: "Charge Unit ($/#)"
- **Enum**: [ "%", "$" ]
- **ID**: <a href="#charge_unit">charge_unit</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: enum
- **Example**:
```json
"$"
```

<a name="city"></a>

### City

- **Meta**: 
  - **Description**: "City/village"
  - **Sensible Values**: [ "New York", "Philadelphia", "San Francisco", "Virginia City" ]
- **ID**: <a href="#city">city</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"San Francisco"
```

<a name="contact"></a>

### Contact

- **Meta**: 
  - **Description**: "Contact info"
  - **Sensible Values**: [ "Jane Doe", "Carlos Ruiz", "Thuyen Gnuyen" ]
- **ID**: <a href="#contact">contact</a>
- **Max**: 100
- **Min**: 2
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"Thuyen Gnuyen"
```

<a name="country"></a>

### Country

- **Meta**: 
  - **Description**: "Country/nation"
  - **Sensible Values**: [ "US", "CA", "MX" ]
- **ID**: <a href="#country">country</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"US"
```

<a name="description"></a>

### Description

- **Meta**: 
  - **Description**: "Description..."
  - **Sensible Values**: [ "Something descriptive", "Another description", "This is descriptive" ]
- **ID**: <a href="#description">description</a>
- **Max**: 100
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#region">region</a> ]
- **Type**: string
- **Example**:
```json
"This is descriptive"
```

<a name="ein"></a>

### EIN

- **Meta**: 
  - **Description**: "EIN IRS tax identifier"
- **ID**: <a href="#ein">ein</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Regex Pattern**: "\d{2}-\d{7}"
- **Type**: string
- **Example**:
```json
"94-0901021"
```

<a name="email"></a>

### Email

- **Meta**: 
  - **Description**: "Email address"
  - **Sensible Values**: [ "jane@acme.org", "mulan@cater.io" ]
- **ID**: <a href="#email">email</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Regex Pattern**: ".+@.+..{2,20}"
- **Type**: string
- **Example**:
```json
"jane@acme.org"
```

<a name="image_id"></a>

### Image ID

- **Meta**: 
  - **Description**: "Cloudinary image id"
- **ID**: <a href="#image_id">image_id</a>
- **Max**: 8
- **Min**: 4
- **Parent ID**: diction/string
- **Type**: string
- **Example**:
```json
"qm6eOd"
```

<a name="image_ids"></a>

### Image IDs

- **Meta**: 
  - **Description**: "Vector of image ids."
- **ID**: <a href="#image_ids">image_ids</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector
- **Vector Of**: <a href="#image_id">image_id</a>
- **Example**:
```json
[ "Hbih", " 4o8dmu", "8UYAI" ]
```

<a name="label"></a>

### Label

- **Meta**: 
  - **Description**: "Label"
  - **Sensible Values**: [ "Label1", "Label2", "Label 99" ]
- **ID**: <a href="#label">label</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a>, <a href="#additional_charge">additional_charge</a> ]
- **Type**: string
- **Example**:
```json
"Label 99"
```

<a name="latitude"></a>

### Latitude

- **Meta**: 
  - **Description**: "Latitude geo"
- **ID**: <a href="#latitude">latitude</a>
- **Max**: 90.0
- **Min**: -90.0
- **Parent ID**: diction/double
- **Type**: double
- **Example**:
```json
62.37568774003813
```

<a name="long_lat"></a>

### Long Lat

- **Meta**: 
  - **Description**: "Longitude and latitude pair"
- **ID**: <a href="#long_lat">long-lat</a>
- **Tuple**: [ <a href="#longitude">longitude</a>, <a href="#latitude">latitude</a> ]
- **Type**: tuple
- **Example**:
```json
[ -71.2101154069711, 87.39569963119123 ]
```

<a name="long_lats"></a>

### Long Lats

- **Meta**: 
  - **Description**: "List of longitude/latitude pairs."
  - **Sensible Min**: 1
  - **Sensible Max**: 1
- **ID**: <a href="#long_lats">long-lats</a>
- **Max**: 10
- **Min**: 1
- **Type**: vector
- **Vector Of**: <a href="#long_lat">long-lat</a>
- **Example**:
```json
[ [ -27.770607559807445, 24.58490503521419 ] ]
```

<a name="longitude"></a>

### Longitude

- **Meta**: 
  - **Description**: "Longitude geo (-180 - 180)"
- **ID**: <a href="#longitude">longitude</a>
- **Max**: 180.0
- **Min**: -180.0
- **Parent ID**: diction/double
- **Type**: double
- **Example**:
```json
148.21559631885435
```

<a name="metro"></a>

### Metro

- **Meta**: 
  - **Description**: "Metro areas"
- **Enum**: [ "LAMetro", "NYMetro", "SFBay" ]
- **ID**: <a href="#metro">metro</a>
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: enum
- **Example**:
```json
"SFBay"
```

<a name="metros"></a>

### Metros

- **Meta**: 
  - **Description**: "Set of metro areas"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#metros">metros</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Set Of**: <a href="#metro">metro</a>
- **Type**: set
- **Example**:
```json
[ "LAMetro" ]
```

<a name="moid"></a>

### Moid

- **Meta**: 
  - **Description**: "MongoDB string id"
- **Chars**: "abcdef0123456789"
- **ID**: <a href="#moid">moid</a>
- **Max**: 24
- **Min**: 24
- **Parent ID**: diction/string
- **Type**: string
- **Example**:
```json
"5fb098475900737f2fe71e43"
```

<a name="phone"></a>

### Phone

- **Meta**: 
  - **Description**: "Phone number"
  - **Sensible Values**: [ "(555) 555-1212", "(213) 555-1761" ]
- **ID**: <a href="#phone">phone</a>
- **Max**: 64
- **Min**: 10
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"(555) 555-1212"
```

<a name="state"></a>

### State

- **Meta**: 
  - **Description**: "State/province"
  - **Sensible Values**: [ "CA", "NY", "TX" ]
- **ID**: <a href="#state">state</a>
- **Max**: 2
- **Min**: 2
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"CA"
```

<a name="subcategory"></a>

### Subcategory

- **Meta**: 
  - **Description**: "Sub-Category"
  - **Sensible Values**: [ "Subcat1", "Subcat2", "Subcat99" ]
- **ID**: <a href="#subcategory">subcategory</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: string
- **Example**:
```json
"Subcat2"
```

<a name="tag"></a>

### Tag

- **Meta**: 
  - **Description**: "Smart tag"
  - **Sensible Values**: [ "tag1", "tag2", "tag3", "tag4", "tag5", "tag6", "tag99" ]
- **ID**: <a href="#tag">tag</a>
- **Max**: 32
- **Min**: 2
- **Parent ID**: diction/string
- **Type**: string
- **Example**:
```json
"tag5"
```

<a name="tags"></a>

### Tags

- **Meta**: 
  - **Description**: "Smart tags"
  - **Sensible Min**: 1
  - **Sensible Max**: 4
- **ID**: <a href="#tags">tags</a>
- **Max**: 12
- **Min**: 1
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a> ]
- **Set Of**: <a href="#tag">tag</a>
- **Type**: set
- **Example**:
```json
[ "tag99" ]
```

<a name="tax_id"></a>

### Tax ID

- **Meta**: 
  - **Description**: "Tax Identifier"
- **ID**: <a href="#tax_id">tax_id</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Regex Pattern**: "\d{2}-\d{7}"
- **Type**: string
- **Example**:
```json
"62-8098220"
```

<a name="unit_cost"></a>

### Unit Cost

- **Meta**: 
  - **Description**: "Cost per unit"
  - **Sensible Values**: [ 32.32, 99.32, 1.23 ]
- **ID**: <a href="#unit_cost">unit_cost</a>
- **Min**: 0
- **Parent ID**: diction/double
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: double
- **Example**:
```json
32.32
```

<a name="unit_cost_basis"></a>

### Unit Cost Basis

- **Meta**: 
  - **Description**: "Basis for unit cost"
- **Enum**: [ "per_person", "per_unit" ]
- **ID**: <a href="#unit_cost_basis">unit_cost_basis</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: enum
- **Example**:
```json
"per_unit"
```

<a name="use_type"></a>

### Use Type

- **Meta**: 
  - **Description**: "Use type for items"
- **Enum**: [ "Off-Site", "Event", "Production" ]
- **ID**: <a href="#use_type">use_type</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: enum
- **Example**:
```json
"Event"
```

<a name="visible_on_listing"></a>

### Visible On Listing

- **Meta**: 
  - **Description**: "Will item be visible on the listing"
- **ID**: <a href="#visible_on_listing">visible_on_listing</a>
- **Parent ID**: diction/boolean
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: boolean
- **Example**:
```json
false
```

<a name="zip"></a>

### Zip

- **Meta**: 
  - **Description**: "Zip/postal code"
- **ID**: <a href="#zip">zip</a>
- **Max**: 64
- **Min**: 0
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Regex Pattern**: "\d{5}"
- **Type**: string
- **Example**:
```json
"82225"
```

<a name="geo_coordinates"></a>

### Geo/coordinates

- **Meta**: 
  - **Description**: "List of geo polygons"
- **ID**: <a href="#geo_coordinates">geo/coordinates</a>
- **Max**: 1
- **Min**: 1
- **Referenced By**: [ <a href="#area">area</a>, <a href="#service_area">service_area</a> ]
- **Type**: vector
- **Vector Of**: <a href="#geo_polygon">geo/polygon</a>
- **Example**:
```json
[ [ [ [ 30.977617098936093, 83.24500301997321 ] ], [ [ -93.09406458941382, 14.052021829478491 ] ], [ [ -8.187376576671511, -87.33542317911252 ] ] ] ]
```

<a name="geo_polygon"></a>

### Geo/polygon

- **Meta**: 
  - **Description**: "List of lat/longs"
- **ID**: <a href="#geo_polygon">geo/polygon</a>
- **Max**: 3
- **Min**: 1
- **Type**: vector
- **Vector Of**: <a href="#long_lats">long-lats</a>
- **Example**:
```json
[ [ [ 92.9484460700553, 46.03952618349089 ] ], [ [ -52.92224213371662, -43.02093500601627 ] ] ]
```

<a name="geo_type"></a>

### Geo/type

- **Meta**: 
  - **Description**: "Geo JSON type"
- **Enum**: [ "Multipolygon" ]
- **ID**: <a href="#geo_type">geo/type</a>
- **Referenced By**: [ <a href="#area">area</a>, <a href="#service_area">service_area</a> ]
- **Type**: enum
- **Example**:
```json
"Multipolygon"
```

<a name="item_vendors"></a>

### Item/vendors

- **Meta**: 
  - **Description**: "List of vendors per item"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#item_vendors">item/vendors</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector
- **Vector Of**: <a href="#item_vendor">item/vendor</a>
- **Example**:
```json
[ {
  "additional_charges" : [ {
    "amount" : 1.23,
    "charge_id" : "3e43e786d649915f9f15d830",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label2"
  }, {
    "amount" : 99.32,
    "charge_id" : "9153d4192a83b2a3733cdef9",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label2"
  } ],
  "region" : "538faaff7d817a5a549b14bc",
  "unit_cost" : 32.32,
  "unit_cost_basis" : "per_person",
  "vendor" : "918313d2e1f2ef3bb8087535"
} ]
```

<a name="ref_region"></a>

### Ref/region

- **Meta**: 
  - **Description**: "Region id"
  - **Reference**: <a href="#region">region</a>
- **Chars**: "abcdef0123456789"
- **ID**: <a href="#ref_region">ref/region</a>
- **Max**: 24
- **Min**: 24
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a> ]
- **Type**: string
- **Example**:
```json
"84f94e0c09795e420edb98d5"
```

<a name="ref_regions"></a>

### Ref/regions

- **Meta**: 
  - **Description**: "List of region ids"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#ref_regions">ref/regions</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector
- **Vector Of**: <a href="#ref_region">ref/region</a>
- **Example**:
```json
[ "8d512d0b81915a4997382f37" ]
```

<a name="ref_vendor"></a>

### Ref/vendor

- **Meta**: 
  - **Description**: "Vendor id"
  - **Reference**: <a href="#vendor">vendor</a>
- **Chars**: "abcdef0123456789"
- **ID**: <a href="#ref_vendor">ref/vendor</a>
- **Max**: 24
- **Min**: 24
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a> ]
- **Type**: string
- **Example**:
```json
"a2f0032e117666b61ff43f11"
```

<a name="ref_vendors"></a>

### Ref/vendors

- **Meta**: 
  - **Description**: "List of vendor ids"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#ref_vendors">ref/vendors</a>
- **Max**: 20
- **Min**: 0
- **Type**: vector
- **Vector Of**: <a href="#ref_vendor">ref/vendor</a>
- **Example**:
```json
[ "5c4de73f29a99c4708de106d" ]
```

<a name="vendor_name"></a>

### Vendor/name

- **Meta**: 
  - **Description**: "Vendor name"
  - **Sensible Values**: [ "Acme Hospitality", "Bars and Bells", "Frida's Good Eats" ]
- **ID**: <a href="#vendor_name">vendor/name</a>
- **Max**: 64
- **Min**: 2
- **Parent ID**: diction/string
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string
- **Example**:
```json
"Acme Hospitality"
```

