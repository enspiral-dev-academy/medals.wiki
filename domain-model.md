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
* string photoUrl
* string cvUrl
* string email
* string phoneNumber
* string summary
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