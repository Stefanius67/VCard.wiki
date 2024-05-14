<a name="vcardaddress"></a>
Full name:     **\SKien\VCard\VCardAddress**    

---

### Class representing one address within a contact.

#### Add an address to a contact for writing:
Create a new instance of a `VCardAdress`, set its property and add the address
to a contact using `VCardContact::addAddress()`

#### Retrieve an address within a contact:
Use `VCardContact::getAddress()` to retrieve existing address within a given
contact.


**See Also:**
- [\SKien\VCard\VCardContact::addAddress()](Class-VCardContact#addaddress)
- [\SKien\VCard\VCardContact::getAddress()](Class-VCardContact#getaddress)





## Overview
| Method | Description |
|:---  |:---         |
| [getCity](#getcity) |Get city.|
| [getCountry](#getcountry) |Get country.|
| [getExtAddress](#getextaddress) |Get extended address (e.g. apartment or suite number).|
| [getPOBox](#getpobox) |Get post office box.|
| [getPostcode](#getpostcode) |Get postcode.|
| [getRegion](#getregion) |Get region.|
| [getStr](#getstr) |Get street.|
| [getType](#gettype) |Get type.|
| [isPreferred](#ispreferred) |Get preferred state.|
| [setCity](#setcity) |Set city.|
| [setCountry](#setcountry) |Set country.|
| [setExtAddress](#setextaddress) |Set extended address (e.g. apartment or suite number).|
| [setPOBox](#setpobox) |Set post office box.|
| [setPostcode](#setpostcode) |Set Postcode|
| [setPreferred](#setpreferred) |Set this address as preferred.|
| [setRegion](#setregion) |Set region.|
| [setStr](#setstr) |Set street.|
| [setType](#settype) |Set type.|

## Methods

### getCity
Get city.


```php
public VCardAddress::getCity() : string

```



**Return Type:** *string*

$strCity

[[go to top]](#vcardaddress)

---
### getCountry
Get country.


```php
public VCardAddress::getCountry() : string

```



**Return Type:** *string*

$strCountry

[[go to top]](#vcardaddress)

---
### getExtAddress
Get extended address (e.g. apartment or suite number).


```php
public VCardAddress::getExtAddress() : string

```



**Return Type:** *string*

$strRegion

[[go to top]](#vcardaddress)

---
### getPOBox
Get post office box.


```php
public VCardAddress::getPOBox() : string

```



**Return Type:** *string*

$strPOBox

[[go to top]](#vcardaddress)

---
### getPostcode
Get postcode.


```php
public VCardAddress::getPostcode() : string

```



**Return Type:** *string*

$strPostcode

[[go to top]](#vcardaddress)

---
### getRegion
Get region.


```php
public VCardAddress::getRegion() : string

```



**Return Type:** *string*

$strRegion

[[go to top]](#vcardaddress)

---
### getStr
Get street.


```php
public VCardAddress::getStr() : string

```



**Return Type:** *string*

$strStr

[[go to top]](#vcardaddress)

---
### getType
Get type.


```php
public VCardAddress::getType() : string

```



**Return Type:** *string*

$strType can b comma separated list of multiple types.

[[go to top]](#vcardaddress)

---
### isPreferred
Get preferred state.


```php
public VCardAddress::isPreferred() : bool

```



**Return Type:** *bool*

$bPreferred

[[go to top]](#vcardaddress)

---
### setCity
Set city.


```php
public VCardAddress::setCity(string $strCity) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCity` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setCountry
Set country.


```php
public VCardAddress::setCountry(string $strCountry) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCountry` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setExtAddress
Set extended address (e.g. apartment or suite number).


```php
public VCardAddress::setExtAddress(string $strExtAddress) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strExtAddress` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setPOBox
Set post office box.


```php
public VCardAddress::setPOBox(string $strPOBox) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPOBox` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setPostcode
Set Postcode


```php
public VCardAddress::setPostcode(string $strPostcode) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPostcode` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setPreferred
Set this address as preferred.


```php
public VCardAddress::setPreferred(bool $bPreferred) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `bPreferred` | **bool**  |  |


[[go to top]](#vcardaddress)

---
### setRegion
Set region.


```php
public VCardAddress::setRegion(string $strRegion) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRegion` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setStr
Set street.


```php
public VCardAddress::setStr(string $strStr) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strStr` | **string**  |  |


[[go to top]](#vcardaddress)

---
### setType
Set type.


```php
public VCardAddress::setType(string|string[] $type) : void

```
Any combination of the predefined types VCard::PREF, VCard::WORK, VCard::HOME
VCard::POSTAL, VCard::PARCEL, VCard::INTER or VCard::DOMESTIC can be set.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | **string &#124; string[]**  | one single type or an array of multiple types |


[[go to top]](#vcardaddress)

---

