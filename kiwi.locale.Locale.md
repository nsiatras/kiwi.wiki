Until now locale is a static object that holds information for ISO countries. In future it will be used for user defined locales.

## Locale.getISOCountries()
```freebasic
static function Locale.getISOCountries() byref as ArrayList(ISOCountry)
```
Returns an ArrayList with all ISO countries

**Example:**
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

## Locale.getCountry()
```freebasic
static function Locale.getCountry(iso as String) as ISOCountry
```
Returns the ISO Country with the give ISO 3166 code

**Example:**
```freebasic
#include once "kiwi\kiwi.bi"
#include once "kiwi\locale.bi" ' Include Kiwi Locale package

Dim country as ISOCountry = Locale.getCountry("US")
print "Country Name:        " & country.getName()
print "3166 ISO Code:       " & country.getISOCode()
print "3 letter ISO Code:   " &country.getISO3Code()
```
**Output:**
```
Country Name:        United States
3166 ISO Code:       US
3 letter ISO Code:   USA
```