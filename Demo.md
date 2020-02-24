# Zylophones
*generated: Mon Feb 24 14:20:58 PST 2020*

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


## Summary


### ID

- **Description**: "MongoDB identifier"
- **ID**: <a href="#_id">_id</a>
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: string


### Active

- **Description**: "Active flag (true/false)"
- **ID**: <a href="#active">active</a>
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: boolean


### Additional Charge

- **Description**: "Additional charge"
- **Fields**: [ <a href="#amount">amount</a>, <a href="#charge_id">charge_id</a>, <a href="#charge_type">charge_type</a>, <a href="#charge_unit">charge_unit</a>, <a href="#label">label</a> ]
- **ID**: <a href="#additional_charge">additional_charge</a>
- **Required Unqualified**: [ <a href="#label">label</a>, <a href="#amount">amount</a>, <a href="#charge_type">charge_type</a>, <a href="#charge_unit">charge_unit</a>, <a href="#charge_id">charge_id</a> ]
- **Type**: document


### Additional Charges

- **Description**: "Additional charges"
- **Element**: additional_charge
- **ID**: <a href="#additional_charges">additional_charges</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: vector


### Address

- **Description**: "Street address"
- **ID**: <a href="#address">address</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Address2

- **Description**: "Optional address line (used for units/numbers)"
- **ID**: <a href="#address2">address2</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Amount

- **Description**: "Amount in currency"
- **ID**: <a href="#amount">amount</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: double


### Area

- **Description**: "Geo JSON area"
- **Fields**: [ <a href="#geo_coordinates">geo/coordinates</a>, <a href="#geo_type">geo/type</a> ]
- **ID**: <a href="#area">area</a>
- **Referenced By**: [ <a href="#region">region</a> ]
- **Required Unqualified**: [ <a href="#geo_type">geo/type</a>, <a href="#geo_coordinates">geo/coordinates</a> ]
- **Type**: document


### Categories

- **Description**: "Categories"
- **Element**: category
- **ID**: <a href="#categories">categories</a>
- **Type**: vector


### Category

- **Description**: "Category"
- **ID**: <a href="#category">category</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: string


### Charge ID

- **Description**: "Charge Identifier"
- **ID**: <a href="#charge_id">charge_id</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: string


### Charge Type

- **Description**: "Charge Type"
- **ID**: <a href="#charge_type">charge_type</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: enum
- **Values**: [ "tax", "fee" ]


### Charge Unit

- **Description**: "Charge Unit ($/#)"
- **ID**: <a href="#charge_unit">charge_unit</a>
- **Referenced By**: [ <a href="#additional_charge">additional_charge</a> ]
- **Type**: enum
- **Values**: [ "%", "$" ]


### City

- **Description**: "City/village"
- **ID**: <a href="#city">city</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Contact

- **Description**: "Contact info"
- **ID**: <a href="#contact">contact</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Country

- **Description**: "Country/nation"
- **ID**: <a href="#country">country</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Description

- **Description**: "Description..."
- **ID**: <a href="#description">description</a>
- **Referenced By**: [ <a href="#vendor">vendor</a>, <a href="#region">region</a> ]
- **Type**: string


### EIN

- **Description**: "EIN IRS tax identifier"
- **ID**: <a href="#ein">ein</a>
- **Type**: string


### Email

- **Description**: "Email address"
- **ID**: <a href="#email">email</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Image ID

- **Description**: "Cloudinary image id"
- **ID**: <a href="#image_id">image_id</a>
- **Type**: string


### Image IDs

- **Description**: "Vector of image ids."
- **Element**: image_id
- **ID**: <a href="#image_ids">image_ids</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector


### Item

- **Description**: "Inventory item"
- **Fields**: [ <a href="#_id">_id</a>, <a href="#active">active</a>, <a href="#additional_charges">additional_charges</a>, <a href="#category">category</a>, <a href="#image_ids">image_ids</a>, <a href="#label">label</a>, <a href="#metro">metro</a>, <a href="#subcategory">subcategory</a>, <a href="#tags">tags</a>, <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a>, <a href="#use_type">use_type</a>, <a href="#visible_on_listing">visible_on_listing</a>, <a href="#item_vendors">item/vendors</a>, <a href="#ref_regions">ref/regions</a> ]
- **ID**: <a href="#item">item</a>
- **Optional Unqualified**: [ <a href="#image_ids">image_ids</a>, <a href="#additional_charges">additional_charges</a>, <a href="#metro">metro</a>, <a href="#use_type">use_type</a>, <a href="#tags">tags</a>, <a href="#ref_regions">ref/regions</a>, <a href="#item_vendors">item/vendors</a> ]
- **Required Unqualified**: [ <a href="#_id">_id</a>, <a href="#label">label</a>, <a href="#category">category</a>, <a href="#subcategory">subcategory</a>, <a href="#active">active</a>, <a href="#visible_on_listing">visible_on_listing</a>, <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a> ]
- **Type**: document


