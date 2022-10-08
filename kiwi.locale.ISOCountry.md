The ISOCountry object holds country information such as Name and ISO 3166 code for a specific country. Kiwi features a list with all 248 ISO countries that can be found at Locale.getISOCountries()

## ISOCountry.getName() 
```freebasic
function ISOCountry.getName() as String
```
Returns a name for this country that is appropriate for display to the user.

## ISOCountry.getISOCode()
```freebasic
function ISOCountry.getISOCode() as String
```
Returns the 2-letter country code defined in ISO 3166.

## ISOCountry.getISO3Code()
```freebasic
function ISOCountry.getISO3Code() as String
```
Returns a three-letter abbreviation for this locale's country.

# ISOCountry Examples
### Get a list of all ISO countries
The following example code creates a list with 248 countries ISO information and prints them to the console.

```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\locale.bi" ' Include Kiwi Locale package

' Always use byref to read Locale.getISOCountries()
Dim byref isoCountries as ArrayList(ISOCountry) = Locale.getISOCountries()

for i as Integer = 0 to isoCountries.size() - 1
	print isoCountries.get(i).getName() & ", " & isoCountries.get(i).getISOCode()& ", " & isoCountries.get(i).getISO3Code()
next
```

**Output:**
```
Afghanistan, AF, AFG
Aland Islands, AX, ALA
Albania, AL, ALB
Algeria, DZ, DZA
American Samoa, AS, ASM
...
...
...
Ukraine, UA, UKR
United Arab Emirates, AE, ARE
United Kingdom, GB, GBR
United States, US, USA
Uruguay, UY, URY
Uzbekistan, UZ, UZB
Vanuatu, VU, VUT
Vatican City, VA, VAT
Venezuela, VE, VEN
Vietnam, VN, VNM
Wallis & Futuna, WF, WLF
Western Sahara, EH, ESH
Yemen, YE, YEM
Zambia, ZM, ZMB
Zimbabwe, ZW, ZWE
```


