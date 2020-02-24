# Zylophones
*generated: Mon Feb 24 14:27:54 PST 2020*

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
  "amount" : 1.23,
  "charge_type" : "fee",
  "charge_unit" : "%",
  "charge_id" : "b12073589f2f11f1185baa87"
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
  "coordinates" : [ [ [ [ 153.58376899411053, -8.3824248584977 ] ], [ [ 168.28946978060924, -66.23300056369047 ] ] ] ]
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
  "category" : "Breakfast",
  "tags" : [ "tag3" ],
  "_id" : "d0c56d42b7b2cbe07c316478",
  "additional_charges" : [ {
    "label" : "Label2",
    "amount" : 99.32,
    "charge_type" : "fee",
    "charge_unit" : "%",
    "charge_id" : "14a4d3ce540a2cad116e28f5"
  } ],
  "subcategory" : "Subcat99",
  "regions" : [ "9a3c2d250e5acfb08f3df701", "d7feecb78755a22134c00150" ],
  "unit_cost" : 1.23,
  "image_ids" : [ "JS+s8T", "HnUZM", "KUSh+", "2+M5X", "681EN", "Ujbg26", "E32Tas1", "S5V4F" ],
  "unit_cost_basis" : "per_person",
  "vendors" : [ {
    "vendor" : "058bc2472dd0dc014eb4d3fc",
    "region" : "ce76ee201ad661a7004728d7",
    "unit_cost" : 1.23,
    "unit_cost_basis" : "per_person",
    "additional_charges" : [ {
      "label" : "Label 99",
      "amount" : 99.32,
      "charge_type" : "fee",
      "charge_unit" : "$",
      "charge_id" : "4fd082a127e06db4fb0375df"
    }, {
      "label" : "Label 99",
      "amount" : 43.23,
      "charge_type" : "fee",
      "charge_unit" : "$",
      "charge_id" : "25104c2a0a797ce51a8e4971"
    } ]
  }, {
    "vendor" : "dcd994fae6c972bdaf9d31a3",
    "region" : "c5174ac799522472ed9199a8",
    "unit_cost" : 1.23,
    "unit_cost_basis" : "per_person",
    "additional_charges" : [ {
      "label" : "Label 99",
      "amount" : 99.32,
      "charge_type" : "tax",
      "charge_unit" : "$",
      "charge_id" : "a7799f8c12949ab2e0b03c33"
    } ]
  } ],
  "active" : true,
  "label" : "Label2",
  "visible_on_listing" : true,
  "use_type" : "Event",
  "metro" : "SFBay"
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
  "_id" : "a5b3afa67c3c0e77663ec08c",
  "label" : "Label1",
  "active" : false,
  "area" : {
    "type" : "Multipolygon",
    "coordinates" : [ [ [ [ -17.375772667463536, -86.24952034748601 ] ] ] ]
  },
  "metro" : "LAMetro",
  "description" : "Another description",
  "tags" : [ "tag4", "tag99" ]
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
  "coordinates" : [ [ [ [ -162.6538632031705, -27.352297165786247 ] ] ] ]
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
  "_id" : "9b87f88c57cba1d1707fe9b6",
  "address" : "1A Unicorn Way",
  "email" : "mulan@cater.io",
  "phone" : "(555) 555-1212",
  "name" : "Bars and Bells",
  "city" : "Philadelphia",
  "state" : "NY",
  "tax_id" : "29-6318873",
  "address2" : "Unit 101",
  "zip" : "31598",
  "active" : false,
  "service_area" : {
    "type" : "Multipolygon",
    "coordinates" : [ [ [ [ 144.93058779709196, 70.74546126590428 ] ] ] ]
  },
  "metros" : [ "NYMetro", "SFBay" ],
  "contact" : "Jane Doe",
  "country" : "US"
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
  "vendor" : "4451a83ae3ab80d8df535a79",
  "region" : "9c61554c5387abcebb92f91c",
  "unit_cost" : 32.32,
  "unit_cost_basis" : "per_unit",
  "additional_charges" : [ {
    "label" : "Label 99",
    "amount" : 99.32,
    "charge_type" : "fee",
    "charge_unit" : "$",
    "charge_id" : "bf60b156b3a166a0489b4824"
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
"47c8617ce4fab965a4e5c659"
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
  "label" : "Label2",
  "amount" : 99.32,
  "charge_type" : "tax",
  "charge_unit" : "$",
  "charge_id" : "bece706ccf7f8ac529c51589"
}, {
  "label" : "Label2",
  "amount" : 99.32,
  "charge_type" : "fee",
  "charge_unit" : "$",
  "charge_id" : "331683808a65dde418ce163a"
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
"#42"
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
- **Type**: vector
- **Vector Of**: <a href="#category">category</a>
- **Example**:

```json
[ "Lunch" ]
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
"b0b28ad3147bf1a6dfd315d5"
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
"68-8907780"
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
"8NF_4X"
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
[ "fe-AvkI", "iPx53C", "LczE " ]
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
"Label2"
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
-30.725887772976336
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
[ -172.7676825979092, -71.30952397331195 ]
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
[ [ -128.74723615607462, 7.816336759413673 ] ]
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
176.6790386690053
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
[ "NYMetro" ]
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
"1c71219824ea10d6c2d99eab"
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
"NY"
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
[ "tag5", "tag3", "tag99" ]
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
"58-7082100"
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
"per_person"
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
"42396"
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
[ [ [ [ -44.62005740184722, 61.45526903496838 ] ] ] ]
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
[ [ [ 3.782000562258986, -82.49116948238797 ] ], [ [ -57.55165858228064, 14.456935135746335 ] ] ]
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
  "vendor" : "0cba9435cb488b8c356bf553",
  "region" : "4f2e82a532a5efc9a0dde73b",
  "unit_cost" : 32.32,
  "unit_cost_basis" : "per_unit",
  "additional_charges" : [ {
    "label" : "Label 99",
    "amount" : 1.23,
    "charge_type" : "tax",
    "charge_unit" : "$",
    "charge_id" : "4cfe85d5a1e3fe57bd95151a"
  } ]
}, {
  "vendor" : "ef03e19115f9b6b6118001c0",
  "region" : "8f225afe9eec5b1086117de3",
  "unit_cost" : 1.23,
  "unit_cost_basis" : "per_person",
  "additional_charges" : [ {
    "label" : "Label1",
    "amount" : 1.23,
    "charge_type" : "fee",
    "charge_unit" : "%",
    "charge_id" : "d57817ee734158c3ba74faf5"
  } ]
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
"3e433c02bebad4ee76dc00d5"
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
[ "78185123e81f6bde9c6ac9ca", "a4cfd4358c6ec6890457c7b2", "b54066ff8d2362666d2b2b68" ]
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
"20375e0dfbda040842b17fb3"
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
[ "ade5507bc3312009effbe032", "b1d72ded98fe230fd5496bfb", "75143d313b74e4e878923bc5" ]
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
"Bars and Bells"
```