### Label

- **Description**: "Label"
- **ID**: <a href="#label">label</a>
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a>, <a href="#additional_charge">additional_charge</a> ]
- **Type**: string


### Latitude

- **Description**: "Latitude geo"
- **ID**: <a href="#latitude">latitude</a>
- **Type**: double


### Long Lat

- **Description**: "Longitude and latitude pair"
- **Elements**: [ longitude, latitude ]
- **ID**: <a href="#long_lat">long-lat</a>
- **Type**: tuple


### Long Lats

- **Description**: "List of longitude/latitude pairs."
- **Element**: long-lat
- **ID**: <a href="#long_lats">long-lats</a>
- **Type**: vector


### Longitude

- **Description**: "Longitude geo (-180 - 180)"
- **ID**: <a href="#longitude">longitude</a>
- **Type**: double


### Metro

- **Description**: "Metro areas"
- **ID**: <a href="#metro">metro</a>
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: enum
- **Values**: [ "LAMetro", "NYMetro", "SFBay" ]


### Metros

- **Description**: "Set of metro areas"
- **Element**: metro
- **ID**: <a href="#metros">metros</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: set


### Moid

- **Description**: "MongoDB string id"
- **ID**: <a href="#moid">moid</a>
- **Type**: string


### Phone

- **Description**: "Phone number"
- **ID**: <a href="#phone">phone</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Region

- **Description**: "Region with geo JSON polygon"
- **Fields**: [ <a href="#_id">_id</a>, <a href="#active">active</a>, <a href="#area">area</a>, <a href="#description">description</a>, <a href="#label">label</a>, <a href="#metro">metro</a>, <a href="#tags">tags</a> ]
- **ID**: <a href="#region">region</a>
- **Optional Unqualified**: [ <a href="#tags">tags</a> ]
- **Required Unqualified**: [ <a href="#_id">_id</a>, <a href="#label">label</a>, <a href="#active">active</a>, <a href="#area">area</a>, <a href="#metro">metro</a>, <a href="#description">description</a> ]
- **Type**: document


### Service Area

- **Description**: "Service area as geo JSON polygon"
- **Fields**: [ <a href="#geo_coordinates">geo/coordinates</a>, <a href="#geo_type">geo/type</a> ]
- **ID**: <a href="#service_area">service_area</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Required Unqualified**: [ <a href="#geo_type">geo/type</a>, <a href="#geo_coordinates">geo/coordinates</a> ]
- **Type**: document


### State

- **Description**: "State/province"
- **ID**: <a href="#state">state</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Subcategory

- **Description**: "Sub-Category"
- **ID**: <a href="#subcategory">subcategory</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: string


### Tag

- **Description**: "Smart tag"
- **ID**: <a href="#tag">tag</a>
- **Type**: string


### Tags

- **Description**: "Smart tags"
- **Element**: tag
- **ID**: <a href="#tags">tags</a>
- **Referenced By**: [ <a href="#item">item</a>, <a href="#region">region</a> ]
- **Type**: set


### Tax ID

- **Description**: "Tax Identifier"
- **ID**: <a href="#tax_id">tax_id</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Unit Cost

- **Description**: "Cost per unit"
- **ID**: <a href="#unit_cost">unit_cost</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: double


### Unit Cost Basis

- **Description**: "Basis for unit cost"
- **ID**: <a href="#unit_cost_basis">unit_cost_basis</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a>, <a href="#item">item</a> ]
- **Type**: enum
- **Values**: [ "per_person", "per_unit" ]


### Use Type

- **Description**: "Use type for items"
- **ID**: <a href="#use_type">use_type</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: enum
- **Values**: [ "Production", "Off-Site", "Event" ]


### Vendor

- **Description**: "Vendors information"
- **Fields**: [ <a href="#_id">_id</a>, <a href="#active">active</a>, <a href="#address">address</a>, <a href="#address2">address2</a>, <a href="#city">city</a>, <a href="#contact">contact</a>, <a href="#country">country</a>, <a href="#description">description</a>, <a href="#email">email</a>, <a href="#metros">metros</a>, <a href="#phone">phone</a>, <a href="#service_area">service_area</a>, <a href="#state">state</a>, <a href="#tax_id">tax_id</a>, <a href="#zip">zip</a>, <a href="#vendor_name">vendor/name</a> ]
- **ID**: <a href="#vendor">vendor</a>
- **Optional Unqualified**: [ <a href="#address2">address2</a>, <a href="#service_area">service_area</a>, <a href="#country">country</a>, <a href="#metros">metros</a>, <a href="#tax_id">tax_id</a> ]
- **Required Unqualified**: [ <a href="#_id">_id</a>, <a href="#vendor_name">vendor/name</a>, <a href="#active">active</a>, <a href="#description">description</a>, <a href="#contact">contact</a>, <a href="#address">address</a>, <a href="#city">city</a>, <a href="#state">state</a>, <a href="#zip">zip</a>, <a href="#email">email</a>, <a href="#phone">phone</a> ]
- **Type**: document


