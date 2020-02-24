# Cylophones
*generated: Mon Feb 24 15:46:05 PST 2020*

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
- **Example** (required and optional field(s)):
```json
{
  "amount" : 43.23,
  "charge_id" : "7c8bf8f1744738debdf563fd",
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
- **Example** (required and optional field(s)):
```json
{
  "coordinates" : [ [ [ [ 144.3307549173278, 45.571597471206104 ] ] ] ],
  "type" : "Multipolygon"
}
```

<a name="item"></a>

### Item

- **Meta**: 
  - **Description**: "Inventory item"
- **ID**: <a href="#item">item</a>
- **Optional (Unqualified)**: [ <a href="#image_ids">image_ids</a>, <a href="#additional_charges">additional_charges</a>, <a href="#metro">metro</a>, <a href="#use_type">use_type</a>, <a href="#tags">tags</a>, <a href="#ref_regions">ref/regions</a>, <a href="#item_vendors">item/vendors</a> ]
- **Required (Unqualified)**: [ <a href="#_id">_id</a>, <a href="#label">label</a>, <a href="#category">category</a>, <a href="#subcategory">subcategory</a>, <a href="#active">active</a>, <a href="#visible_on_listing">visible_on_listing</a>, <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a> ]
- **Type**: document
- **Example** (required and optional field(s)):
```json
{
  "_id" : "33c28bee6650936275ada944",
  "active" : false,
  "additional_charges" : [ {
    "amount" : 1.23,
    "charge_id" : "4d3e09f0a1eedd49484b2541",
    "charge_type" : "fee",
    "charge_unit" : "$",
    "label" : "Label2"
  } ],
  "category" : "Lunch",
  "image_ids" : [ "yCqqL", "r8LyB", "vY8iXv", "YKm-o=6S", "DSdXx", "SOceXQt", "Hxqe" ],
  "label" : "Label 99",
  "metro" : "NYMetro",
  "regions" : [ "9256350f295d6cd02e77c7af", "cdbf847b7d89c114d219971b", "900ab7c147d5ee5c446e7ac1" ],
  "subcategory" : "Subcat1",
  "tags" : [ "tag3", "tag99" ],
  "unit_cost" : 1.23,
  "unit_cost_basis" : "per_unit",
  "use_type" : "Event",
  "vendors" : [ {
    "additional_charges" : [ {
      "amount" : 99.32,
      "charge_id" : "1bc3b29c9f601b802195145e",
      "charge_type" : "fee",
      "charge_unit" : "$",
      "label" : "Label1"
    }, {
      "amount" : 43.23,
      "charge_id" : "7a00673aa4ce5bfde80d76e9",
      "charge_type" : "tax",
      "charge_unit" : "$",
      "label" : "Label2"
    }, {
      "amount" : 43.23,
      "charge_id" : "0da26acc4d8e8b37be3a27c7",
      "charge_type" : "tax",
      "charge_unit" : "%",
      "label" : "Label1"
    } ],
    "region" : "d198f145b9c14a6718523f3a",
    "unit_cost" : 1.23,
    "unit_cost_basis" : "per_person",
    "vendor" : "92f7bd808b89711de8997dc5"
  }, {
    "additional_charges" : [ {
      "amount" : 99.32,
      "charge_id" : "5670b96484fc778224e4a2a3",
      "charge_type" : "tax",
      "charge_unit" : "%",
      "label" : "Label2"
    } ],
    "region" : "38be74990098575c1cb98bba",
    "unit_cost" : 32.32,
    "unit_cost_basis" : "per_unit",
    "vendor" : "fad367911a2fe3d3070d15a2"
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
- **Example** (required and optional field(s)):
```json
{
  "_id" : "dce12048a2c591c4129e71f5",
  "active" : false,
  "area" : {
    "coordinates" : [ [ [ [ -109.45557488540423, -17.4253437467694 ] ], [ [ 21.561823056028146, 64.55590013740502 ] ] ] ],
    "type" : "Multipolygon"
  },
  "description" : "Something descriptive",
  "label" : "Label 99",
  "metro" : "NYMetro",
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
- **Example** (required and optional field(s)):
```json
{
  "coordinates" : [ [ [ [ 166.7886135713921, 47.934318950466235 ] ], [ [ 84.50090098612299, 51.095421110176204 ] ] ] ],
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
- **Example** (required and optional field(s)):
```json
{
  "_id" : "de6daffff29570709ac9c2f3",
  "active" : false,
  "address" : "245 West 52nd",
  "address2" : "Unit 101",
  "city" : "San Francisco",
  "contact" : "Jane Doe",
  "country" : "US",
  "description" : "Something descriptive",
  "email" : "mulan@cater.io",
  "metros" : [ "NYMetro", "SFBay" ],
  "name" : "Acme Hospitality",
  "phone" : "(555) 555-1212",
  "service_area" : {
    "coordinates" : [ [ [ [ 89.93239174930437, -83.82815949484814 ] ], [ [ -64.23968522017107, 66.97201251537149 ] ], [ [ -116.83956041153115, -87.84953209921369 ] ] ] ],
    "type" : "Multipolygon"
  },
  "state" : "TX",
  "tax_id" : "99-5702387",
  "zip" : "35125"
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
- **Example** (required and optional field(s)):
```json
{
  "additional_charges" : [ {
    "amount" : 1.23,
    "charge_id" : "876043db4428b5cbc2cc0baa",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label2"
  }, {
    "amount" : 99.32,
    "charge_id" : "54b1e5332fbd991d13bc14fa",
    "charge_type" : "tax",
    "charge_unit" : "%",
    "label" : "Label1"
  } ],
  "region" : "90c438b306cf105d73abb651",
  "unit_cost" : 99.32,
  "unit_cost_basis" : "per_unit",
  "vendor" : "2b508fa75347ae5cc12503c6"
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
"1561576a29c7783049da12b8"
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
  "charge_id" : "8805f90f512fb84b3cf1cfcb",
  "charge_type" : "tax",
  "charge_unit" : "$",
  "label" : "Label 99"
}, {
  "amount" : 99.32,
  "charge_id" : "c5ef092c3d81e8ca50e1b00f",
  "charge_type" : "fee",
  "charge_unit" : "$",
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
"123 Main Street"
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
1.23
```

<a name="categories"></a>

### Categories

- **Meta**: 
  - **Description**: "Categories"
  - **Sensible Min**: 1
  - **Sensible Max**: 3
- **ID**: <a href="#categories">categories</a>
- **Type**: vector
- **Vector Of**: <a href="#category">category</a>
- **Example**:
```json
[ "Breakfast" ]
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
"Breakfast"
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
"2f73a0a9a70a5c44c729e6a8"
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
"tax"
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
"New York"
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
"Something descriptive"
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
"47-0320344"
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
"uQ52Dh"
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
[ "mJRQGo", "fYqP-", "K YKdG7y", "nSCMqZER", "GSrES+I", "lNyMEGX", "mwiMI4q", "fQLYYt=M", " TxPUy", "6cUJ", " e6Imc1v" ]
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
-6.322994174736479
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
[ 1.5525045963483706, 64.68135044787024 ]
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
[ [ -63.948730694889264, 34.24215266123721 ] ]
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
36.11790060511396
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
"NYMetro"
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
[ "NYMetro", "SFBay" ]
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
"8628c9a6d8dbca57dde008e0"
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
"(213) 555-1761"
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
"TX"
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
"Subcat99"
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
"tag6"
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
[ "tag2", "tag1" ]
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
"48-6433113"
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
99.32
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
"Production"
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
true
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
"46155"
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
[ [ [ [ 149.8756878637384, 11.78129448579135 ] ], [ [ 29.322264692573583, 43.47123827426992 ] ] ] ]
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
[ [ [ -81.37109367403603, 2.6452017794666034 ] ], [ [ -108.61033441132312, 14.763337739099597 ] ] ]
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
    "amount" : 43.23,
    "charge_id" : "c5075748f9a7644d67e4c8b2",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label1"
  }, {
    "amount" : 43.23,
    "charge_id" : "d9f4c9b901183c27e531e9aa",
    "charge_type" : "fee",
    "charge_unit" : "%",
    "label" : "Label2"
  } ],
  "region" : "596d64b4c02e24ea007513b0",
  "unit_cost" : 1.23,
  "unit_cost_basis" : "per_person",
  "vendor" : "9510d2c9574a89327e62bd59"
}, {
  "additional_charges" : [ {
    "amount" : 1.23,
    "charge_id" : "266379ce1176ae32093f5202",
    "charge_type" : "tax",
    "charge_unit" : "$",
    "label" : "Label2"
  } ],
  "region" : "d44cb50451bdb0a4859b7ee9",
  "unit_cost" : 99.32,
  "unit_cost_basis" : "per_person",
  "vendor" : "1eb0b542ce7e7046671a3a7a"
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
"4a08335e483604cec757c505"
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
[ "02a2a8fb0e5198867e230ffa", "c9a3bfc6c10194a3eb3661dd" ]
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
"afab028ffabfa16295669cb8"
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
[ "dd053ec5003d23092a942da8", "c25106ed9d8dd2824349e4e0", "b2215ccb4de3a7f97f21e48e" ]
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
"Frida's Good Eats"
```

