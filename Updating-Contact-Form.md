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
- If you want to add any more fields, copy the template below:

***

<label for="Question_Title">Question_Title:</label>
	<input type="text" name="Question_Title" id="Question_Title" />

- Replace `Question_Title` with the question you'd like to add. 

3. Some Configurable options for each field
- the `for`, `name` and `id` fields MUST ALL MATCH 100%. Otherwise the form may not submit or will be submitted with improper data.
- Want any field to be required for submission? Add `required` somewhere in the input field separated by spaces.
- Want any field to have a placeholder (text that is pre-filled into the field)? add placeholder="FILL ME OUT"
- Want a Radio button? Change the input `type="radio"`. The default states will be unchecked, unless you add `checked` in the field.
- Want a checkbox? Change the input `type="checkbox"`
- Don't want it to be a text field? You have several options: `text` (text box), `textarea` (big text box), `submit` (Submit button), `password` (*****), `radio` (Radio buttons), `checkbox` (Checkbox buttons), 'tel' (Phone #), `url` (URL), etc.


4. Once you've set up the configurable options, create a new line in the form and paste your new label and input into the `<form>` field where you'd prefer. 
- It goes in Chronological order: Name, City, Email, Message, Submit Button
- We're going to save the changes to example.html instead for you to see an example. I'm adding two fields: Occupation, Phone #, and a contact preferences option.

***
	<form action="http://formspree.io/mcluke1202@gmail.com" method="POST">
		<label for="Name">Name:</label>
			<input type="text" name="Name" id="Name" required placeholder="Enter a name">
		<label for="Phone">Phone #:</label>
			<input type="tel" name="Phone" id="Phone" placeholder="Enter a phone number:">
		<label for="Occupation">Occupation:</label>
			<label id="special-input"><input type="checkbox" name="Occupation" value="Tech">Tech</label>
			<label id="special-input"><input type="checkbox" name="Occupation" value="Art" checked>Art</label>
			<label id="special-input"><input type="checkbox" name="Occupation" value="Other" >Other</label>
		<label for="City">City:</label>
			<input type="text" name="City" id="City" required placeholder="Enter a city">
		<label for="Email">Email:</label>
			<input type="email" name="Email" id="Email" required placeholder="Enter a valid email address"/>
		<label for="Message">Message:</label>
			<textarea name="Message" rows="20" cols="20" id="Message" required placeholder="Enter a message"></textarea>
		<label for="Preference">Preferred Contact Method:</label>	
			<label id="special-input"><input type="radio" value="Phone" id="Phone" name="Preference">Phone</label>
			<label id="special-input"><input type="radio" value="Email" id="Email" name="Preference">Email</label>	
			<input type="submit" name="submit" value="Submit" class="submit-button" />
	</form>		

5. Once the fields have all been added, fill the `Edit Message` and click Save Page
- All set! You should see the changes reflected within minutes on your site. Go to <http://www.maryluke.com/example.html> to see the one from step #4