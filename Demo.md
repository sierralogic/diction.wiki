# Data Dictionary
*generated: Fri Feb 21 12:55:21 PST 2020*

## Summary


### ID

- ID : <a href="#_id">:_id</a>
- Referenced By : [:vendor :item :region]
- Type : :string


### Active

- ID : <a href="#active">:active</a>
- Referenced By : [:vendor :item :region]
- Type : :boolean


### Additional Charge

- Fields : [:amount :charge_id :charge_type :charge_unit :label]
- ID : <a href="#additional_charge">:additional_charge</a>
- Required Unqualified Fields : [:label :amount :charge_type :charge_unit :charge_id]
- Type : :document


### Additional Charges

- Element : :additional_charge
- ID : <a href="#additional_charges">:additional_charges</a>
- Referenced By : [:item/vendor :item]
- Type : :vector


### Address

- ID : <a href="#address">:address</a>
- Referenced By : [:vendor]
- Type : :string


### Address2

- ID : <a href="#address2">:address2</a>
- Referenced By : [:vendor]
- Type : :string


### Amount

- ID : <a href="#amount">:amount</a>
- Referenced By : [:additional_charge]
- Type : :double


### Area

- Fields : [:geo/coordinates :geo/type]
- ID : <a href="#area">:area</a>
- Referenced By : [:region]
- Required Unqualified Fields : [:geo/type :geo/coordinates]
- Type : :document


### Categories

- Element : :category
- ID : <a href="#categories">:categories</a>
- Type : :vector


### Category

- ID : <a href="#category">:category</a>
- Referenced By : [:item]
- Type : :string


### Charge ID

- ID : <a href="#charge_id">:charge_id</a>
- Referenced By : [:additional_charge]
- Type : :string


### Charge Type

- ID : <a href="#charge_type">:charge_type</a>
- Referenced By : [:additional_charge]
- Type : :enum
- Values : ["tax" "fee"]


### Charge Unit

- ID : <a href="#charge_unit">:charge_unit</a>
- Referenced By : [:additional_charge]
- Type : :enum
- Values : ["%" "$"]


### City

- ID : <a href="#city">:city</a>
- Referenced By : [:vendor]
- Type : :string


### Contact

- ID : <a href="#contact">:contact</a>
- Referenced By : [:vendor]
- Type : :string


### Country

- ID : <a href="#country">:country</a>
- Referenced By : [:vendor]
- Type : :string


### Description

- ID : <a href="#description">:description</a>
- Referenced By : [:vendor :region]
- Type : :string


### EIN

- ID : <a href="#ein">:ein</a>
- Type : :string


### Email

- ID : <a href="#email">:email</a>
- Referenced By : [:vendor]
- Type : :string


### Image ID

- ID : <a href="#image_id">:image_id</a>
- Type : :string


### Image Ids

- Element : :image_id
- ID : <a href="#image_ids">:image_ids</a>
- Referenced By : [:item]
- Type : :vector


### Item

- Fields : [:_id :active :additional_charges :category :image_ids :label :metro :subcategory :tags :unit_cost :unit_cost_basis :use_type :visible_on_listing :item/vendors :ref/regions]
- ID : <a href="#item">:item</a>
- Optional Unqualified Fields : [:image_ids :additional_charges :metro :use_type :tags :ref/regions :item/vendors]
- Required Unqualified Fields : [:_id :label :category :subcategory :active :visible_on_listing :unit_cost :unit_cost_basis]
- Type : :document


### Label

- ID : <a href="#label">:label</a>
- Referenced By : [:item :region :additional_charge]
- Type : :string


### Latitude

- ID : <a href="#latitude">:latitude</a>
- Type : :double


### Long Lat

- Elements : [:longitude :latitude]
- ID : <a href="#long_lat">:long-lat</a>
- Type : :tuple


### Long Lats

- Element : :long-lat
- ID : <a href="#long_lats">:long-lats</a>
- Type : :vector


### Longitude

- ID : <a href="#longitude">:longitude</a>
- Type : :double


### Metro

