# Chapter 3 - Mostly static pages

## 3.1 Sample app setup

### Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.

`<div id="readme" class="Box Box--condensed instapaper_body md">`
    `<div class="Box-header px-2 clearfix">`
        `<a href="/valdineimoraes/sample_app/edit/master/README.md" class="Box-btn-octicon btn-octicon float-right" aria-label="Edit this file"><svg class="octicon octicon-pencil" viewBox="0 0 14 16" version="1.1" width="14" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 12v3h3l8-8-3-3-8 8zm3 2H1v-2h1v1h1v1zm10.3-9.3L12 6 9 3l1.3-1.3a.996.996 0 0 1 1.41 0l1.59 1.59c.39.39.39 1.02 0 1.41z"></path></svg></a>`
      `<h3 class="Box-title pr-3">`
        `<svg class="octicon octicon-book" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M3 5h4v1H3V5zm0 3h4V7H3v1zm0 2h4V9H3v1zm11-5h-4v1h4V5zm0 2h-4v1h4V7zm0 2h-4v1h4V9zm2-6v9c0 .55-.45 1-1 1H9.5l-1 1-1-1H2c-.55 0-1-.45-1-1V3c0-.55.45-1 1-1h5.5l1 1 1-1H15c.55 0 1 .45 1 1zm-8 .5L7.5 3H2v9h6V3.5zm7-.5H9.5l-.5.5V12h6V3z"></path></svg>`
        `README.md`
      `</h3>`
    `</div>`
      `<div class="Box-body p-6">`
        `<article class="markdown-body entry-content" itemprop="text"><h1><a id="user-content-ruby-on-rails-tutorial-sample-application" class="anchor" aria-hidden="true" href="#ruby-on-rails-tutorial-sample-application"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Ruby on Rails Tutorial sample application</h1>`
`<p>This is the sample application for`
`<a href="http://www.railstutorial.org/" rel="nofollow"><em>Ruby on Rails Tutorial:`
`Learn Web Development with Rails</em></a>`
`by <a href="http://www.michaelhartl.com/" rel="nofollow">Michael Hartl</a>.</p>`
`<h2><a id="user-content-license" class="anchor" aria-hidden="true" href="#license"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>License</h2>`
`<p>All source code in the <a href="http://railstutorial.org/" rel="nofollow">Ruby on Rails Tutorial</a>`
`is available jointly under the MIT License and the Beerware License. See`
`<a href="/valdineimoraes/sample_app/blob/master/LICENSE.md">LICENSE.md</a> for details.</p>`
`<h2><a id="user-content-getting-started" class="anchor" aria-hidden="true" href="#getting-started"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Getting started</h2>`
`<p>To get started with the app, clone the repo and then install the needed gems:</p>`
`<pre><code>$ bundle install --without production`
`</code></pre>`
`<p>Next, migrate the database:</p>`
`<pre><code>$ rails db:migrate`
`</code></pre>`
`<p>Finally, run the test suite to verify that everything is working correctly:</p>`
`<pre><code>$ rails test`
`</code></pre>`
`<p>If the test suite passes, you'll be ready to run the app in a local server:</p>`
`<pre><code>$ rails server`
`</code></pre>`
`<p>For more information, see the`
`<a href="http://www.railstutorial.org/book" rel="nofollow"><em>Ruby on Rails Tutorial</em> book</a>.</p>`
`</article>`
      `</div>`
  `</div>`


### By visiting the root route on the production server, verify that the deployment to Heroku succeeded.
https://peaceful-inlet-23618.herokuapp.com/
hello, world!


## 3.2.1 Generated static pages
### Generate a controller called Foo with actions bar and baz.
>`rails g controller Foo bar baz`

### By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.
>`rails d controller Foo bar baz`

## 3.4.2 Adding page titles (Green)

### You may have noticed some repetition in the Static Pages controller test (Listing 3.24). In particular, the base title, “Ruby on Rails Tutorial Sample App”, is the same for every title test. Using the special function setup, which is automatically run before every test, verify that the tests in Listing 3.30 are still green. (Listing 3.30 uses an instance variable, seen briefly in Section 2.2.2 and covered further in Section 4.4.5, combined with string interpolation, which is covered further in Section 4.2.2.)
`Running:`
`Finished in 0.126899s, 23.6409 runs/s, 47.2817 assertions/s.`
`3 runs, 6 assertions, 0 failures, 0 errors, 0 skips`


## 3.4.3 - Layouts and embedded Ruby (Refactor)

### Make a Contact page for the sample app.16 Following the model in Listing 3.15, first write a test for the existence of a page at the URL /static_pages/contact by testing for the title “Contact | Ruby on Rails Tutorial Sample App”. Get your test to pass by following the same steps as when making the About page in Section 3.3.3, including filling the Contact page with the content from Listing 3.40.

`sample_app git:(static-pages)  rails test      `
`Running via Spring preloader in process 16984`
`Run options: --seed 13953`
`# Running:`
`Finished in 0.133117s, 30.0488 runs/s, 60.0976 assertions/s.`
`4 runs, 8 assertions, 0 failures, 0 errors, 0 skips`

## 3.4.4 Setting the root route
### Adding the root route in Listing 3.41 leads to the creation of a Rails helper called root_url (in analogy with helpers like static_pages_home_url). By filling in the code marked FILL_IN in Listing 3.42, write a test for the root route.

`test "should get root" do`
`get root_url`
`assert_response :success`
`end`

### Due to the code in Listing 3.41, the test in the previous exercise is already green. In such a case, it’s harder to be confident that we’re actually testing what we think we’re testing, so modify the code in Listing 3.41 by commenting out the root route to get to red (Listing 3.43). (We’ll talk more about Ruby comments in Section 4.2.1.) Then uncomment it (thereby restoring the original Listing 3.41) and verify that you get back to green.

### with the root route
`Running via Spring preloader in process 17113`
`Run options: --seed 50431`
`# Running:`
`Finished in 0.113485s, 35.2471 runs/s, 35.2471 assertions/s.`
`4 runs, 4 assertions, 0 failures, 0 errors, 0 skips`


### without the root route

`Running via Spring preloader in process 17186`
`Run options: --seed 56409`
`# Running:`
`Finished in 0.120621s, 33.1617 runs/s, 24.8713 assertions/s.`
  `1) Error:`
`StaticPagesControllerTest#test_should_get_root:`
`NameError: undefined local variable or method `root_url' for #<StaticPagesControllerTest:0x000055e21c1e4b60>`
    `test/controllers/static_pages_controller_test.rb:6:in `block in <class:StaticPagesControllerTest>'`
`4 runs, 3 assertions, 0 failures, 1 errors, 0 skips`