### Visible On Listing

- **Description**: "Will item be visible on the listing"
- **ID**: <a href="#visible_on_listing">visible_on_listing</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: boolean


### Zip

- **Description**: "Zip/postal code"
- **ID**: <a href="#zip">zip</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string


### Geo/coordinates

- **Description**: "List of geo polygons"
- **Element**: geo/polygon
- **ID**: <a href="#geo_coordinates">geo/coordinates</a>
- **Referenced By**: [ <a href="#area">area</a>, <a href="#service_area">service_area</a> ]
- **Type**: vector


### Geo/polygon

- **Description**: "List of lat/longs"
- **Element**: long-lats
- **ID**: <a href="#geo_polygon">geo/polygon</a>
- **Type**: vector


### Geo/type

- **Description**: "Geo JSON type"
- **ID**: <a href="#geo_type">geo/type</a>
- **Referenced By**: [ <a href="#area">area</a>, <a href="#service_area">service_area</a> ]
- **Type**: enum
- **Values**: [ "Multipolygon" ]


### Vendor (internal To Item)

- **Description**: "Vendor ID"
- **Fields**: [ <a href="#additional_charges">additional_charges</a>, <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a>, <a href="#ref_region">ref/region</a>, <a href="#ref_vendor">ref/vendor</a> ]
- **ID**: <a href="#item_vendor">item/vendor</a>
- **Label**: "Vendor (internal to Item)"
- **Optional Unqualified**: [ <a href="#unit_cost">unit_cost</a>, <a href="#unit_cost_basis">unit_cost_basis</a>, <a href="#additional_charges">additional_charges</a> ]
- **Required Unqualified**: [ <a href="#ref_vendor">ref/vendor</a>, <a href="#ref_region">ref/region</a> ]
- **Type**: document


### Item/vendors

- **Description**: "List of vendors per item"
- **Element**: item/vendor
- **ID**: <a href="#item_vendors">item/vendors</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector


### Ref/region

- **Description**: "Region id"
- **ID**: <a href="#ref_region">ref/region</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a> ]
- **Type**: string


### Ref/regions

- **Description**: "List of region ids"
- **Element**: ref/region
- **ID**: <a href="#ref_regions">ref/regions</a>
- **Referenced By**: [ <a href="#item">item</a> ]
- **Type**: vector


### Ref/vendor

- **Description**: "Vendor id"
- **ID**: <a href="#ref_vendor">ref/vendor</a>
- **Referenced By**: [ <a href="#item_vendor">item/vendor</a> ]
- **Type**: string


### Ref/vendors

- **Description**: "List of vendor ids"
- **Element**: ref/vendor
- **ID**: <a href="#ref_vendors">ref/vendors</a>
- **Type**: vector


### Vendor/name

- **Description**: "Vendor name"
- **ID**: <a href="#vendor_name">vendor/name</a>
- **Referenced By**: [ <a href="#vendor">vendor</a> ]
- **Type**: string

## Documents

<a name="additional_charge"></a>

### Additional Charge

- **Meta**: 
  - **Description**: "Additional charge"
- **ID**: <a href="#additional_charge">additional_charge</a>
- **Required (Unqualified)**: [ <a href="#label">label</a>, <a href="#amount">amount</a>, <a href="#charge_type">charge_type</a>, <a href="#charge_unit">charge_unit</a>, <a href="#charge_id">charge_id</a> ]
- **Type**: document
- **Example**:

