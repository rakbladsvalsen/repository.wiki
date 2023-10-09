There are a few different basic entities (or objects) in the repository that you must get acquainted with before doing anything at all.

# Users

Users are one of the basic building blocks of the repository. There are two types of user:

- `admin`s: have god-like superpowers in the repository and can create, query, modify and destroy to their heart's desire. They can do everything except for just one thing: they cannot delete another superuser (unless this is configured).
- regular users: regular users are basically useless unless granted permissions by an admin.

Users are authenticated using an username and password. Upon successful authentication, the system grants an ephemeral JSON Web Token (JWT) that users can use to perform various actions throughout the system, depending on their user type and assigned permissions.

# Formats

Formats are, as the name suggests, _schemas_ that describe the data that will be stored on the system's database. Formats are made up of the following items:

- A unique name.
- A _friendly_, human-readable description.
- A schema: a list of unique column names, data types and optionally regex validations, which will describe the future data.

Creating a format allows you to save normalized, and potentially validated data into the system if you use the regex validation feature.

# Format Entitlements

A format entitlement is simply a 1:1 relationship that maps a format to a user. This relationship allows that user to have varying levels of access to the mapped format: read only (RO), write only (WO) or a mix of both (RW)

Entitlements have no effects on admin users: they can already read and write ALL formats.

# Upload session(s)

Upload sessions are created when you save one or more entries into a format. These upload sessions always associate at least one record to a particular point in time. 
This is done to associate potentially thousands of entries to a particular upload session.

# Records

Records are the heart of this solution. A record is, as the name suggests, a record is just a record, an individual piece of information. 

When you upload data into a format (usually in a list of _records_), the system takes that list and converts each item into an individual record. 

You can then query all this data using the RESTful interface. The interface allows you to query the records using quite a lot of filters.



