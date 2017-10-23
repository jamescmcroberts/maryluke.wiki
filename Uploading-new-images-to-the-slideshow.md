# Notes

Adding a new slideshow image 
1. First, upload the image to GitHub [Screenshot](https://github.com/jamescmcroberts/maryluke/blob/master/images/Tutorial2.png)
- Go to the [Gallery Folder](https://github.com/jamescmcroberts/maryluke/tree/master/images/gallery) of the repository
- Drag the file into the folder on GitHub, it will then be uploaded. Once complete, we must then reference the file in your [index.html file](https://github.com/jamescmcroberts/maryluke/blob/master/index.html)

2. Go to the [index.html file](https://github.com/jamescmcroberts/maryluke/blob/master/index.html) and add an element to the HTML that references the new image. You can Control+F for `<div class="gallery">` but I've explained how to find it by looking as well.
- Scroll down the page and look for a line starting with `<!--BEGIN GALLERY SECTION-->`. I use these labels to break up each section of code i'm writing. Content written inbetween `<!--these symbols-->` will get commented out.
- Search for a div labeled `<div class="gallery">`. This is the element that houses your gallery section. The code is written to be nested and indented, so look down and inward on the code until you see `<div class="container">` 3 lines below. 
- "gallery" houses the gallery, but "container" houses the actual slideshow and its contents.

3. Keep looking within `<div class="gallery">`, there should be a `<div>` that looks like this

`<div style="display: inline-block;">`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/ME_unttld_2_copy.jpg"></img>`
  `</a>`
    `<p>`
      `<span> </span>`
      `<span> </span>`
      `<span> </span>`
    `</p>`	
`</div>`

- This is the first slideshow image in your gallery (the one of you holding a wine glass. Notice the <span> tags have no details within which is why your first photo has no text under it. If you look at the next item below, it is coded the same way but with some small changes that reference the painting's details

`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/PTG_2017_SelfDestructionTrip.jpg"></img>`
  `</a>`
    `<p>`
      `<span>Self Destruction,</span>(2017) 60" x 90"`
      `<span>Mixed media on Canvas</span>`
      `<span> </span>`
    `</p>`
`</div>`

- The `<img>` tag's "src" file references the image
- The 1st `<span>` is the title/year/dimensions
- The 2nd `<span>` is the medium
- The 3rd `<span>` is the CC field (we used this for photos Jake takes)

4. Copy this code and use it as the template. We're going to paste this right into the HTML after your first slideshow image
`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/title_of_your_image.jpg"></img>`
  `</a>`
    `<p>`
      `<span>Painting Title,</span>(YEAR) Height" x Width"`
      `<span>Mixed media on Canvas</span>`
      `<span>CC if necessary</span>`
    `</p>`
`</div>`

5. Filling the template. This section is not case-sensitive as the page forces all text into capital letters.
- In `<img src="images/gallery/title_of_your_image.jpg"></img> replace "title_of_your_image.jpg"` with the file you recently added to the /gallery/ folder in step 2. *THIS IS CASE-SENSITIVE SINCE IT REFERENCES A FILE DIRECTLY. YOUR IMAGE WON'T DISPLAY IF ITS NOT 100% ACCURATE*
- 1st `<span>`: Fill in "Painting Title", "YEAR", "Height", and "Width" fields
- 2nd `<span>`: Enter the medium
- 3rd `<span>`: Add a creditor if needed

Example:
`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/githubtest.jpg"></img>`
  `</a>`
    `<p>`
      `<span>GitHub Test,</span>(YEAR) 20" x 30"`
      `<span>Text on HTML</span>`
      `<span>CC. James</span>`
    `</p>`
`</div>`

6. Pasting the code back into your [index.html file](https://github.com/jamescmcroberts/maryluke/blob/master/index.html). ![https://github.com/jamescmcroberts/maryluke/blob/master/images/Tutorial1.png](Code Screenshot)
- Now that you have the updated image <div> ready with the new file referenced and details, we can add it back into the html file. Click on the Pencil icon on the top-right of the code or click [HERE](https://github.com/jamescmcroberts/maryluke/edit/master/index.html)
- Go back to the spot where your gallery exists in the index.html codebase
- Notice that each slideshow item is stacked. Depending on your preference, you'll be placing the image either after the first image or randomly in between two other images. Its your call, but the blank one should always be first.

`<div style="display: inline-block;">`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/ME_unttld_2_copy.jpg"></img>`
  `</a>`
    `<p>`
      `<span> </span>`
      `<span> </span>`
      `<span> </span>`
    `</p>`
`</div>`

`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/PTG_2017_SelfDestructionTrip.jpg"></img>`
  `</a>`
    `<p>`
      `<span>Self Destruction,</span>(2017) 60" x 90"`
      `<span>Mixed media on Canvas</span>`
      `<span> </span>`
    `</p>`
`</div>`

- After the `</div>` in this element ^^^^^, click Enter to start a new line. Then paste your new image's code in below. It should turn out like this:
`<div style="display: inline-block;">`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/ME_unttld_2_copy.jpg"></img>`
  `</a>`
    `<p>`
      `<span> </span>`
      `<span> </span>`
      `<span> </span>`
    `</p>`
`</div>`
`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/githubtest.jpg"></img>`
  `</a>`
    `<p>`
      `<span>GitHub Test,</span>(YEAR) 20" x 30"`
      `<span>Text on HTML</span>`
      `<span>CC. James</span>`
    `</p>`
`</div>`
`<div>`
  `<a title='' class="lb_test">`
    `<img src="images/gallery/PTG_2017_SelfDestructionTrip.jpg"></img>`
  `</a>`
    `<p>`
      `<span>Self Destruction,</span>(2017) 60" x 90"`
      `<span>Mixed media on Canvas</span>`
      `<span> </span>`
    `</p>`
`</div>`


7. Commit the changes to the index.html file. [Screenshot](https://github.com/jamescmcroberts/maryluke/blob/master/images/Tutorial3.png)
- Now that the newly added image exists in the code, we just have to save the changes. Add a title and description to your changes (Ex: Added a new photo, "kittehs", to examle.html file
- Check "Commit directly to the master branch"
- Click "Commit changes"

[Screenshot](https://github.com/jamescmcroberts/maryluke/blob/master/images/Tutorial4.png). All Set!.The changes will be made live on your site in less than a minute, so just refresh the page and it will be reflected shortly. See my example at <http://maryluke.com/example.html>. If you want to practice, make changes to the /example.html file instead of the index.html file



