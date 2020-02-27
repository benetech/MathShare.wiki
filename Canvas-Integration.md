Canvas integration can be done using 2 major flows:
1) Access Token
Access token needs to be created by each user and configured into MathShare. Process for creating a token is documented here: https://community.canvaslms.com/docs/DOC-16005-42121018197
Disadvantage: The creation of the access token and its setup in MathShare is a manual step for the user
Advantage: We don't need to control which user can access which institutes canvas lms, users have flexibility of setting up multiple institutes on their own.

2) OAuth
OAuth needs setup of Developer keys by Admin, its process is documented here: https://canvas.instructure.com/doc/api/file.developer_keys.html
Here for each institute a client id and secret needs to be generated and configured in MathShare, also we will need a way to map the users of the institute to their MathShare account. Here the student will be redirected using an OAuth flow similar to Google or Azure.
Disadvantage: If a teacher using Canvas LMS wants to use MathShare, they will need to wait for the admin to generate the developer keys and configure it into MathShare.
Advantage: Teachers & Students don't need to configure their individual keys