```json
{
  "label" : "Label 99",
  "amount" : 99.32,
  "charge_type" : "tax",
  "charge_unit" : "$",
  "charge_id" : "c5d116b5faf9d334bebd893d"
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
- **Example**:

```json
{
  "type" : "Multipolygon",
  "coordinates" : [ [ [ [ 21.176752199719004, -20.69238287787435 ] ], [ [ 131.43587579865851, -19.963710388837782 ] ], [ [ -129.9590023336476, 74.05632800284081 ] ] ] ]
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
- **Example**:

```json
{
  "_id" : "0191b4c90e2998420d491821",
  "label" : "Label1",
  "category" : "Dinner",
  "subcategory" : "Subcat2",
  "active" : false,
  "visible_on_listing" : false,
  "unit_cost" : 99.32,
  "unit_cost_basis" : "per_person"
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
- **Example**:

```json
{
  "_id" : "d65a735cd3f6a1bcdb37dc9f",
  "label" : "Label 99",
  "active" : true,
  "area" : {
    "type" : "Multipolygon",
    "coordinates" : [ [ [ [ -78.58797993403557, 72.69117046180395 ] ] ] ]
  },
  "metro" : "NYMetro",
  "description" : "This is descriptive",
  "tags" : [ "tag2", "tag3", "tag4", "tag1", "tag6", "tag99" ]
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
- **Example**:

```json
{
  "type" : "Multipolygon",
  "coordinates" : [ [ [ [ 139.9198921365579, -5.637759464522574 ] ], [ [ -139.4259572005681, 44.67165450904602 ] ], [ [ -148.27411751917293, -11.62780813138994 ] ] ] ]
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
- **Example**:

```json
{
  "description" : "This is descriptive",
  "_id" : "14129591e26f69347a600e9b",
  "address" : "123 Main Street",
  "email" : "jane@acme.org",
  "phone" : "(555) 555-1212",
  "name" : "Bars and Bells",
  "city" : "Philadelphia",
  "state" : "CA",
  "zip" : "21209",
  "active" : false,
  "contact" : "Thuyen Gnuyen"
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
- **Example**:

```json
{
  "vendor" : "97a698c3dd7f4394ad851bb8",
  "region" : "43d6f798bdc90bbdc9df85f3",
  "unit_cost" : 99.32,
  "unit_cost_basis" : "per_person",
  "additional_charges" : [ {
    "label" : "Label 99",
    "amount" : 1.23,
    "charge_type" : "fee",
    "charge_unit" : "$",
    "charge_id" : "90bd5385a947a0fecdceab16"
  }, {
    "label" : "Label 99",
    "amount" : 1.23,
    "charge_type" : "tax",
    "charge_unit" : "$",
    "charge_id" : "ae1fc514cd4e20cae928abc7"
  } ]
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
"33a96de75214de3979f683e7"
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
true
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
  "label" : "Label2",
  "amount" : 99.32,
  "charge_type" : "fee",
  "charge_unit" : "%",
  "charge_id" : "3b8f45f3b8db8e54f70bc148"
}, {
  "label" : "Label 99",
  "amount" : 43.23,
  "charge_type" : "tax",
  "charge_unit" : "$",
  "charge_id" : "aad7035a58416e65d42700e6"
}, {
  "label" : "Label2",
  "amount" : 43.23,
  "charge_type" : "tax",
  "charge_unit" : "$",
  "charge_id" : "277f38c5178757f51c42ba3b"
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
"1A Unicorn Way"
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
"Unit 101"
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
[ "Photography", "Dinner" ]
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
"Photography"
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
"8c24d423c5f13623af6e6615"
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
"Jane Doe"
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
"MX"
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
"03-2169004"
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
"mulan@cater.io"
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
"ys1Rn-C"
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
[ "TC01K", "2ybS", "PxID5rc", "7Rt+FZ=H", "=-jPHwl9", "IP6OTC", "uSSVE", "u3G35q_", "Pzxk8JsP", "5G_zYU", "pSl4w Ge", "TGLtJg", "uxP2", "u=8A", "R4Q1S", "ch1hM" ]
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
-29.347069961895926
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
[ -84.77228435696345, 23.05498287520902 ]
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
[ [ 162.83058081492896, -64.98415492284775 ] ]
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
-127.9463339387438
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
"LAMetro"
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
[ "LAMetro", "NYMetro", "SFBay" ]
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
"14b95f5d478f0add401ab0ec"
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
"Subcat1"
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
"tag4"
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
[ "tag5", "tag3", "tag4", "tag6" ]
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
"93-9171869"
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
"57849"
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
[ [ [ [ -125.96045414717616, 75.67151114160609 ] ], [ [ 152.49684445130015, -79.01576212823684 ] ], [ [ -56.58749380143307, -11.848858455045345 ] ] ] ]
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
[ [ [ -113.53338577413625, -18.671720224398797 ] ], [ [ -171.6337230270714, 7.527545832141996 ] ], [ [ 64.1663119821255, 69.67830059936838 ] ] ]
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
  "vendor" : "5bed944b867776adf38dde88",
  "region" : "2c00cf5a439a2c4460292422"
}, {
  "vendor" : "624b7921207007c63daa1d10",
  "region" : "42590d022dbc59d317f763de"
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
"a825e19c90650f507a9a964b"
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
[ "a347b47a14819598e98a6e61", "95f7407e9bf056be7d2ac45e" ]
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
"29b7347e177e5adcd7f0f4be"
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
[ "78d60933be22589777caf440", "9aee233667e9833afcea530a", "975d387029b8d0dfeb01bb0a" ]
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

