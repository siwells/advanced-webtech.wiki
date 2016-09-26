# Quick & Dirty Solution using a Personal Access Token

For this solution we can generate an access token at the Github website which is then used to access your repository instead of a password. This is not the most secure solution, anybody who has your token can access your repo, but is quick and dirty so fulfills the tital of this section. 

Log in to Github and navigate to your settings then select "Personal access tokens". 

Click the "Generate new token" button then select only the "public_repo" option then click the "Generate token" button. A new token will be genereated and displayed on screen.
Copy your new token into a text file ready to use. Also, keep a copy of your token because once you navigate away from that Github web page then you will never see the token again for security reasons. 
Now you need to clone your repo from github using the HTTPS method but before you do so you will need to edit the address to insert your new token. Our default clone URL, copied from Github, looks something like this (obviously with your own username and git repo name instead):

       https://github.com/siwells/teaching_set09103.git

and we need to alter this to the following:

       https://<username>:<token>@github.com/siwells/teaching_set09103.git

where <username> is replaced by your github username and <token> is replaced by your freshly generated token.

You can now use this clone URL to actually clone your repo, e.g.

       git clone https://<username>:<token>@github.com/siwells/teaching_set09103.git


 