# 1. Go edit the [index.html file](https://github.com/jamescmcroberts/maryluke/edit/master/index.html)
- Once you've selected the link above to start editing the file, we must then look for the element that actually houses your bio/artist statement
- Look for `<!--BEGIN CONTACT SECTION--> and look in the nested elements below
- You should see a `<div class="bio">` element with a `<p>` tag, an `<img>`, an `<h2>` tag, and another `<p>` tag. It should look something like this:

***


	<div class="bio">	
		<p>
			Mary Luke (b. 1991) currently lives and works in Connecticut. Luke received her BFA in Painting at Syracuse University in 2014. Her works have been exhibited in galleries such as XL Projects and 914Works (Syracuse, NY), Arch Enemy Arts (Philadelphia, PA), the Slater Memorial Art Museum (Norwich, CT) and the Westport Arts Center (Westport, CT). Luke merges existentialist theories and the human figure in her often larger than life mixed-media works.  </p>
		<img src="images/gallery/ME_unttld_3_copy.jpg"></img>
		<h2>Artist Statement</h2>
		<p>
			Originally based in traditional figure painting, my work has evolved from years of philosophical studies, artistic experiments, and personal existential crises - all of which remove the (ironically) lifelessness I find in much realist art. When this lens is removed, only gesture and raw material are left. Though the literal representation of "Person" is absent, the consciousness of what is universally human is more present than ever. I work with a variety of materials - from the traditional: (oil paint, charcoal) to the less traditional: (studio debris, leaves, nails, dust - byproducts of elder artwork). When combined, these materials spark life in what would normally be perceived as a cold, un-breathing object - at least temporarily. While a painting comes to life, it should expect death, as every organism has before it. I have no desire to halt that natural process - one day my paintings will decay, they will become crippled, or they will be regurgitated, giving birth to something new. This art life cycle is vital to my work.</p>
	</div>

- the Format is as follows
-- 1st `<p>`: Artist Bio
-- `<img>`: Image between your Bio and Statement
-- `h2`: Header tag for "Artist Statement" text
-- 2nd `<p>: Artist Statement

2. Enter the text changes for the sections you prefer 
- Its easiest to just copy and paste, but make sure that the text you change REMAINS between a open-faced `<p>` and a close-faced `</p>` tag, or the page will break. These changes will be seen on a code level whenever you make a change, so it can be reverted if an issues occurs. This is required for any elements
- Ex: `<div>Divs be Divvin'</div>
- Ex: `<img src="test.html"></img>`
- Ex: `<p>This is a paragraph block of text</p>`
- Ex: `<a href=http://maryluke.com/example.html>Mary Luke Test Page</a>`

See <http://maryluke.com/example.html> and click "Artist Statement" for the example I've made. You can test with that example.html file until you feel comfortable changing the index.html file. 