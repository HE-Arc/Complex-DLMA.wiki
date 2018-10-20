NtH = Nice to Have

Certains contrôleurs, certaines vues et routes sont définis par Laravel directement et certains d'entre peuvent être adaptés à nos besoins.  
Une liste regroupant certains contrôleurs et routes définis par Laravel et que nous utilisons : https://stackoverflow.com/questions/39196968/laravel-5-3-new-authroutes

Lorsque quelque chose provient de Laravel de base, cela est clairement indiqué à côté.

## Contrôleurs
* pages
* dashboard --> (home --> laravel)
* login --> laravel
* register --> laravel
* resetPassword --> laravel
* verification --> laravel
* forgotPassword --> laravel
* logout --> laravel

## Routes
* Auth::routes() --> laravel
* / => home
* /dashboard => dashboard
* /create_dlma => create_dlma
* /add_choice => add_choice
* /delete_choice => delete_choice --> (NtH)
* /update_choice => update_choice --> (NtH)
* /add_comment => add_comment
* /delete_comment => delete_comment --> (NtH)
* /update_comment => update_comment --> (NtH)

## Modèles
* User
* Question

## Vues
* dashboard --> (home --> laravel)

### auth --> laravel
* email
* reset
* login
* register
* verify

### inc
* navbar
* header
* footer

### layouts --> laravel
* app --> vue par défaut

### pages
* index
* create_dlma