<a name="vcardcontact"></a>
Full name:     **\SKien\VCard\VCardContact**    

---

### Class representing all data to one contact.

Each contact may contains multiple
- addresses
- communication numbers
- e-mail addresses
- homepages
- categories

#### Add a contact to a VCard for writing:
Create a new instance of a `VCardContact`, set all properties and add the contact
to a vcard using `VCard::addContact()`

#### Retrieve a contact after read VCard file:
Use `VCard::getContactList()` to retrieve list (array) of all contacts within the vcard.
Use `VCard::getContact()` to retrieve existing contact within vcard.


**See Also:**
- [\SKien\VCard\VCard::addContact()](Class-VCard#addcontact)
- [\SKien\VCard\VCard::getContactList()](Class-VCard#getcontactlist)
- [\SKien\VCard\VCard::getContact()](Class-VCard#getcontact)



## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="ms_female">`MS_FEMALE`|gender: female (Microsoft specific)|
|<a name="ms_male">`MS_MALE`|gender: male (Microsoft specific)|
|<a name="dt_string">`DT_STRING`|Date type: string|
|<a name="dt_unix_timestamp">`DT_UNIX_TIMESTAMP`|Date type: unix timestamp|
|<a name="dt_object">`DT_OBJECT`|Date type: DateTime - Object|



## Overview
| Method | Description |
|:---  |:---         |
| [addAddress](#addaddress) |Add address.|
| [addCategory](#addcategory) |Add a category.|
| [addEMail](#addemail) |Add mail address.|
| [addHomepage](#addhomepage) |Add homepage|
| [addPhone](#addphone) |Add phone number.|
| [getAddress](#getaddress) |Get address.|
| [getAddressCount](#getaddresscount) |Number of addresses the contact contains.|
| [getCategories](#getcategories) |Return Categories separated by comma.|
| [getCategoriesCount](#getcategoriescount) |Number of categories contained.|
| [getCategory](#getcategory) |Get category for given index.|
| [getDateOfBirth](#getdateofbirth) |Get date of birth.|
| [getEMail](#getemail) |Get EMail addres at given index.|
| [getEMailCount](#getemailcount) |Number of email addresses contained.|
| [getFirstName](#getfirstname) |Get firstname.|
| [getGender](#getgender) |Get gender.|
| [getHomepage](#gethomepage) |Get homepage for given index.|
| [getHomepageCount](#gethomepagecount) |Number of homepages contained.|
| [getLastName](#getlastname) |Get lastname.|
| [getName](#getname) |Get full name.|
| [getNickName](#getnickname) |Get nickname.|
| [getNote](#getnote) |Get annotation.|
| [getOrganisation](#getorganisation) |Get name of the organisation.|
| [getPhone](#getphone) |Get phone number.|
| [getPhoneCount](#getphonecount) |Count of phone numbers.|
| [getPortraitBlob](#getportraitblob) |Get the image as base64 encoded string.|
| [getPosition](#getposition) |Get position, job title or function within the organisation.|
| [getPrefix](#getprefix) |Get (honorific) name prefix.|
| [getRole](#getrole) |Get role, occupation or business category within the organisation.|
| [getSection](#getsection) |Get section or organizational unit within the organisation.|
| [getSuffix](#getsuffix) |Get (honorific) name suffix.|
| [savePortrait](#saveportrait) |Save portrait as file.|
| [setDateOfBirth](#setdateofbirth) |Set date of birth.|
| [setGender](#setgender) |Set the gender.|
| [setHomepage](#sethomepage) |Set homepage|
| [setName](#setname) |Set the full name.|
| [setNickName](#setnickname) |Set nickname.|
| [setNote](#setnote) |Set annotation.|
| [setOrganisation](#setorganisation) |Set name of the organisation.|
| [setPortraitBlob](#setportraitblob) |Set portrait from base64 encoded image data.|
| [setPortraitFile](#setportraitfile) |Set portrait from image file.|
| [setPosition](#setposition) |Set position, job title or function within the organisation.|
| [setPrefix](#setprefix) |Set (honorific) name prefix.|
| [setRole](#setrole) |Set role, occupation or business category within the organisation.|
| [setSection](#setsection) |Set section or organizational unit within the organisation.|
| [setSuffix](#setsuffix) |Set (honorific) name suffix.|

## Methods

### addAddress
Add address.


```php
public VCardContact::addAddress(\SKien\VCard\VCardAddress $oAddress, bool $bPreferred) : void

```
Only one address should be marked as preferred.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oAddress` | **\SKien\VCard\VCardAddress**  |  |
| `bPreferred` | **bool**  | mark address as preferred. |


[[go to top]](#vcardcontact)

---
### addCategory
Add a category.


```php
public VCardContact::addCategory(string $strCategory) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCategory` | **string**  |  |


[[go to top]](#vcardcontact)

---
### addEMail
Add mail address.


```php
public VCardContact::addEMail(string $strEMail, bool $bPreferred) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strEMail` | **string**  | valid e-mail address |
| `bPreferred` | **bool**  | mark e-mail as preferred |


**See Also:**
- <a target="_blank" href="https://datatracker.ietf.org/doc/html/rfc2426#section-3.3.2">https://datatracker.ietf.org/doc/html/rfc2426#section-3.3.2</a> 

[[go to top]](#vcardcontact)

---
### addHomepage
Add homepage


```php
public VCardContact::addHomepage(string $strHomepage) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strHomepage` | **string**  |  |


[[go to top]](#vcardcontact)

---
### addPhone
Add phone number.


```php
public VCardContact::addPhone(string $strPhone, string|string[] $type, bool $bPreferred) : void

```
Use to set a communication number (phone, mobile, FAX, ...). <br/>
Any combination of the predefined communication number constants plus the definition
HOME or WORK can be specified as the type. <br/>
Multiple numbers of the same type can be set within one contact.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPhone` | **string**  | the number (SHOULD conform to the semantics of E.164 / X.121) |
| `type` | **string &#124; string[]**  | one single type or an array of multiple types |
| `bPreferred` | **bool**  | mark number as preferred |


**See Also:**
- [VCard communication number constants](Class-VCard#constants)
- <a target="_blank" href="https://datatracker.ietf.org/doc/html/rfc2426#section-3.3.1">https://datatracker.ietf.org/doc/html/rfc2426#section-3.3.1</a> 
- <a target="_blank" href="https://en.wikipedia.org/wiki/E.164">https://en.wikipedia.org/wiki/E.164</a> 
- <a target="_blank" href="https://www.itu.int/rec/T-REC-X.121-200010-I/en">https://www.itu.int/rec/T-REC-X.121-200010-I/en</a> 

[[go to top]](#vcardcontact)

---
### getAddress
Get address.


```php
public VCardContact::getAddress(int|string $i) : \SKien\VCard\VCardAddress|null

```
An address can be referenced by index or by type. <br/>
For Type requests (=> $i non numeric value): <ul>
<li> The first address matches specified type is used (contact may contains multiple
     addresses of same type)  </li>
<li> If VCard::PREF is requested, the first preferred address in contact used (even
     if more than one is defined as preferred), if no preferred address found, the
     first address within the contact will be returned!   </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int &#124; string**  | reference to address (int => index, string => type) |

**Return Type:** *\SKien\VCard\VCardAddress|null*

valid address object or null, if not found

[[go to top]](#vcardcontact)

---
### getAddressCount
Number of addresses the contact contains.


```php
public VCardContact::getAddressCount() : int

```



**Return Type:** *int*



[[go to top]](#vcardcontact)

---
### getCategories
Return Categories separated by comma.


```php
public VCardContact::getCategories() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getCategoriesCount
Number of categories contained.


```php
public VCardContact::getCategoriesCount() : int

```



**Return Type:** *int*



[[go to top]](#vcardcontact)

---
### getCategory
Get category for given index.


```php
public VCardContact::getCategory(int $i) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int**  | index (`0 <= $i < self::getCategoriesCount()`) |

**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getDateOfBirth
Get date of birth.


```php
public VCardContact::getDateOfBirth(int $iType = self::DT_STRING, string $strFormat = 'Y-m-d') : string|int|\DateTime

```
The return type can be specified in the `$iType`parameter: <ul>
<li><b> self::DT_STRING (default):</b> Date as String in f´the format set with `$strFormat`param (default = 'Y-m-d') </li>
<li><b> self::DT_UNIX_TIMESTAMP:</b> Date as unix timestamp</li>
<li><b> self::DT_OBJECT:</b> Date as DateTime object </li></ul>

if the property is not set in the contact method returns: <ul>
<li><b> self::DT_STRING:</b> empty string </li>
<li><b> self::DT_UNIX_TIMESTAMP:</b> integer 0</li>
<li><b> self::DT_OBJECT:</b> null </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iType` | **int**  | self::DT_STRING (default), self::DT_UNIX_TIMESTAMP or self::DT_OBJECT |
| `strFormat` | **string**  | Date format compliant to DateTime::format() (default 'Y-m-d') |

**Return Type:** *string|int|\DateTime*



**See Also:**
- <a target="_blank" href="https://datatracker.ietf.org/doc/html/rfc2426#section-3.1.5">https://datatracker.ietf.org/doc/html/rfc2426#section-3.1.5</a> 
- <a target="_blank" href="https://www.php.net/manual/en/datetime.format.php">https://www.php.net/manual/en/datetime.format.php</a> 

[[go to top]](#vcardcontact)

---
### getEMail
Get EMail addres at given index.


```php
public VCardContact::getEMail(int $i) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int**  | index (`0 <= $i < self::getEMailCount()`) |

**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getEMailCount
Number of email addresses contained.


```php
public VCardContact::getEMailCount() : int

```



**Return Type:** *int*



[[go to top]](#vcardcontact)

---
### getFirstName
Get firstname.


```php
public VCardContact::getFirstName() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getGender
Get gender.


```php
public VCardContact::getGender() : string

```
M: "male"
F: "female"
O: "other"
N: "none or not applicable"
U: "unknown"


**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getHomepage
Get homepage for given index.


```php
public VCardContact::getHomepage(int $i = -1) : string

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int**  | index (`0 <= $i < self::getHomepageCount()`) |

**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getHomepageCount
Number of homepages contained.


```php
public VCardContact::getHomepageCount() : int

```



**Return Type:** *int*



[[go to top]](#vcardcontact)

---
### getLastName
Get lastname.


```php
public VCardContact::getLastName() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getName
Get full name.


```php
public VCardContact::getName() : string

```
`$strFirstName` followed by `$strLastName` separeted by blank.


**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getNickName
Get nickname.


```php
public VCardContact::getNickName() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getNote
Get annotation.


```php
public VCardContact::getNote() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getOrganisation
Get name of the organisation.


```php
public VCardContact::getOrganisation() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getPhone
Get phone number.


```php
public VCardContact::getPhone(int|string $i) : array<string,string>|null

```
Requested number can be referenced by index or type. <br/>
For index request: `0 <= $i < self::getPhoneCount()` <br/>
For type requests (=> $i non numeric value): <ul>
<li> first phone matches specified type is used (contact may contains multiple phone numbers of same type) </li>
<li> if VCard::PREF specified, first number in contact used, if no preferred item found </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int &#124; string**  | reference to address (int => index, string => type) |

**Return Type:** *array&lt;string,string&gt;|null*



[[go to top]](#vcardcontact)

---
### getPhoneCount
Count of phone numbers.


```php
public VCardContact::getPhoneCount() : int

```



**Return Type:** *int*



[[go to top]](#vcardcontact)

---
### getPortraitBlob
Get the image as base64 encoded string.


```php
public VCardContact::getPortraitBlob() : string

```



**Return Type:** *string*

base64 encoded image

[[go to top]](#vcardcontact)

---
### getPosition
Get position, job title or function within the organisation.


```php
public VCardContact::getPosition() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getPrefix
Get (honorific) name prefix.


```php
public VCardContact::getPrefix() : string

```
i.E. 'Dr.', 'Prof.', ...


**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getRole
Get role, occupation or business category within the organisation.


```php
public VCardContact::getRole() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getSection
Get section or organizational unit within the organisation.


```php
public VCardContact::getSection() : string

```



**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### getSuffix
Get (honorific) name suffix.


```php
public VCardContact::getSuffix() : string

```
i.E. 'Jr.', 'M.D.', ...


**Return Type:** *string*



[[go to top]](#vcardcontact)

---
### savePortrait
Save portrait as file.


```php
public VCardContact::savePortrait(string $strFilename) : void

```
Supportet types are JPG, PNG, GIF and BMP
The type depends on the fileextension. If no extensiomnm given, the
type of the imported image will be used.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setDateOfBirth
Set date of birth.


```php
public VCardContact::setDateOfBirth(string|int|\DateTime $DateOfBirth) : void

```
Accepts string (format YYYY-MM-DD), int (unixtimestamp) or DateTime - object

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `DateOfBirth` | **string &#124; int &#124; \DateTime**  |  |


[[go to top]](#vcardcontact)

---
### setGender
Set the gender.


```php
public VCardContact::setGender(string $strGender) : void

```
There are different posibilities:
X-WAB-GENDER     MS-extension    '1':Female, '2':Male, '9':Unknown
X-GENDER         Extension       'Female', 'Male'

GENDER           vCard v4.0      A single letter
     - M: "male"
     - F: "female"
     - O: "other"
     - N: "none or not applicable"
     - U: "unknown".

So we accept everything of this know variants and convert it
to the v4.0 single letter
when we build the data.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strGender` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setHomepage
Set homepage


```php
public VCardContact::setHomepage(string $strHomepage) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strHomepage` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setName
Set the full name.


```php
public VCardContact::setName(string $strLastName, string $strFirstName) : void

```
For companies just leave one of the params blank!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLastName` | **string**  |  |
| `strFirstName` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setNickName
Set nickname.


```php
public VCardContact::setNickName(string $strNickName) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strNickName` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setNote
Set annotation.


```php
public VCardContact::setNote(string $strNote) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strNote` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setOrganisation
Set name of the organisation.


```php
public VCardContact::setOrganisation(string $strOrganisation) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strOrganisation` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setPortraitBlob
Set portrait from base64 encoded image data.


```php
public VCardContact::setPortraitBlob(string $blobPortrait) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `blobPortrait` | **string**  | base64 encoded image |


[[go to top]](#vcardcontact)

---
### setPortraitFile
Set portrait from image file.


```php
public VCardContact::setPortraitFile(string $strFilename) : void

```
Supported types are JPG, PNG, GIF and BMP. <br/>
> <b>Note: </b></br>
> For transparency the image type itself MUST support transparency (PNG, GIF)
> and when reading a portrait, it MUST be saved in the same image format!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setPosition
Set position, job title or function within the organisation.


```php
public VCardContact::setPosition(string $strPosition) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPosition` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setPrefix
Set (honorific) name prefix.


```php
public VCardContact::setPrefix(string $strPrefix) : void

```
i.E. 'Dr.', 'Prof.', ...

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPrefix` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setRole
Set role, occupation or business category within the organisation.


```php
public VCardContact::setRole(string $strRole) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strRole` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setSection
Set section or organizational unit within the organisation.


```php
public VCardContact::setSection(string $strSection) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSection` | **string**  |  |


[[go to top]](#vcardcontact)

---
### setSuffix
Set (honorific) name suffix.


```php
public VCardContact::setSuffix(string $strSuffix) : void

```
i.E. 'Jr.', 'M.D.', ...

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strSuffix` | **string**  |  |


[[go to top]](#vcardcontact)

---

