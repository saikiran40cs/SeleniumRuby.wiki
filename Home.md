Welcome to the SeleniumRuby wiki!

Ruby is a well-known object oriented programming language specifically made for developing client environments. In 2004, a framework named RoR or ‘Ruby on Rails’ was developed for this language which ignited Ruby’s success in the applications market and the lean startup methodology. Many link the language (Ruby) to the framework (Rails), which is wrong especially, in test automation with Selenium.
In this article, we will learn how to setup Selenium with Ruby, our tests will be written in Ruby while interfacing to Selenium’s API through ‘Gems’ on top of a specific IDE (which I’ll go into detail later on!).
These are the steps to run a test in Selenium with Ruby:
1.	Environment Setup – Ruby
2.	Get to know Interactive Ruby
3.	Selecting and installing IDE
4.	Installing Selenium thorough Gems
5.	Automatic function in Selenium with Ruby
6.	Automated test in Selenium with Ruby
1.	Environment Setup – Ruby
There are a number of ways to install Ruby, in this post I will choose the simplest and will demonstrate how to install it on Windows OS through Ruby Installer. To do so, enter: http://rubyinstaller.org/downloads
And download the current version:

When the installation is over, you’ll notice a new library in C: drive – Ruby 24 (the number indicates the version). You will notice a new section:
 
2.	Get to know Interactive Ruby

*In this part we will use Ruby’s syntax; the purpose of this post is not to teach you to program with Ruby. In case you’d like to expand your knowledge, there are plenty of tutorials online to learn from.
The Interactive Ruby (irb) is an external interactive user interface (Shell) through which we’ll be able to write different pieces of code, execute them and get a result without installing an IDE.
The activation document is in: C:\Ruby24-x64\bin\ruby.exe
Which we’ll activate and then move along to the following window:
 
From this point forward, we can begin writing a code in Ruby. This is the first and  the most simple example- we’ll write a command  that we’ll print “Hello World” on the screen (using ‘puts’ command):
 
*‘nil’ means an empty value.
Now we’ll insert the simplest command into a function (configured under ‘def’) by entering parameters:
 
We’ll be able to use Object Oriented:
 
It’s possible to view the program better (not through the irb) like so:
 
3.	Selecting and installing IDE

Obviously  better ways exist for editing and writing Ruby rather than the command shell, the popular IDE’s are RubyMine by JetBrains, NetBeans plugin, the Komodo or the free tool Aptana Studio.
Now, when we open our Eclipse IDE, we’ll click on Help>Eclipse Marketplace .In the new window that will open, search for Ruby DLTK i.e. ‘Dynamic Languages Toolkit- Ruby Development Tools’
 
At this point as well, we’ll need to accept the terms, wait until the installation finishes and restart Eclipse.
Next stage is to configure Ruby’s Interpreter that will be working with Eclipse. In order to do so, in Eclipse we’ll click on Window>Preference and choose Ruby’s Library>Interpreters>Add> Ruby.exe  under C:\Ruby24-x64\bin
 
 
In the first part of Selenium with Ruby training,  we learned how to setup Ruby’s environment, got to know Interactive Ruby, how to select and install IDE. In this part, we’ll learn about ‘Gems’, install Selenium through it; we’ll see how to start writing Selenium code in IDE and finish off with a first test automation case.

4.	Installing Selenium through Gems

Gems are libraries that are connected to Ruby’s environment and Ruby Gems is Ruby’s libraries and add-ons manager. Through Gems, we are able to install Selenium (or any other library that supports the language).
First thing, we will go to https://rubygems.org and enter search the value ‘Selenium WebDriver”. There are many libraries and extensions to Selenium WebDriver in the site and many more libraries and extensions to Selenium itself.
A click on the first result – Selenium WebDriver. On the right side we’ll see a text field and on top of it: ‘INSTALL’, we’ll copy the link. 
 
