# Older changes
## 4.0.0 (2025-03-06)

NodeJS >= 20.x and js-controller >= 6 is required

* (@klein0r) Replace webcal url with http (for iCloud)

## 3.1.0 (2024-11-19)

* (@simatec) Responsive Design added
* (@klein0r) Updated dependencies

[Older changelogs can be found there](CHANGELOG_OLD.md)## Credits

[Logo by herbanu](https://pixabay.com/de/vectors/geburtstag-karte-cele-feier-design-3148707/)

## 3.0.1 (2024-06-26)

* (@klein0r) Fixed value of nextWeekday in states

## 3.0.0 (2024-05-13)

NodeJS >= 18.x and js-controller >= 5 is required

* (klein0r) Skipping invalid ical events (e.g. not recurring yearly)

[Older changelogs can be found there](CHANGELOG_OLD.md)

## 2.4.1 (2023-10-30)

* (klein0r) Added warnings if birthday event is not recurring

## 2.4.0 (2023-10-25)

NodeJS 16.x is required

* (klein0r) Added icons in admin tabs

## 2.3.1 (2023-06-16)

* (klein0r) Added current age text to JSON

## 2.3.0 (2023-06-16)

* (klein0r) Added JSON and count for each month
* (klein0r) Added current age as text

## 2.2.2 (2023-05-01)

* (klein0r) Warn if a birthday with the same name has already been added
* (klein0r) Code optimization

## 2.2.1 (2023-02-13)

NodeJS 14.5 is required

* (klein0r) Allow spaces in text separator
* (klein0r) Added Ukrainian language

## 2.2.0 (2022-12-12)

* (klein0r) Dropped Admin 5 support
* (klein0r) Added Ukrainian language

## 2.1.0 (2022-05-31)

* (klein0r) Added username and password option for iCal

## 2.0.0 (2022-05-16)

NodeJS 14.x is required (NodeJS 12.x is EOL)

* (klein0r) Added next significant birthdays
* (klein0r) Allow to use local ical files by path
* (klein0r) Updated depedency for js-controller to 4.0.15

## 1.2.1 (2022-04-08)

* (klein0r) Removed tsdav
* (klein0r) Allow carddav url without valid certificate (configurable)

## 1.2.0 (2022-03-04)

* (klein0r) Dropped "node-ical" dependency and parse events directly
* (klein0r) Stop scheduled adapter instance in any case and report errors

## 1.1.3 (2022-02-27)

* (klein0r) Stop adapter when everything was processed (with timeout)

## 1.1.2 (2022-02-27)

* (klein0r) Stop adapter when everything was processed

## 1.1.1 (2022-02-25)

* (klein0r) CardDAV password config is not a clear text anymore

## 1.1.0 (2022-02-24)

* (klein0r) Added CardDAV support

## 1.0.0 (2022-02-10)

* (klein0r) Updated state roles
* (klein0r) Added hint for Admin 4 configuration
* (klein0r) Fixed translations

## 0.2.0 (2022-01-06)

* (klein0r) Added option to ignore certificate errors

## 0.1.8 (2022-01-03)

* (klein0r) Birthdays on 29th of February create NaN objects
* (klein0r) Added check for empty names
* (klein0r) Added date checks

## 0.1.7 (2021-12-23)

* (klein0r) Added defaults for birthdays table

## 0.1.6 (2021-11-18)

* (klein0r) Require new version for translated instance objects
* (klein0r) Fixed timeout handling

## 0.1.5 (2021-11-15)

* (klein0r) Updated internal state handling

## 0.1.4 (2021-11-14)

* (klein0r) Translated all objects

## 0.1.3 (2021-11-07)

* (klein0r) Format dates using ioBrokers configured formats

## 0.1.2 (2021-11-06)

* (klein0r) Fixed missing translations

## 0.1.1 (2021-11-05)

* (klein0r) Added custom date format
* (klein0r) Added custom next separator

## 0.1.0 (2021-11-05)

* (klein0r) Admin 5 Support

## 0.0.3 (2021-03-23)

* (klein0r) Added next and nextAfter birthdays

## 0.0.2 (2021-03-23)

* (klein0r) Added more objects and states

## 0.0.1 (2020-12-28)

* (klein0r) initial release
