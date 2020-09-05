### User Story 1: Email


***

As a future Polymail user, I need to be able to send multiple emails to my employees.


Priority: High


Risk: High

Core Feature

Story Points: 5


Sub Stories:

	I need to be able to send notify all of my employees for any reason.


Task Breakdown:


* Create a button for a new email

* Create a text box for the email body

* Create a send button to send the email

* Create a text box for the email address


Acceptance Test: 


* Press the “new email button”

* Write words in the body

* Write a valid email address

* Send the written email

* Confirm that the email was sent to the right address



### User Story 2: Attachments

***


I need to be able to send several types of files to my students as attachments.


Priority: High


Risk: Medium

Core Feature

Story Points: 2


Sub Stories:

	I need to be able to send multiple attachments


Task Breakdown:


* Create an “Add attachment” button

* Create a method to search the directory for the correct file


Acceptance Test:


* Create a new email

* Click the “Add attachment” button

* Add the correct file

* Send the email to the testing address

* Open the attachment from the testing email account



### User Story 3: Forwarding

***


I would like a new email service that allow me to forward messages.


Priority: High

Risk: Medium

Story Points: 1


Substory:

	It is much easier to manage communication if I can just forward emails instead of a writing a new email each time I need to send one.


Task Breakdown:


* Create “Forward” button to clone email

* Create an empty text box for the email address

* Create a space for new characters for the cloned email


Acceptance Test:


* Select a saved email

* Click “Forward”

* Write “Hello World” in new space in email

* Write valid address in the email address text box

* Send email to the testing email account

* Open email with the testing email account



### User Story 4: Searching

***


I get too many emails a day, so I would like to be able to search for specific emails for long, ongoing projects.


Priority: High

Risk: Medium

Story Points: 2


Sub Stories:

	I need to be able to find old emails at any time for my work.
	

Task Breakdown:


* Create an empty text box

* Write an algorithm that searches for matching characters

* Program the emails list to display any matching emails


Acceptance Test:


* Create a few different emails, two having the word “Checkout”

* Type the word “Checkout” in the search text box.





### User Story 5: Email

***


I want a secure email with a login requirement.


Priority: High

Risk: High

Core Feature

Story Points: 5


Sub Stories:

	We need a secure means of communicating with anyone.


Task Breakdown:


* Create a window for a new account

* Create a text box for username

* Create a text box for the password

* Create a button to save the information as a new account

* Create the login window

* Create the text box for username

* Create the text box for password

* Write an algorithm that checks if both inputs match any saved accounts

* Create a “Sign in” button

* Write a program that closes that window and opens the email client if it matches

* Write a program that deletes the inputs and returns “incorrect” if no matches.


Acceptance Test: 


* Create account with username adam@polymail.com with password “Eve”

* Insert adam@polymail.com and “steve” respectively

* Click the “Sign in” button

* Insert adam@polymail.com and “Eve” in respectively

* Click “Sign in” button