- ID : <a href="#metro">:metro</a>
- Referenced By : [:item :region]
- Type : :enum
- Values : ["SFBay" "NYMetro" "LAMetro"]


### Metros

- Element : :metro
- ID : <a href="#metros">:metros</a>
- Referenced By : [:vendor]
- Type : :set


### Moid

- ID : <a href="#moid">:moid</a>
- Type : :string


### Phone

- ID : <a href="#phone">:phone</a>
- Referenced By : [:vendor]
- Type : :string


### Region

- Fields : [:_id :active :area :description :label :metro :tags]
- ID : <a href="#region">:region</a>
- Optional Unqualified Fields : [:tags]
- Required Unqualified Fields : [:_id :label :active :area :metro :description]
- Type : :document


### Service Area

- Fields : [:geo/coordinates :geo/type]
- ID : <a href="#service_area">:service_area</a>
- Referenced By : [:vendor]
- Required Unqualified Fields : [:geo/type :geo/coordinates]
- Type : :document


### State

- Description : State or province
- ID : <a href="#state">:state</a>
- Label : State
- Referenced By : [:vendor]
- Type : :string


### Subcategory

- ID : <a href="#subcategory">:subcategory</a>
- Referenced By : [:item]
- Type : :string


### Tag

- ID : <a href="#tag">:tag</a>
- Type : :string


### Tags

- Element : :tag
- ID : <a href="#tags">:tags</a>
- Referenced By : [:item :region]
- Type : :vector


### Tax ID

- ID : <a href="#tax_id">:tax_id</a>
- Referenced By : [:vendor]
- Type : :string


### Unit Cost

- ID : <a href="#unit_cost">:unit_cost</a>
- Referenced By : [:item/vendor :item]
- Type : :double


### Unit Cost Basis

- ID : <a href="#unit_cost_basis">:unit_cost_basis</a>
- Referenced By : [:item/vendor :item]
- Type : :enum
- Values : ["per_person" "per_unit"]


### Use Type

- ID : <a href="#use_type">:use_type</a>
- Referenced By : [:item]
- Type : :enum
- Values : ["Production" "Off-Site" "Event"]


### Vendor

- Fields : [:_id :active :address :address2 :city :contact :country :description :email :metros :phone :service_area :state :tax_id :zip :vendor/name]
- ID : <a href="#vendor">:vendor</a>
- Optional Unqualified Fields : [:address2 :service_area :country :metros :tax_id]
- Required Unqualified Fields : [:_id :vendor/name :active :description :contact :address :city :state :zip :email :phone]
- Type : :document


### Visible On Listing

- ID : <a href="#visible_on_listing">:visible_on_listing</a>
- Referenced By : [:item]
- Type : :boolean


### Zip

- ID : <a href="#zip">:zip</a>
- Referenced By : [:vendor]
- Type : :string


### Geo/coordinates

- Element : :geo/polygon
- ID : <a href="#geo_coordinates">:geo/coordinates</a>
- Referenced By : [:area :service_area]
- Type : :vector


### Geo/polygon

- Element : :long-lats
- ID : <a href="#geo_polygon">:geo/polygon</a>
- Type : :vector


### Geo/type

- ID : <a href="#geo_type">:geo/type</a>
- Referenced By : [:area :service_area]
- Type : :enum
- Values : ["Multipolygon"]


### Item/vendor

- Fields : [:additional_charges :unit_cost :unit_cost_basis :ref/region :ref/vendor]
- ID : <a href="#item_vendor">:item/vendor</a>
- Optional Unqualified Fields : [:unit_cost :unit_cost_basis :additional_charges]
- Required Unqualified Fields : [:ref/vendor :ref/region]
- Type : :document


### Item/vendors

- Element : :item/vendor
- ID : <a href="#item_vendors">:item/vendors</a>
- Referenced By : [:item]
- Type : :vector


### Ref/region

- ID : <a href="#ref_region">:ref/region</a>
- Referenced By : [:item/vendor]
- Type : :string


### Ref/regions

