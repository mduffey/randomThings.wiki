Font Swapping Code

In case you ever need to do something like this, here's a quick way to add a method to swap fonts on a navbar, header tags, and p tags as a way to see what you want to use for a project. Just add three divs with the IDs of headerFont, titleFont and paragraphFont (and descriptive text in front of each div), and set your fonts in the font array by the names you've given in CSS and the name you'd want to see on the page.

(also, have  CSS class with the font-family specified, or just tweak this code so that it updates the font-family directly - this is already using jQuery, so that's a simple fix!)

`function Font(fontName, display) {`
	`this.FontName = fontName;`
	`this.Display = display;`
`}`

`var fonts = [new Font('janda', 'Janda'), new Font('noregretssolid', "No Regrets"), `
	`new Font('sister', "Love Ya Like a Sister"), new Font('satisfied', "Satisfied"),`
	`new Font('apple', "Janda Apple Cobbler"), new Font('elegant', "Janda Elegant"),`
	`new Font('stronger', "Makes You Stronger"), new Font('closer', "Closer To Free"),`
	`new Font('talking', "Talking to the Moon")];`

`$(document).ready(function () {`
	`var btnGroup = $("<div />", {'class':'btn-group'});`
	`for(var font in fonts)`
	`{`
		`var fontButton = $("<button />", {'class':'btn btn-secondary btn-default', 'type':'button', 'data-fonttype':fonts[font].FontName});`
		`fontButton.html(fonts[font].Display);`
		`btnGroup.append(fontButton);`
	`}`
	`$('#titleFont').append(btnGroup.clone());`
	`$('#paragraphFont').append(btnGroup.clone());`
	`$('#headerFont').click('btn', function (e) {`
		`for(var font in fonts) {`
			`$('.navbar').toggleClass(fonts[font].FontName, false);`
		`}`
		`$(this).find('.btn').toggleClass('active', false);`
		`$(e.target).addClass('active');`
		`$('.navbar').toggleClass($(e.target).data('fonttype'), true);`
	`});`
	`$('#titleFont').click('btn', function (e) {`
		`for(var font in fonts) {`
			`$('h1').toggleClass(fonts[font].FontName, false);`
			`$('h2').toggleClass(fonts[font].FontName, false);`
			`$('h3').toggleClass(fonts[font].FontName, false);`
			`$('h4').toggleClass(fonts[font].FontName, false);`
			`$('h5').toggleClass(fonts[font].FontName, false);`
		`}`
		`$(this).find('.btn').toggleClass('active', false);`
		`$(e.target).addClass('active');`
		`$('h1').toggleClass($(e.target).data('fonttype'), true);`
		`$('h2').toggleClass($(e.target).data('fonttype'), true);`
		`$('h3').toggleClass($(e.target).data('fonttype'), true);`
		`$('h4').toggleClass($(e.target).data('fonttype'), true);`
		`$('h5').toggleClass($(e.target).data('fonttype'), true);`
	`});`
	`$('#paragraphFont').click('.btn', function (e) {`
		`for(var font in fonts) {`
			`$('p').toggleClass(fonts[font].FontName, false);`
		`}`
		`$(this).find('.btn').toggleClass('active', false);`
		`$(e.target).addClass('active');`
		`$('p').toggleClass($(e.target).data('fonttype'), true);`
	`});`
`});`