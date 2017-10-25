# 1. Go to your [index.html file](https://github.com/jamescmcroberts/maryluke/blob/master/index.html) and find the page code relevant to the Contact Form
- Scroll down and look for `<!--BEGIN CONTACT SECTION-->` or Control + F to find it
- Nested in `<div class="contact">` is an element called `<div id="contact-area">`. Within that `<div>` you will see
***

<form action="http://formspree.io/mcluke1202@gmail.com" method="POST">
	<label for="Name">Name:</label>
		<input type="text" name="Name" id="Name" required placeholder="Enter a name"/>
	<label for="City">City:</label>
		<input type="text" name="City" id="City" required placeholder="Enter a city"/>
	<label for="Email">Email:</label>
		<input type="email" name="Email" id="Email" required placeholder="Enter a valid email address"/>
	<label for="Message">Message:</label>
		<textarea name="Message" rows="20" cols="20" id="Message" required placeholder="Enter a message"></textarea>
	<input type="submit" name="submit" value="Submit" class="submit-button" />
</form>	

2. Notice the format for each field
- `<label>` names the field, while `<input>` is the actual field the user will fill with content
- If you want to add any more fields, use the template below:

***

<label for="Question_Title">Question_Title:</label>