- Element : :ref/region
- ID : <a href="#ref_regions">:ref/regions</a>
- Referenced By : [:item]
- Type : :vector


### Ref/vendor

- ID : <a href="#ref_vendor">:ref/vendor</a>
- Referenced By : [:item/vendor]
- Type : :string


### Ref/vendors

- Element : :ref/vendor
- ID : <a href="#ref_vendors">:ref/vendors</a>
- Type : :vector


### Vendor/name

- ID : <a href="#vendor_name">:vendor/name</a>
- Referenced By : [:vendor]
- Type : :string

## Documentix

<a name="additional_charge"></a>

### Additional Charge

- ID : :additional_charge
- Required Un : [:label :amount :charge_type :charge_unit :charge_id]
- Summary : {:id :additional_charge, :type :document, :fields [:amount :charge_id :charge_type :charge_unit :label], :required-unqualified-fields [:label :amount :charge_type :charge_unit :charge_id]}
- Type : :document

<a name="area"></a>

### Area

- ID : :area
- Required Un : [:geo/type :geo/coordinates]
- Summary : {:id :area, :type :document, :referenced_by [:region], :fields [:geo/coordinates :geo/type], :required-unqualified-fields [:geo/type :geo/coordinates]}
- Type : :document

<a name="item"></a>

### Item

- ID : :item
- Optional Un : [:image_ids :additional_charges :metro :use_type :tags :ref/regions :item/vendors]
- Required Un : [:_id :label :category :subcategory :active :visible_on_listing :unit_cost :unit_cost_basis]
- Summary : {:id :item, :type :document, :fields [:_id :active :additional_charges :category :image_ids :label :metro :subcategory :tags :unit_cost :unit_cost_basis :use_type :visible_on_listing :item/vendors :ref/regions], :required-unqualified-fields [:_id :label :category :subcategory :active :visible_on_listing :unit_cost :unit_cost_basis], :optional-unqualified-fields [:image_ids :additional_charges :metro :use_type :tags :ref/regions :item/vendors]}
- Type : :document

<a name="region"></a>

### Region

- ID : :region
- Optional Un : [:tags]
- Required Un : [:_id :label :active :area :metro :description]
- Summary : {:id :region, :type :document, :fields [:_id :active :area :description :label :metro :tags], :required-unqualified-fields [:_id :label :active :area :metro :description], :optional-unqualified-fields [:tags]}
- Type : :document

<a name="service_area"></a>

### Service Area

- ID : :service_area
- Meta : {}
- Required Un : [:geo/type :geo/coordinates]
- Summary : {:id :service_area, :type :document, :referenced_by [:vendor], :fields [:geo/coordinates :geo/type], :required-unqualified-fields [:geo/type :geo/coordinates]}
- Type : :document

<a name="vendor"></a>

### Vendor

- ID : :vendor
- Optional Un : [:address2 :service_area :country :metros :tax_id]
- Required Un : [:_id :vendor/name :active :description :contact :address :city :state :zip :email :phone]
- Summary : {:id :vendor, :type :document, :fields [:_id :active :address :address2 :city :contact :country :description :email :metros :phone :service_area :state :tax_id :zip :vendor/name], :required-unqualified-fields [:_id :vendor/name :active :description :contact :address :city :state :zip :email :phone], :optional-unqualified-fields [:address2 :service_area :country :metros :tax_id]}
- Type : :document

<a name="item_vendor"></a>

### Item/vendor

- ID : :item/vendor
- Optional Un : [:unit_cost :unit_cost_basis :additional_charges]
- Required Un : [:ref/vendor :ref/region]
- Summary : {:id :item/vendor, :type :document, :fields [:additional_charges :unit_cost :unit_cost_basis :ref/region :ref/vendor], :required-unqualified-fields [:ref/vendor :ref/region], :optional-unqualified-fields [:unit_cost :unit_cost_basis :additional_charges]}
- Type : :document

## Fields

<a name="_id"></a>

### ID

