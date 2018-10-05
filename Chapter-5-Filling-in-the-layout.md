# Chapter 5 Filling in the layout
## [5.1.1 Site navigation](https://www.railstutorial.org/book/filling_in_the_layout#sec-adding_to_the_layout)

### 1 - It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8


### 2 - Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).

`mv kitten.jpg app/assets/images/`

### 3 - Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.

`<%= link_to image_tag("kitten.jpg", alt: "Kitten"),`
            `'http://rubyonrails.org/' %>`

## [5.1.2 Bootstrap and custom CSS](https://www.railstutorial.org/book/filling_in_the_layout#sec-custom_css)
### 1 - Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.

Using the # in line, the image no longer appears in the code.

### 2 - By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.

With display:none, the image doesn't appear on the view, but the code is still present on the source-code.

## [5.1.3 Partials](https://www.railstutorial.org/book/filling_in_the_layout#sec-partials)

### 1 - Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For convenience, cut the default header rather than just deleting it.

`<%= render 'layouts/rails_default' %>`

### 2 - Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case.

### 3 - Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again.

`touch app/views/layouts/_rails_default.html.erb`
`<%= csrf_meta_tags %>`
`<%= stylesheet_link_tag 'application', media: 'all',`
`'data-turbolinks-track': 'reload' %>`
`<%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>`

## [5.2 Sass and the asset pipeline](https://www.railstutorial.org/book/filling_in_the_layout#sec-sass_and_the_asset_pipeline)


### 1. As suggested in Section 5.2.2, go through the steps to convert the footer CSS from Listing 5.17 to Listing 5.20 to SCSS by hand.

`Changes h1 centralized and also in the footer`

## [5.3 links de layout](https://www.railstutorial.org/book/filling_in_the_layout#sec-layout_links)



