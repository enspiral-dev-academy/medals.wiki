User

* hasOne Account
* hasOne UserType
* boolean isVisible

Account (credentials) TODO

AdminUser

* boolean verified

GradUser

* hasOne Profile

<hr>

Profile

* string fullName
* string photo (url)
* string email
* string phoneNumber
* string summary (paragraph)
* hasMany Highlights
* hasMany Links
* hasMany Tags

Highlight (bullets of accomplishments, projects, etc)

* belongsTo Profile
* string text

Link (github, projects, etc)

* belongsTo Profile
* string url

Tag (languages, platforms, libraries, etc)

* belongsTo Profile
* string value