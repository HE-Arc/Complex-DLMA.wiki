NtH = Nice to Have

Certains contrôleurs, certaines vues et routes sont définis par Laravel directement et certains d'entre eux peuvent être adaptés à nos besoins.  
Une liste regroupant certains contrôleurs et routes définis par Laravel et que nous utilisons : https://stackoverflow.com/questions/39196968/laravel-5-3-new-authroutes

Lorsque quelque chose provient de Laravel de base, cela est clairement indiqué à côté.

## Contrôleurs
* answered DLMAs
* create DLMA
* index
* my DLMAs
* dashboard --> (home --> laravel)
* login --> laravel
* register --> laravel
* resetPassword --> laravel
* verification --> laravel
* forgotPassword --> laravel
* logout --> laravel

## Routes
* Auth::routes() --> laravel
* /
* /{question_id}
* /dashboard
* /create_dlma
* /my_dlmas
* /answered_dlmas
* /next_question
* /specific_question
* /dispatch_request
* /delete_choice (NtH)
* /update_choice (NtH)
* /post_comment
* /delete_comment (NtH)
* /update_comment (NtH)

## Modèles
* User
* Question
* Choice
* Comment
* Answer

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
* answer_users_modal
* ask_users_modal

### layouts --> laravel
* app --> vue par défaut

### pages
* index
* answered_dlmas
* create_dlma
* my_dlmas

### partial views
* question_choice
* question_comments
* question_comments_counter
* question_description
* quesiton_header
* question_username