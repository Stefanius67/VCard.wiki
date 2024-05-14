<a name="vcard"></a>
Full name:     **\SKien\VCard\VCard**    

---

### Base class to create or read vcard (.vcf) file.

A vcard file may contain multiple contacts.
- Creation of vCard Files Version <b>3.0</b> (RFC 2426)
- Import of vCard Files Version <b>2.1</b> and <b>3.0</b>

#### Create a VCard for writing:
Create an instance of `VCard`, add the desired `VCardContacts` to it and save
it as file with the `write()` method.

#### Retrieve contacts from an existing VCard file:
Open the file with the `read()` method and retrieve the containing contacts with
the `getContact()` method.

You can either iterate over all contacts from `0 ... getContactCount()` (instead
of getContactCount() the return value of `read()` can be used) or you can use
`getContactList()` to call up a list of names of all contacts contained so you be
able to access a specific contact.




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="pref">`PREF`|preferrred entry|
|<a name="work">`WORK`|information for work|
|<a name="home">`HOME`|information for home|
|<a name="postal">`POSTAL`|postal address|
|<a name="parcel">`PARCEL`|parcel address for delivery|
|<a name="inter">`INTER`|international address for delivery|
|<a name="domestic">`DOMESTIC`|domestic address for delivery|
|<a name="voice">`VOICE`|communication number: standard phone|
|<a name="cell">`CELL`|communication number: cellular phone|
|<a name="fax">`FAX`|communication number: facsimile device|
|<a name="msg">`MSG`|communication number: number has voice messaging support|
|<a name="video">`VIDEO`|communication number: video conferencing telephone number|
|<a name="pager">`PAGER`|communication number: paging device telephone number|
|<a name="bbs">`BBS`|communication number: bulletin board system telephone number|
|<a name="modem">`MODEM`|communication number: modem connected telephone number|
|<a name="car">`CAR`|communication number: car-phone telephone number|
|<a name="isdn">`ISDN`|communication number: ISDN service telephone number|
|<a name="pcs">`PCS`|communication number: <b>p</b>ersonal <b>c</b>ommunication <b>s</b>ervices telephone number|



## Overview
| Method | Description |
|:---  |:---         |
| [addContact](#addcontact) |Add contact to vcard file.|
| [getContact](#getcontact) |Get contact data.|
| [getContactCount](#getcontactcount) |Number of contacts the vcard containing.|
| [getContactList](#getcontactlist) |Get a named list of all contacts.|
| [getEncoding](#getencoding) |Get the encoding currently set.|
| [read](#read) |Read vcard - file.|
| [setEncoding](#setencoding) |Set the encoding for the file.|
| [write](#write) |Write vcard to file.|

## Methods

### addContact
Add contact to vcard file.


```php
public VCard::addContact(\SKien\VCard\VCardContact $oContact) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oContact` | **\SKien\VCard\VCardContact**  |  |


[[go to top]](#vcard)

---
### getContact
Get contact data.


```php
public VCard::getContact(int $i) : \SKien\VCard\VCardContact|null

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `i` | **int**  | index of the requested contact (`0 <= $i < getContactCount`) |

**Return Type:** *\SKien\VCard\VCardContact|null*

null, if index is out of the contact count

[[go to top]](#vcard)

---
### getContactCount
Number of contacts the vcard containing.


```php
public VCard::getContactCount() : int

```



**Return Type:** *int*



[[go to top]](#vcard)

---
### getContactList
Get a named list of all contacts.


```php
public VCard::getContactList() : string[]

```
The complete VCardContact object can be called up with the method
`getContact ()` via the corresponding index.


**Return Type:** *string[]*



[[go to top]](#vcard)

---
### getEncoding
Get the encoding currently set.


```php
public static VCard::getEncoding() : string

```



**Return Type:** *string*



[[go to top]](#vcard)

---
### read
Read vcard - file.


```php
public VCard::read(string $strFilename) : int

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |

**Return Type:** *int*

count of contacts imported

[[go to top]](#vcard)

---
### setEncoding
Set the encoding for the file.


```php
public static VCard::setEncoding(string $strEncoding) : void

```
For export:
- always use UTF-8 (default).
  only exception i found so far is MS-Outlook - it comes in trouble with german
  umlauts, so use 'Windows-1252' instead.
  please send note to s.kientzler@online.de if you found any further exceptions...

For import:
-  feel free to use your preferred charset (may depends on configuration of your system)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strEncoding` | **string**  |  |


[[go to top]](#vcard)

---
### write
Write vcard to file.


```php
public VCard::write(string $strFilename, bool $bTest = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string**  |  |
| `bTest` | **bool**  | output to browser for internal testing... |


[[go to top]](#vcard)

---