- Chars : abcdef0123456789
- ID : :_id
- Max : 24
- Meta : {:hint "24-char MongoDB string id"}
- Min : 24
- Parent ID : :diction/string
- Summary : {:id :_id, :type :string, :referenced_by [:vendor :item :region]}
- Type : :string

<a name="active"></a>

### Active

- ID : :active
- Parent ID : :diction/boolean
- Summary : {:id :active, :type :boolean, :referenced_by [:vendor :item :region]}
- Type : :boolean

<a name="additional_charges"></a>

### Additional Charges

- ID : :additional_charges
- Max : 5
- Summary : {:id :additional_charges, :type :vector, :element :additional_charge, :referenced_by [:item/vendor :item]}
- Type : :vector
- Vector Of : :additional_charge

<a name="address"></a>

### Address

- ID : :address
- Max : 64
- Meta : {:sensible-values ["123 Main St." "245 W. 52nd" "1A Unicorn Way"]}
- Min : 5
- Parent ID : :diction/string
- Summary : {:id :address, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="address2"></a>

### Address2

- ID : :address2
- Max : 64
- Meta : {:sensible-values ["Unit 101" "Suite 2A" "#42"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :address2, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="amount"></a>

### Amount

- ID : :amount
- Max : 1.7976931348623157E308
- Min : 0.0
- Parent ID : :diction/pos-double
- Summary : {:id :amount, :type :double, :referenced_by [:additional_charge]}
- Type : :double

<a name="categories"></a>

### Categories

- ID : :categories
- Summary : {:id :categories, :type :vector, :element :category}
- Type : :vector
- Vector Of : :category

<a name="category"></a>

### Category

- ID : :category
- Max : 64
- Meta : {:sensible-values ["cata" "catb" "catz"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :category, :type :string, :referenced_by [:item]}
- Type : :string

<a name="charge_id"></a>

### Charge ID

- Chars : abcdef0123456789
- ID : :charge_id
- Max : 24
- Meta : {:hint "24-char MongoDB string id"}
- Min : 24
- Parent ID : :diction/string
- Summary : {:id :charge_id, :type :string, :referenced_by [:additional_charge]}
- Type : :string

<a name="charge_type"></a>

### Charge Type

- Enum : #{"fee" "tax"}
- ID : :charge_type
- Summary : {:id :charge_type, :type :enum, :referenced_by [:additional_charge], :values ["tax" "fee"]}
- Type : :enum

<a name="charge_unit"></a>

### Charge Unit

- Default : %
- Enum : #{"%" "$"}
- ID : :charge_unit
- Summary : {:id :charge_unit, :type :enum, :referenced_by [:additional_charge], :values ["%" "$"]}
- Type : :enum

<a name="city"></a>

### City

- ID : :city
- Max : 64
- Meta : {:sensible-values ["San Francisco" "Brooklyn" "Austin" "Burbank"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :city, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="contact"></a>

### Contact

- ID : :contact
- Max : 30
- Meta : {:sensible-values ["Jane Doe" "Carlos Ruis"]}
- Min : 2
- Parent ID : :diction/string
- Summary : {:id :contact, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="country"></a>

### Country

- ID : :country
- Max : 64
- Meta : {:sensible-values ["US"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :country, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="description"></a>

### Description

- ID : :description
- Max : 64
- Meta : {:sensible-values ["Something descriptive" "Another description" "This is descriptive"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :description, :type :string, :referenced_by [:vendor :region]}
- Type : :string

<a name="ein"></a>

### EIN

- ID : :ein
- Max : 64
- Min : 0
- Parent ID : :diction/string
- Regex Pattern : \d{2}-\d{7}
- Summary : {:id :ein, :type :string}
- Type : :string

<a name="email"></a>

### Email

- ID : :email
- Max : 64
- Meta : {:sensible-values ["jane@acme.org" "mulan@cater.io"]}
- Min : 0
- Parent ID : :diction/string
- Regex Pattern : .+@.+\..{2,20}
- Summary : {:id :email, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="image_id"></a>

### Image ID

- ID : :image_id
- Max : 8
- Min : 4
- Parent ID : :diction/string
- Summary : {:id :image_id, :type :string}
- Type : :string

<a name="image_ids"></a>

### Image Ids

- ID : :image_ids
- Max : 1
- Min : 1
- Summary : {:id :image_ids, :type :vector, :element :image_id, :referenced_by [:item]}
- Type : :vector
- Vector Of : :image_id

<a name="label"></a>

### Label

- ID : :label
- Max : 64
- Meta : {:sensible-values ["label1" "label2" "label zed"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :label, :type :string, :referenced_by [:item :region :additional_charge]}
- Type : :string

<a name="latitude"></a>

### Latitude

- ID : :latitude
- Max : 90.0
- Min : -90.0
- Parent ID : :diction/double
- Summary : {:id :latitude, :type :double}
- Type : :double

<a name="long_lat"></a>

### Long Lat

- ID : :long-lat
- Summary : {:id :long-lat, :type :tuple, :elements [:longitude :latitude]}
- Tuple : [:longitude :latitude]
- Type : :tuple

<a name="long_lats"></a>

### Long Lats

- ID : :long-lats
- Max : 5
- Min : 3
- Summary : {:id :long-lats, :type :vector, :element :long-lat}
- Type : :vector
- Vector Of : :long-lat

<a name="longitude"></a>

### Longitude

- ID : :longitude
- Max : 180.0
- Min : -180.0
- Parent ID : :diction/double
- Summary : {:id :longitude, :type :double}
- Type : :double

<a name="metro"></a>

### Metro

- Enum : #{"LAMetro" "NYMetro" "SFBay"}
- ID : :metro
- Summary : {:id :metro, :type :enum, :referenced_by [:item :region], :values ["SFBay" "NYMetro" "LAMetro"]}
- Type : :enum

<a name="metros"></a>

### Metros

- ID : :metros
- Set Of : :metro
- Summary : {:id :metros, :type :set, :element :metro, :referenced_by [:vendor]}
- Type : :set

<a name="moid"></a>

### Moid

- Chars : abcdef0123456789
- ID : :moid
- Max : 24
- Meta : {:hint "24-char MongoDB string id"}
- Min : 24
- Parent ID : :diction/string
- Summary : {:id :moid, :type :string}
- Type : :string

<a name="phone"></a>

### Phone

- ID : :phone
- Max : 64
- Meta : {:sensible-values ["(555) 555-1212" "(213) 555-1761"]}
- Min : 10
- Parent ID : :diction/string
- Summary : {:id :phone, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="state"></a>

### State

- ID : :state
- Max : 2
- Meta : {:label "State", :description "State or province", :hint "Enter state/province", :sensible-values ["CA" "NY" "TX"]}
- Min : 2
- Parent ID : :diction/string
- Summary : {:id :state, :type :string, :label "State", :description "State or province", :referenced_by [:vendor]}
- Type : :string

<a name="subcategory"></a>

### Subcategory

- ID : :subcategory
- Max : 64
- Meta : {:sensible-values ["subcat1" "subcat2" "subcat99"]}
- Min : 0
- Parent ID : :diction/string
- Summary : {:id :subcategory, :type :string, :referenced_by [:item]}
- Type : :string

<a name="tag"></a>

### Tag

- ID : :tag
- Max : 12
- Min : 4
- Parent ID : :diction/string
- Summary : {:id :tag, :type :string}
- Type : :string

<a name="tags"></a>

### Tags

- ID : :tags
- Max : 8
- Min : 0
- Summary : {:id :tags, :type :vector, :element :tag, :referenced_by [:item :region]}
- Type : :vector
- Vector Of : :tag

<a name="tax_id"></a>

### Tax ID

- ID : :tax_id
- Max : 64
- Meta : {}
- Min : 0
- Parent ID : :diction/string
- Regex Pattern : \d{2}-\d{7}
- Summary : {:id :tax_id, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="unit_cost"></a>

### Unit Cost

- ID : :unit_cost
- Max : 1.7976931348623157E308
- Meta : {:sensible-values [1.23 6.99 1443.32]}
- Min : 0.0
- Parent ID : :diction/pos-double
- Summary : {:id :unit_cost, :type :double, :referenced_by [:item/vendor :item]}
- Type : :double

<a name="unit_cost_basis"></a>

### Unit Cost Basis

- Enum : #{"per_person" "per_unit"}
- ID : :unit_cost_basis
- Meta : {:default "stuff"}
- Summary : {:id :unit_cost_basis, :type :enum, :referenced_by [:item/vendor :item], :values ["per_person" "per_unit"]}
- Type : :enum

<a name="use_type"></a>

### Use Type

- Enum : #{"Off-Site" "Event" "Production"}
- ID : :use_type
- Summary : {:id :use_type, :type :enum, :referenced_by [:item], :values ["Production" "Off-Site" "Event"]}
- Type : :enum

<a name="visible_on_listing"></a>

### Visible On Listing

- ID : :visible_on_listing
- Parent ID : :diction/boolean
- Summary : {:id :visible_on_listing, :type :boolean, :referenced_by [:item]}
- Type : :boolean

<a name="zip"></a>

### Zip

- ID : :zip
- Max : 64
- Min : 0
- Parent ID : :diction/string
- Regex Pattern : \d{5}
- Summary : {:id :zip, :type :string, :referenced_by [:vendor]}
- Type : :string

<a name="geo_coordinates"></a>

### Geo/coordinates

- ID : :geo/coordinates
- Summary : {:id :geo/coordinates, :type :vector, :element :geo/polygon, :referenced_by [:area :service_area]}
- Type : :vector
- Vector Of : :geo/polygon

<a name="geo_polygon"></a>

### Geo/polygon

- ID : :geo/polygon
- Max : 1
- Min : 1
- Summary : {:id :geo/polygon, :type :vector, :element :long-lats}
- Type : :vector
- Vector Of : :long-lats

<a name="geo_type"></a>

### Geo/type

- Enum : #{"Multipolygon"}
- ID : :geo/type
- Summary : {:id :geo/type, :type :enum, :referenced_by [:area :service_area], :values ["Multipolygon"]}
- Type : :enum

<a name="item_vendors"></a>

### Item/vendors

- ID : :item/vendors
- Summary : {:id :item/vendors, :type :vector, :element :item/vendor, :referenced_by [:item]}
- Type : :vector
- Vector Of : :item/vendor

<a name="ref_region"></a>

### Ref/region

- Chars : abcdef0123456789
- ID : :ref/region
- Max : 24
- Meta : {:hint "24-char MongoDB string id", :reference :region}
- Min : 24
- Parent ID : :diction/string
- Summary : {:id :ref/region, :type :string, :referenced_by [:item/vendor]}
- Type : :string

<a name="ref_regions"></a>

### Ref/regions

- ID : :ref/regions
- Meta : {:reference :region}
- Summary : {:id :ref/regions, :type :vector, :element :ref/region, :referenced_by [:item]}
- Type : :vector
- Vector Of : :ref/region

<a name="ref_vendor"></a>

### Ref/vendor

- Chars : abcdef0123456789
- ID : :ref/vendor
- Max : 24
- Meta : {:hint "24-char MongoDB string id", :reference :vendor}
- Min : 24
- Parent ID : :diction/string
- Summary : {:id :ref/vendor, :type :string, :referenced_by [:item/vendor]}
- Type : :string

<a name="ref_vendors"></a>

### Ref/vendors

- ID : :ref/vendors
- Meta : {:reference :vendor}
- Summary : {:id :ref/vendors, :type :vector, :element :ref/vendor}
- Type : :vector
- Vector Of : :ref/vendor

<a name="vendor_name"></a>

### Vendor/name

- ID : :vendor/name
- Max : 30
- Meta : {:sensible-values ["Acme Hospitality" "Bars and Bells" "Frida's Good Eats"]}
- Min : 2
- Parent ID : :diction/string
- Summary : {:id :vendor/name, :type :string, :referenced_by [:vendor]}
- Type : :string

