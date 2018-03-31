# CMS Integration
* CSS will be used to control the template’s branding
* We’ll fetch a style sheet from a dynamic server (..with caching); We have a few options for how to determine which brand’s assets to respond with
	1. Dynamically generate the `index.html` with a brand identifier in the url. E.g. `https://top.pot/brands/urbanleaf.css`
	2. Use the Referer header and look up the appropriate assets for the domain requested; all sites would hit the same `https://top.pot/vendors/style.css

## Implementation Tasks
* write a Firebase Cloud Function that identifies the brand and returns the appropriate CSS file. Identification should be based on the refererr and url path — if the path is present `/brands/:id` use that, otherwise look up the refererr’s domain in a database and return the value
* write a Firebase Cloud Function that receives an email address and subscribes it to our flyer/deals emails
* update the `index.html` to include `<style src=“https://top.pot/webhooks/css/brands/{{ENV.brandId}}”>`
* Style the webapp to use the appropriate css classes such that the brand’s content is exposed; lets wrap everything in `cms` such that all the classes are, for example, `.cms.logo` 

# Landing Page
* prominent brand logo
* search field w_autocomplete and_or suggestions
	* Filter results by brand names, product names, dispensary names, and city names
	* Use colors to help express which type of a result is; ensure that color is consistent across the entire webapp
		* product names - green
		* city names - blue
		* dispensary names - red
		* brand names - gray
	* use icons to help express which type a result is; circles with the first letter inside it — ( P ), ( C ), ( D ), ( B ) — if we use `svg`s then we can color them with css. Implement a component that takes a letter as an argument.
* 4 primary buttons (links)
	* today’s specials
	* shop the menu
	* replenish my stash
	* locations & directions
* footer section
	* about us - pack.about
	* social media stuffs - pack.social.instagram, pack.social.twitter, ...
	* email sign up for deal alerts
	* copyright, etc — pack.copyright

# wikiWiki Search
* when tapped from the landing page, the input field
	* moves to top of the screen
	* has focus, so the keyboard will consume half the screen
	* searches-as-you-type (debounce 250ms?)
	* renders the search results into the page template — not a modal — such that native scrolling works properly (without hax)
	* sorts by best match
	* identifies type of result using ( P ) (C ) ( etc ) colorful icons and text
	* tapping on an item navigates to the product_dispensary_whatever
	* pressing `Return` while typing will de-focus the input field, removing the keyboard from the screen and improving the ability to scroll the results

# Product List
* filter controls at the top, supporting..
	* dispensaries
	* brands
	* price ranges; would be cool to use a measured slider with a wide button that highlights some portion of the sliders values; for example..
		* 0 — 1 — `2 — 3 — 4` — 5 — ...
			* this example would show products between $2 and $4
* 	list of product items
	* badge identifying if the product is on sale
	* product name
	* brand name
	* cost
	* star rating
	* image (circle) on the left
		* image should in some way help emphasize the uniqueness of the product; it’s pointless having the same icon show up over and over
	* swipe left to `add to cart`
	* tap to open the product display page

# Directions
* Photo of the street view for the dispensary
	* is this simple with google maps?
	* it would be even better to go take our own high quality photos
* list of dispensary locations (unless there is only 1)
	* location name
	* address
	* hours
	* tapping on an item launches Google Maps app w/directions from the user’s Current Location

# Product Display
* Photo of the product
* Identification of whether item is `In Stock`
* Description of the product
* Price
* `add to cart`
* Quantity selector
* Reviews
* Q & A section
* `Similar Products` carousel

# Cart
* Similar to Amazon
* Apple Pay quick checkout
* Square checkout

# Reviews (pdp feature)
* Similar to Amazon

# Q & A (pdp feature)
* Similar to Amazon

# Blog
# Email Sign-Ups
* Invite users to sign up to our weekly flyer
* We should probably do something creative with the emails such that people enjoy receiving them; maybe little cartoons or something
* Ensure that the input field on the sign up page is autofill-able by Safari/Chrome