We’ll go back to Eclipse, notice that now (after installing successfully Ruby’s plugin), we created new views in IDE. We’ll open the Terminal and paste the link we copied before. Press ‘Enter’ and wait until Selenium installation is complete, the screen is supposed to look like this:

Installation Details in the workspace using Ruby gems

`C:\KiranRubyWithCucumber>gem install selenium-webdriver`
`Fetching: rubyzip-1.2.2.gem (100%)`
`Successfully installed rubyzip-1.2.2`
`Fetching: ffi-1.9.25-x64-mingw32.gem (100%)`
`Successfully installed ffi-1.9.25-x64-mingw32`
`Fetching: childprocess-0.9.0.gem (100%)`
`Successfully installed childprocess-0.9.0`
`Fetching: selenium-webdriver-3.14.1.gem (100%)`
`Successfully installed selenium-webdriver-3.14.1`
`Parsing documentation for rubyzip-1.2.2`
`Installing ri documentation for rubyzip-1.2.2`
`Parsing documentation for ffi-1.9.25-x64-mingw32`
`Installing ri documentation for ffi-1.9.25-x64-mingw32`
`Parsing documentation for childprocess-0.9.0`
`Installing ri documentation for childprocess-0.9.0`
`Parsing documentation for selenium-webdriver-3.14.1`
`Installing ri documentation for selenium-webdriver-3.14.1`
`Done installing documentation for rubyzip, ffi, childprocess, selenium-webdriver after 8 seconds`
`4 gems installed`

`C:\KiranRubyWithCucumber>gem install minitest -v 5.8.4`
`Fetching: minitest-5.8.4.gem (100%)`
`Successfully installed minitest-5.8.4`
`Parsing documentation for minitest-5.8.4`
`Installing ri documentation for minitest-5.8.4`
`Done installing documentation for minitest after 1 seconds`
`1 gem installed`

 
5.	Automatic function in Selenium with Ruby

The first program we will write in Selenium is going to be very simple: we will automate few procedures such as entering a search engine, entering text in a search field and printing the website’s title (the search result).
First, we will declare we are working with Selenium’s package (or better yet, we will configure our program to look for the work references with Selenium libraries) as follows:
> require “selenium-webdriver”
Configuring the driver for Chrome browser is a little more complex and is performed as follows:
> chromedriver_path = File.join(File.absolute_path(”, File.dirname(“C://Projects/Selenium/Drivers”)),”Drivers”,”chromedriver.exe”)
> puts chromedriver_path
> Selenium::WebDriver::Chrome.driver_path = chromedriver_path
> driver = Selenium::WebDriver.for :chrome

We can immediately identify the rest of the commands, overall when we are talking about Selenium’s domain, Ruby’s syntax is not much different than the ones we already know from Java or C#, here is the full program:

`require "selenium-webdriver"`
` 	`
` chromedriver_path = File.join(File.absolute_path('', File.dirname("C://Projects/Selenium/Drivers")),"Drivers","chromedriver.exe")`
` puts chromedriver_path`
` Selenium::WebDriver::Chrome.driver_path = chromedriver_path`
` driver = Selenium::WebDriver.for :chrome`
` driver.navigate.to "http://google.com"`
` element = driver.find_element(:name, 'q')`
` element.send_keys "xpertfeed"`
` element.submit`
` puts driver.title`
` driver.quit`

The result will obviously be Google.

6.	Automated test in Selenium with Ruby

The next step is to write a program, which demonstrates a test while using well-known test automation tools (classes, annotations, assets etc.).
In the next automated test we will perform a simple system Login, make sure we entered the site and eventually Logout.
First off, we’ll configure a division Test::Unit::TestCase and work inside of it.
We’ll configure SetUp and tearDown annotations as well as Test
From here on, it is possible to expand your framework to even more tests that will spread on different elements with error fixes, correct hierarchical configuration of classes… as a matter of fact, endless possibilities.